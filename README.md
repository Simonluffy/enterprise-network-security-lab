# Enterprise Network Security Lab

## Overview

This project documents the design, deployment, and security hardening of a virtualized enterprise network environment.

The lab was built to simulate a small corporate infrastructure including network segmentation, firewall management, Active Directory, DNS services, file sharing, access control, and VPN connectivity.

The objective was to implement a secure and functional infrastructure while applying industry-standard networking and security practices.

---

## Project Objectives

- Deploy a secure Local Area Network (LAN)
- Implement a Demilitarized Zone (DMZ) for public-facing services
- Configure and secure a pfSense firewall
- Deploy Active Directory Domain Services (AD DS)
- Configure internal DNS services
- Apply Group Policy Objects (GPOs)
- Implement NTFS permissions and file sharing
- Establish secure VPN connectivity
- Enforce network segmentation and access control

---

## Architecture

The environment is composed of three main network segments:

### WAN Network

Represents the school's network and simulates Internet connectivity.

### LAN Network

Contains internal systems:
- Windows 10 Client
- Windows Server
- Active Directory
- DNS Services

### DMZ Network

Contains externally accessible services:
- Apache Web Server
- SSH Server
- FTP Server

```text
                     INTERNET (School Network)
                               │
                              WAN
                               │
                         +-----------+

                         |  pfSense  |
                         +-----------+
                           /       \
                          /         \
                       LAN           DMZ
                        │             │
             ┌──────────┴────┐   ┌────┼────┐
             ▼               ▼   ▼    ▼    ▼
        Windows 10     Windows  Web  SSH  FTP
          Client       Server
                       AD DS
                        DNS
```

---

## Technologies Used

| Technology | Purpose |
| :--- | :--- |
| `pfSense` | Firewall & Routing |
| `Windows Server` | Active Directory & DNS |
| `Windows 10` | Domain Client |
| `Ubuntu Server` | Hosting Services |
| `Apache2` | Web Server |
| `SSH` | Remote Administration |
| `FTP` | File Transfer Service |
| `DNS` | Name Resolution |
| `NTFS` | File Permissions |
| `IPsec VPN` | Secure Connectivity |

---

## Phase 1 - LAN Deployment

### Goal

Create a functional internal network connected to an external network through a pfSense firewall.

### Configuration

#### pfSense

The firewall was deployed with:
- One **WAN** interface connected to the external network
- One **LAN** interface connected to the internal network

**LAN Configuration:**

```text
Network:    192.168.13.0/24
Gateway:    192.168.13.1
DHCP Range: 192.168.13.10 - 192.168.13.254
```

#### Windows 10 Client

The workstation was connected to the LAN network and automatically received an IP address from the pfSense DHCP service.

### Skills Demonstrated

- Firewall deployment
- Network addressing
- DHCP configuration
- Virtual networking

---

## Phase 2 - DMZ Deployment

### Goal

Deploy public-facing services in an isolated network segment.

### Services Installed

- **Web Server:** Apache web server configured to provide HTTP and HTTPS services.
- **SSH Server:** Configured to provide secure remote administration.
- **FTP Server:** Configured to support file transfer operations.

**DMZ Addressing:**

```text
DMZ Network: 192.168.40.0/24
```

### Benefits of the DMZ

Separating public services from the internal LAN significantly reduces the attack surface and limits the potential impact of a compromise.

### Skills Demonstrated

- Network segmentation
- Service deployment
- Linux administration
- Secure architecture design

---

## Phase 3 - Network Security

### Goal

Implement firewall rules and traffic controls using pfSense.

### Firewall Rules

Several access control policies were implemented:
- **ICMP Restrictions:** Ping requests to internal devices were restricted.
- **WAN Access Control:** Only required services were exposed externally.
- **Network Isolation:** Traffic between network segments was controlled according to security requirements.

### NAT and Port Forwarding

HTTP and HTTPS traffic arriving on the WAN interface was redirected to the web server located in the DMZ.

```text
WAN ──▶ pfSense ──▶ DMZ Web Server
Ports: 80 (HTTP), 443 (HTTPS)
```

### Skills Demonstrated

- Network security
- Access Control Lists (ACLs)
- NAT
- Port forwarding
- Traffic filtering

---

## Phase 4 - Active Directory Deployment

### Goal

Centralize authentication and system administration.

