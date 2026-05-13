# Azure Active Directory Homelab

## Overview

This project demonstrates the deployment and configuration of a Windows Active Directory environment hosted in Microsoft Azure.

The lab includes:
- Windows Server 2022 Domain Controller
- Windows 10 Client Machine
- Active Directory Domain Services (AD DS)
- Organizational Units (OUs)
- Domain Users and Admins
- DNS Configuration
- Group Policy Management
- Account Lockout Policies
- Shared Folder Permissions
- Remote Desktop Configuration
- PowerShell User Automation

---

## Technologies Used

- Microsoft Azure
- Windows Server 2022
- Windows 10
- Active Directory Domain Services (AD DS)
- PowerShell
- Remote Desktop Protocol (RDP)
- DNS
- Group Policy Management
- NTFS Permissions

---

## Network Architecture

| Resource | Purpose |
|---|---|
| DC-1 | Domain Controller |
| Client-1 | Domain Joined Windows 10 Client |
| Virtual Network | Internal communication between systems |
| DNS | Managed through Domain Controller |
<img width="484" height="423" alt="2026-05-04_19-21-37" src="https://github.com/user-attachments/assets/2ac84599-5d76-4253-8de3-9f66e2d9db29" />

---

## Project Objectives

- Deploy cloud-based Windows infrastructure in Azure
- Configure an Active Directory Domain Controller
- Join client machines to a domain
- Manage users and Organizational Units
- Configure account lockout policies
- Configure file share permissions
- Automate user creation with PowerShell
- Practice authentication and authorization concepts

---

# Part 1 — Azure Infrastructure Setup

## Created Azure Resources

- Resource Group
- Virtual Network and Subnet
- Windows Server 2022 VM (`DC-1`)
- Windows 10 VM (`Client-1`)

## Configuration Steps

### Domain Controller (`DC-1`)
- Configured static private IP address
- Disabled Windows Firewall for connectivity testing
- Installed Active Directory Domain Services
- Promoted server to Domain Controller
- Created new forest:
  
```text
mydomain.com
```

### Client Machine (`Client-1`)
- Connected to same Virtual Network
- Configured DNS settings to use DC-1 private IP
- Verified connectivity using:
  
```powershell
ping <DC-1 private IP>
ipconfig /all
```
<img width="433" height="283" alt="2026-05-04_19-15-55" src="https://github.com/user-attachments/assets/7455ced5-c4fc-49e1-b736-f31c357bc39e" />

---

# Part 2 — Active Directory Configuration

## Organizational Units Created

- `_EMPLOYEES`
- `_ADMINS`
- `_CLIENTS`

## Administrative User Creation

Created administrative account:

| Name | Username |
|---|---|
| Jane Doe | jane_admin |

Added `jane_admin` to:
- Domain Admins Security Group

---

# Part 3 — Domain Join Operations

- Joined `Client-1` to `mydomain.com`
- Verified computer object in Active Directory Users and Computers (ADUC)
- Moved client machine into `_CLIENTS` OU

---

# Part 4 — Remote Desktop Configuration

Configured Remote Desktop access for Domain Users on `Client-1`.

This allowed standard domain users to remotely authenticate into the workstation.

---

# Part 5 — PowerShell User Automation

Used PowerShell ISE to automate bulk user creation within Active Directory.

Tasks included:
- Running user provisioning scripts
- Creating multiple employee accounts
- Verifying account creation in ADUC
- Testing authentication from Client-1

---

# Part 6 — Account Lockout Policies

Configured Group Policy settings for account lockout thresholds.

## Security Policy Configured

| Policy | Value |
|---|---|
| Account Lockout Threshold | 5 Invalid Attempts |

## Testing Performed

- Triggered failed login attempts
- Observed account lockout behavior
- Unlocked user accounts
- Reset passwords
- Re-tested authentication

---

# Part 7 — File Shares and Permissions

Configured shared folders on `DC-1` with different NTFS/share permissions.

## Example Permission Structure

| Folder | Permissions |
|---|---|
| Read-Only Share | Read Access |
| Read/Write Share | Modify Access |
| Accounting Folder | Read/Write Access for Accounting Department |

This lab demonstrated:
- Access control
- NTFS permissions
- Shared folder security
- Department-based authorization

---

# Skills Demonstrated

- Active Directory Administration
- Azure Virtual Machine Deployment
- Windows Server Administration
- DNS Configuration
- Group Policy Management
- PowerShell Automation
- Identity and Access Management (IAM)
- Network Troubleshooting
- User and Permission Management
- Authentication & Authorization Concepts

---

# Screenshots

## Azure Virtual Machines
<img width="516" height="93" alt="2026-05-11_21-17-18" src="https://github.com/user-attachments/assets/f05e3ace-a0f8-46bd-8466-0f099cf3cef6" />

## Active Directory Users and Computers
(Add screenshot here)

## Domain Join Confirmation
<img width="693" height="505" alt="2026-05-11_21-33-31" src="https://github.com/user-attachments/assets/4dae2acf-791f-44eb-b950-1952d4f66dd2" />

## PowerShell User Creation
<img width="770" height="804" alt="createUsers" src="https://github.com/user-attachments/assets/b0c7e6b6-690f-47e1-8f2a-98488a3ba9d5" />

## Group Policy Configuration
(Add screenshot here)

## Shared Folder Permissions
<img width="788" height="341" alt="networkfileshare" src="https://github.com/user-attachments/assets/709cd23c-8554-4ce2-8570-7a556b5ace1e" />


---

# Key Takeaways

This project strengthened my understanding of:
- Enterprise Windows environments
- Identity management
- Active Directory infrastructure
- Group Policy configuration
- Cloud-hosted virtualized infrastructure
- Authentication workflows
- Administrative automation using PowerShell
