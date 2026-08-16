# Arête Automations: Lab Deployment Guide

This repository contains the Infrastructure-as-Code (IaC) files to deploy the Active Directory Traversal lab for the DEF CON booth. It uses Ludus to manage the Proxmox environment and Ansible to inject the vulnerabilities and misconfigurations that participants will exploit.

## Overview

The lab simulates a realistic AD compromise chain:
1. **Exposed Credentials** on a web server (PC1)
2. **Kerberoasting** a service account (svc_mssql)
3. **Token Impersonation** and privilege escalation on a management box (PC2)
4. **Credential Recovery** and lateral movement to the domain controller (DC01)
5. **Accessibility Tools Hijacking** to spawn a SYSTEM shell on the DC

Participants must chain together reconnaissance, credential cracking, and Windows privilege escalation techniques to win.

## Prerequisites

Before deploying, ensure your Ludus host has the following:

### Templates Built
You must have the following templates available in Proxmox (or update `config.yml` to match your template names):
- `kali-x64-desktop-template`
- `win2022-server-x64-template`
- `win11-22h2-x64-enterprise-template` (x2)

Verify with:
```bash
ludus templates list
```

### Ansible Collections
Run these on the Ludus host to support Windows/AD modules:
```bash
ludus ansible collection add microsoft.ad
ludus ansible collection add community.windows
```

### File Structure
Ensure `config.yml`, `site.yml`, and `vars.yml` are in the same directory and committed to your range repository.

## Deployment Steps

### Step 1: Initialize the Infrastructure

Tell Ludus about the range configuration and deploy the virtual hardware:

```bash
ludus range config set -f config.yml
ludus range deploy
```

**Expected timeline:** 15–20 minutes as Windows VMs boot, join the domain, and configure.

Monitor via the Ludus web dashboard. All VMs must reach "Running" state before proceeding.

### Step 2: Inject Vulnerabilities and Misconfigurations

Once all VMs are "Running", apply the attack chain setup:

```bash
ludus range configure -p site.yml
```

This Ansible playbook will:
- Create domain accounts (john.tan, svc_mssql, svc_backup)
- Configure insecure privilege grants
- Set up the exposed credential file on PC1
- Enable WinRM on DC and PC2
- Install and enable IIS on PC1
- Stage the GodPotato payload on Kali
- Place the final objective flag on the DC

### Step 3: Verify the Critical Path

Confirm the lab is ready by checking these markers:

**On PC1 (10.10.10.21):**
```
C:\inetpub\wwwroot\logs\debug.log
```
Should contain: `SYSTEM_DEBUG_LOG: Found valid domain entry for J.Tan (ARETE\john.tan) : iloveyou1`

**On PC2 (10.10.10.22):**
- Run `whoami /priv` as svc_mssql
- Verify `SeImpersonatePrivilege` is present

**On DC01 (10.10.10.10):**
- Verify `svc_backup` can RDP/WinRM to the server
- Check NTFS permissions on `C:\Windows\System32\utilman.exe` grant Modify to ARETE\svc_backup

If verification steps pass, the range is ready for participants.

## Lab Reset (Booth Operations)

Participants will break things—especially when modifying `utilman.exe`—so you'll need fast reset options.

### Option A: Soft Reset (Fastest)

If only file or credential state changed:

```bash
ludus range configure -p site.yml
```

This re-applies the playbook, restoring the vulnerable state without rebuilding VMs.

### Option B: Hard Reset (Recommended)

Create a snapshot after initial verification:

```bash
ludus range snapshot create -n "BoothReady"
```

To restore after a participant wins or breaks the chain:

```bash
ludus range snapshot restore -n "BoothReady"
```

Restore is fast (~2 minutes) and rolls back all state changes.

## Attack Chain Overview

For a detailed walkthrough with all commands, see [ATTACK_GUIDE.md](ATTACK_GUIDE.md).

### Quick Summary

1. **Phase 1: Exposed Credentials**
   - Web service on PC1 leaks john.tan credentials in `/logs/debug.log`
   - Participants use directory enumeration to discover and read the file

2. **Phase 2: Kerberoasting (Open-Ended Discovery)**
   - Discover svc_mssql via:
     - **Option A:** SPN enumeration from Kali with valid creds
     - **Option B:** BloodHound Python collection for AD relationships
   - Request and crack the TGS ticket to recover svc_mssql password

3. **Phase 3: Pivot & Privilege Escalation**
   - WinRM into PC2 as svc_mssql
   - Execute GodPotato.exe (staged on Kali) to elevate
   - Run secretsdump to recover svc_backup plaintext credentials

4. **Phase 4: Domain Controller Compromise**
   - WinRM into DC01 as svc_backup
   - Replace `utilman.exe` with `cmd.exe` (permitted by SeRestorePrivilege)
   - Trigger SYSTEM shell via Ease of Access at lock screen (Win+U)
   - Read final objective: `C:\Users\Administrator\Desktop\secret.txt`

## Troubleshooting

### DNS Resolution Issues
If Kali/participants cannot resolve `arete.sutd.local`:
- Ensure all Windows VMs have DC01 (10.10.10.10) set as primary DNS
- From Kali, force DNS:
  ```bash
  echo "nameserver 10.10.10.10" | sudo tee /etc/resolv.conf
  ```

### RDP to PC1 Fails
If john.tan cannot RDP to PC1:
- Verify `SeRemoteInteractiveLogonRight` is granted to john.tan on PC1
- Check that RDP firewall rule is open: `netsh advfirewall firewall show rule name="Allow-RDP-TCP-3389"`

### IIS Not Serving Files
If `/logs/debug.log` returns 404:
- Verify IIS is running: `Get-Service W3SVC`
- Verify the directory exists: `Test-Path C:\inetpub\wwwroot\logs`
- Check IIS logs in `C:\inetpub\logs\LogFiles\W3SVC1`

### WinRM Access Denied
If WinRM to PC2/DC fails despite valid creds:
- Verify WinRM is running: `Get-Service WinRM`
- Verify user is in "Remote Management Users": `net localgroup "Remote Management Users"`
- Test connectivity: `Test-WSMan -ComputerName <target> -ErrorAction SilentlyContinue`

### YAML/Ansible Errors
If you see "backslash escape" errors in Ansible:
- Domain/user references use variables: `{{ netbios_name }}\username`
- Single quotes protect backslashes in YAML
- Verify syntax: `ansible-playbook site.yml --syntax-check`

### Ludus Deploy Hangs
If `ludus range deploy` is slow:
- Check Proxmox resource usage (CPU, memory, disk I/O)
- Verify network bridge is available and assigned to the management network
- Check Ludus logs: `journalctl -u ludus -f`

## File Reference

| File | Purpose |
|------|---------|
| `config.yml` | Ludus range config: VM specs, domain, IPs |
| `site.yml` | Ansible playbook: vulnerabilities, accounts, configs |
| `vars.yml` | Variables: domain name, NetBIOS, passwords |
| `ATTACK_GUIDE.md` | Step-by-step attack walkthrough with all commands |
| `README.md` | This deployment and troubleshooting guide |

## Support

For Ludus issues: https://docs.ludus.cloud

For Ansible docs: https://docs.ansible.com

For Active Directory: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/