### Domain Configuration

```text
Domain Name: labo.lan
```

- **Organizational Units:**
  - `Client Computers`
  - `Users`
- **User Accounts:**
  - `student user`
  - `professor user`
  - `administrator`
- **Security Groups:**
  - `Students`
  - `Professors`

### Benefits

Active Directory allows centralized management of users, computers, permissions, and security policies.

### Skills Demonstrated

- Active Directory
- Identity Management
- User Administration
- Group Management

---

## Phase 5 - Group Policy Management

### Goal

Standardize and secure user environments.

### Implemented GPOs

The following restrictions were applied:
- Block access to Control Panel
- Block access to PC Settings
- Remove Recycle Bin icon

### Security Benefits

These restrictions help reduce user misconfigurations and strengthen workstation security.

### Skills Demonstrated

- Group Policy Objects
- Endpoint hardening
- User restrictions

---

## Phase 6 - File Sharing and NTFS Permissions

### Goal

Control access to shared resources.

### Shared Folders & Access Matrix

| Shared Folder | `Students` Group | `Professors` Group | Notes |
| :--- | :--- | :--- | :--- |
| **Students Folder** | Read / Write | Read | Dedicated workspace for students |
| **Professors Folder** | Read | Read / Write | Course materials & restricted uploads |
| **Archive Folder** | Standard Share | Standard Share | Traditional file sharing implementation |

### Login Script

A logon script was deployed to automatically map shared folders when users logged into the domain.

### Skills Demonstrated

- NTFS permissions
- Access control
- File sharing
- Login scripting

---

## Phase 7 - DNS Configuration

### Goal

Provide internal name resolution.

### Configuration

The DNS service was integrated with Active Directory and configured with:
- Internal DNS zones
- DNS forwarding
- Host records (`A` records)

### Troubleshooting

- **Issue:** A DNS resolution failure prevented internal users from accessing the web application through its hostname.
- **Root Cause:** Missing DNS host record.
- **Resolution:** Added the required host entry in Windows Server DNS.

### Skills Demonstrated

- DNS administration
- Active Directory integration
- Troubleshooting

---

## Phase 8 - VPN Configuration

### Goal

Provide secure communication between networks.

### Solution

A VPN tunnel was configured using `pfSense`.

### Benefits

- Encrypted communications
- Secure remote connectivity
- Protected network traffic

### Skills Demonstrated

- VPN deployment
- Secure communications
- Network encryption

---

## Security Controls Implemented

- Network Segmentation
- DMZ Architecture
- Firewall Filtering
- Access Control Lists (ACLs)
- VPN Encryption
- Active Directory Authentication
- Group Policy Enforcement
- NTFS Permissions
- DNS Management
- Port Forwarding Controls

---

## Challenges Encountered

### DNS Resolution Failure

- **Issue:** Internal users could not access the website through its hostname.
- **Root Cause:** Missing DNS host record.
- **Solution:** Created the appropriate DNS record on the domain controller.

---

## Key Takeaways

This project provided hands-on experience in designing and securing a small enterprise network.

By combining `pfSense`, Active Directory, DNS services, VPN connectivity, and network segmentation, the lab demonstrates fundamental skills required for Security Operations Center (SOC), System Administration, and Network Security roles.

---

## Skills Demonstrated

- Firewall Administration (`pfSense`)
- Active Directory & Windows Server Administration
- DNS Management
- Network Segmentation & Access Control
- VPN Technologies
- Network Security & Hardening
- Troubleshooting & Infrastructure Documentation

---

## Screenshots

*(Replace the placeholders below with your actual image filenames once uploaded to your repository)*

- `![Network Topology](network_topology.jpg)`
- `![pfSense Interfaces](pfsense_interfaces.jpg)`
- `![Firewall Rules](firewall_rules.jpg)`
- `![NAT Configuration](nat_configuration.jpg)`
- `![Active Directory Structure](active_directory_structure.jpg)`
- `![GPO Configuration](gpo_configuration.jpg)`
- `![Shared Folders](shared_folders.jpg)`
- `![DNS Records](dns_records.jpg)`
- `![VPN Configuration](vpn_configuration.jpg)`

---

## Author

**Simon Lufwakasi Diambanzila**  
*Junior SOC Analyst | Cybersecurity Student*  
Brussels, Belgium
