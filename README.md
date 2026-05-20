# TryHackMe - Active Directory Basics

## Overview

This repository contains my notes and hands-on learning from the TryHackMe Active Directory Basics room.

The lab introduced core Active Directory concepts used in enterprise Windows environments and cybersecurity operations.

Room:
https://tryhackme.com/room/winadbasics

---

## Topics Covered

- Windows Domains
- Active Directory Fundamentals
- Domain Controllers
- Managing Users in AD
- Managing Computers in AD
- Group Policy Objects (GPO)
- Authentication Methods
- Kerberos
- Trees, Forests, and Trusts

---

## Skills Learned

- Understanding enterprise Windows environments
- Active Directory structure and management
- Basic user and computer administration
- Authentication concepts in AD
- Understanding domain-based infrastructure
- Cybersecurity fundamentals related to AD

---

## Lab Environment

Platform:
- TryHackMe

Operating Systems:
- Windows Server
- Windows Client
- Linux (WSL2)

---

## Tools Used

- PowerShell
- Command Prompt (CMD)
- Remote Desktop Protocol (RDP)
- Windows Administrative Tools

---

## Important Concepts

### Active Directory
Active Directory (AD) is a directory service developed by Microsoft for managing users, computers, groups, and policies inside Windows domains.

### Domain Controller
A Domain Controller (DC) is the server responsible for authentication, authorization, and enforcing security policies inside the domain.

### Kerberos
Kerberos is the default authentication protocol used in Active Directory environments.

### Group Policy Objects (GPO)
GPOs allow administrators to apply centralized security and configuration policies across domain systems.

---

## Commands Practiced

### View domain users
```powershell
net user /domain
```

### View domain controller
```powershell
nltest /dclist:domain.local
```

### Basic Windows network information
```powershell
ipconfig /all
```

## What I Learned

This room helped me understand how enterprise Windows environments operate using Active Directory.

I learned how authentication, domain management, users, computers, and policies work together in a centralized infrastructure commonly used in organizations.

---

## References

- TryHackMe Active Directory Basics
- Microsoft Active Directory Documentation
