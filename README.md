# 🖥️ Windows Server Project

> A comprehensive Windows Server infrastructure project implementing Active Directory, DNS, Web Services, Group Policies, FTP, and Remote Desktop across a multi-domain environment.

**Supervised by:** Eng. Mohamed Abosehly  
**Institution:** ITI (Information Technology Institute)

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Network Architecture](#network-architecture)
- [Infrastructure Components](#infrastructure-components)
- [User Configuration](#user-configuration)
- [Services Implemented](#services-implemented)
- [Group Policy Configuration](#group-policy-configuration)
- [Problems Encountered](#problems-encountered)

---

## 📌 Project Overview

This project simulates a real-world enterprise Windows Server environment built using VMware Workstation. It covers the full lifecycle of setting up a domain infrastructure — from network configuration and Active Directory deployment to web hosting, FTP, RDP, and Group Policy management.

**Domain:** `ITI.LOCAL`  
**Child Domain:** `portsaid.ITI.Local`  
**Forest:** `fayoum.ITI.local`

---

## 🌐 Network Architecture

All devices (physical PCs and virtual machines) were connected on a single local network using a **mobile hotspot**, with **static IP addresses** assigned to ensure stable and organized communication.

| Machine | Role | Domain |
|---|---|---|
| DC1 | Primary Domain Controller | ITI.LOCAL |
| DC2 (additional) | Additional Domain Controller | ITI.LOCAL |
| DC4 (child) | Child Domain Controller | portsaid.ITI.Local |
| PC1 | Domain Workstation | ITI.LOCAL |
| PC2 | Domain Workstation | portsaid.ITI.Local |
| PC4 | Local Machine + Web Admin | Local |
| Web Server | IIS Web Server (HTTP/HTTPS) | ITI.LOCAL |
| DNS Server | Primary & Secondary DNS | ITI.LOCAL / portsaid |

---

## 🏗️ Infrastructure Components

### Domain Controllers

- **Primary DC (DC2):** Configured with a static IP to provide Active Directory Domain Services (AD DS) and DNS across the network. Domain `ITI.LOCAL` was created and promoted here.
- **Additional DC (DC4):** Promoted as an additional domain controller for redundancy, load distribution, and improved reliability.
- **Child Domain (fayoum.ITI.local):** Set up to expand the forest, allow local authentication, enhance performance, and establish administrative separation for the Fayoum branch.

### Organizational Units (OUs)

OUs were created to organize the domain structure and users were assigned accordingly:

```
ITI.LOCAL
├── ou1  → user1
├── ou2  → user2
├── ou3  → user3 & user4
├── ou4  → user3 & user4
├── ou8  → user8
└── PC1  → workstation object
```

### DNS Configuration

- **Forward Lookup Zones** configured for:
  - `web1.com`
  - `web2.com`
  - `ftplogs.com`
  - `fayoum.ITI.LOCAL`
- **Secondary Zone** configured at `portsaid` for `www.web2.com`

---

## 👥 User Configuration

| User | Domain | Special Configuration |
|---|---|---|
| user1 | ITI.LOCAL | Cannot log in to PC1 on Fridays (Logon Hours policy) |
| user2 | ITI.LOCAL | Can log in to PC1 and remotely to DC1 (not a Domain Admin) |
| user3 | ITI.LOCAL | WinRAR deployed via GPO to his machine |
| user3 & user4 | ITI.LOCAL | No flash memory, no Control Panel, ITI logo wallpaper |
| user6 | portsaid.iti.local | Can log in to PC1 from Smart Village; browses web2.com via Secondary Zone |
| user7 | Local (PC4) | Can remotely administer the web server; uses FTP to retrieve IIS logs |
| user8 | ITI.LOCAL | Roaming profile — works on server-side profile from any PC |

---

## ⚙️ Services Implemented

### 🌍 Web Server (IIS)

Two websites hosted on the IIS web server:

| Site | Protocol | URL |
|---|---|---|
| Website 1 | HTTP | `http://www.web1.com` |
| Website 2 | HTTPS | `https://www.web2.com` |

### 📁 FTP Configuration

FTP was implemented for **centralized log collection and backup management** from the web server. User7 (local on PC4) can connect to `www.ftplogs.com` and retrieve IIS log files remotely.

### 🖥️ RDP (Remote Desktop Protocol)

RDP was configured for **secure remote administration** across the domain. This allows authorized users to manage servers and workstations remotely.

### 🔄 Roaming Profiles

User8 is configured with a **Roaming Profile**, ensuring their desktop settings, preferences, and data are stored on the server and remain consistent regardless of which domain computer they log into.

---

## 🔒 Group Policy Configuration

Group Policy Objects (GPOs) were deployed to enforce the following:

| GPO Name | Linked To | Effect |
|---|---|---|
| Control-Panel | ou3, ou4 | Blocks access to Control Panel |
| flash-memory | ou3, ou4 | Disables USB/flash memory access |
| Desktop-Wallpaper | ou3, ou4 | Sets ITI logo as desktop wallpaper |
| installblock | PC1, ou3 | Prevents software installation |
| Remote-Login | ou2 | Allows remote desktop login |
| privilege | Domain | Manages user privilege levels |

---

## ⚠️ Problems Encountered

During the project, the team faced several challenges:

- **Network Connectivity Issues** — Problems connecting between sites or domain controllers caused by DNS errors or routing failures.
- **Domain Controller Failure** — PDC failure leading to login disruptions and replication issues.
- **Network Adapter Misconfiguration** — Incorrect IP/DNS settings or a disabled network adapter causing connectivity loss.
- **GPO Deployment Issues** — Slow policy replication, incorrect security filtering, or conflicts between overlapping policies.

---

## 🛠️ Technologies Used

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-0078D6?style=for-the-badge&logo=microsoft&logoColor=white)
![IIS](https://img.shields.io/badge/IIS-Web_Server-5C2D91?style=for-the-badge&logo=microsoft&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white)
![DNS](https://img.shields.io/badge/DNS-Configuration-FF6F00?style=for-the-badge)
![FTP](https://img.shields.io/badge/FTP-IIS_FTP-4CAF50?style=for-the-badge)
![RDP](https://img.shields.io/badge/RDP-Remote_Desktop-0099CC?style=for-the-badge)
![GPO](https://img.shields.io/badge/GPO-Group_Policy-DC143C?style=for-the-badge)

---

## 📄 License

This project was developed as part of an academic training program at **ITI (Information Technology Institute)**.

---

*Supervised by Eng. Mohamed Abosehly*
