# osTicket Help Desk & IT Support Project

## 1. Project Overview

This project demonstrates the deployment, configuration, and practical use of **osTicket**, an open-source IT service management and help desk ticketing platform.

The objective was to build a virtual IT support environment that simulates the daily responsibilities of a Tier 1 IT Support Technician / Help Desk Analyst.

The project combines an osTicket help desk system with a Windows Server 2022 Active Directory domain, Windows client machines, and an Ubuntu Server hosting the ticketing application.

Rather than simply creating sample tickets, I introduced controlled technical issues in the lab, investigated their causes, implemented fixes, verified the results, and documented the incidents through the ticketing system.

## 2. Lab Environment & Architecture

The project was built using VMware Workstation with multiple virtual machines connected through a private virtual network.

| Component | Configuration / Purpose |
|---|---|
| VMware Workstation | Virtualization platform |
| Windows Server 2022 | Active Directory, DNS, DHCP and file services |
| Windows 10 Client | Simulated employee workstation |
| Ubuntu Server 24.04 | Hosts the osTicket application |
| osTicket 1.18.5 | Help desk and incident management |
| Apache | Web server |
| MariaDB | Database management |
| PHP | Application runtime |
| Active Directory | Centralized identity and access management |

### Network Configuration

The lab uses a host-only virtual network with the subnet:

`192.168.10.0/24`

Important lab addresses:

| Device | IP Address |
|---|---|
| Windows Server / Domain Controller | 192.168.10.10 |
| Client 1 | 192.168.10.101 |
| Client 2 | 192.168.10.100 |
| Ubuntu / osTicket Server | 192.168.10.102 |

Active Directory domain:

`gngfoods.local`

The Windows Server provides domain services, DNS, DHCP, and shared-folder access for the lab environment.

## 3. osTicket Installation & Configuration

Installed and configured osTicket on Ubuntu Server.

The implementation included:

- Apache web server configuration.
- MariaDB database creation and configuration.
- PHP installation and required extensions.
- osTicket application deployment.
- Database connection and application setup.
- Help desk name and system configuration.
- Department creation and organization.
- Help topic configuration.
- SLA plan configuration.
- Agent account creation.
- Ticket submission and management.

### Help Desk Configuration

**Help Desk Name:** GNG Foods IT Support

**Departments:**
- IT Support
- HR
- Finance

**Help Topics:**
- Password Issues
- Network Issues
- Software Requests
- Hardware Issues
- Access Requests

**SLA Plans:**
- High Priority – 4 hours
- Normal Priority – 8 hours

The ticketing system was configured to simulate a structured internal IT support department.

## 4. Incident Management & Troubleshooting

The following incidents were investigated and documented using the help desk system.

Each completed scenario involved identifying the issue, performing technical troubleshooting, applying a corrective action, and verifying the outcome.

### Incident 01 – Password Reset

**Issue:** User unable to access their account due to a forgotten password.

**Technical work:**
- Located the user account in Active Directory.
- Performed an administrative password reset.
- Enabled the requirement to change the password at the next logon.
- Documented the resolution in osTicket.

**Skills demonstrated:** Active Directory user management and account administration.

### Incident 02 – Account Lockout

**Issue:** User account became locked and prevented authentication.

**Technical work:**
- Investigated the account lockout issue.
- Practised account recovery and help desk documentation.

**Skills demonstrated:** Active Directory account troubleshooting and user support.

### Incident 03 – Shared Folder Access

**Issue:** User required access to a department network share.

**Technical work:**
- Created and configured an IT shared folder.
- Configured SMB share permissions.
- Applied NTFS permissions for the IT security group.
- Verified the intended access configuration.

**Skills demonstrated:** Windows file sharing, NTFS permissions, SMB and Active Directory groups.

### Incident 04 – Internet Connectivity

**Issue:** Workstation experienced an internet connectivity problem.

**Technical work:**
- Inspected the workstation's IP configuration.
- Checked the default gateway.
- Tested connectivity to the Windows Server.
- Tested external IP connectivity and DNS resolution.

**Skills demonstrated:** TCP/IP troubleshooting, gateway verification, ping and nslookup.

### Incident 05 – DNS Name Resolution Failure

**Issue:** Internal hostname could not be resolved.

**Technical work:**
- Tested DNS resolution using nslookup.
- Confirmed connectivity to the DNS server.
- Created the required DNS A record.
- Flushed the client DNS cache.
- Verified hostname resolution.

**Skills demonstrated:** DNS administration, DNS records and client-side troubleshooting.

### Incident 06 – Network Share Access Denied

**Issue:** User received an Access Denied error when accessing a network share.

**Technical work:**
- Verified network connectivity.
- Checked SMB connectivity on TCP port 445.
- Inspected the required Active Directory group membership.
- Corrected group membership for the lab scenario.
- Reauthenticated the user and verified access.

**Skills demonstrated:** SMB troubleshooting, Active Directory security groups and access control.

### Incident 07 – Network Drive Mapping Failure

**Issue:** User could not map the IT network drive.

**Technical work:**
- Checked existing mapped drives.
- Investigated an incorrect network share path.
- Identified the correct share using the server's share listing.
- Mapped the correct network location.
- Verified access to the mapped drive.

**Skills demonstrated:** Windows network drive mapping, UNC paths and command-line troubleshooting.

### Incident 08 – Print Spooler Service Stopped

**Issue:** Workstation's Print Spooler service was stopped.

**Technical work:**
- Inspected the Print Spooler service.
- Reproduced the issue by stopping the service.
- Restarted the service.
- Verified that the service was running and configured for automatic startup.

**Skills demonstrated:** Windows services, PowerShell and service troubleshooting.

Note: Service recovery was verified; a physical printer test was not performed.

### Incident 10 – Incorrect DNS Client Configuration

**Issue:** Workstation could not resolve DNS names because it was configured with an incorrect DNS server address.

**Technical work:**
- Inspected the DNS client configuration.
- Identified an incorrect DNS server address.
- Reproduced DNS lookup failure.
- Restored the correct DNS server address.
- Flushed the DNS cache.
- Verified successful external hostname resolution.

**Skills demonstrated:** DNS client configuration, PowerShell, nslookup and network troubleshooting.

## 5. Technical Tools & Commands

The project involved practical use of Windows administration tools and command-line utilities.

| Tool / Command | Purpose |
|---|---|
| Active Directory Users and Computers | Manage domain users and groups |
| DNS Manager | Configure and manage DNS records |
| DHCP Manager | Manage DHCP scopes and leases |
| PowerShell | Windows administration and troubleshooting |
| `ipconfig /all` | Inspect network configuration |
| `ipconfig /flushdns` | Clear the DNS resolver cache |
| `nslookup` | Diagnose DNS resolution |
| `ping` | Test network connectivity |
| `Test-NetConnection` | Test network connectivity and TCP ports |
| `net use` | Map network drives |
| `net view` | View network shares |
| `Get-Service` | Inspect Windows services |
| `Start-Service` / `Stop-Service` | Manage Windows services |
| `icacls` | Inspect and configure NTFS permissions |

## 6. Ticket Management Workflow

The osTicket platform was used to simulate a real help desk support workflow.

The process included:

1. User submits an IT support request.
2. Ticket is categorized using the appropriate help topic.
3. Ticket is assigned to the appropriate department.
4. Technician investigates the reported problem.
5. Troubleshooting and corrective actions are performed.
6. User receives a public response.
7. Technical details are recorded in an internal note.
8. Ticket is marked as resolved after verification.

This helped develop practical experience with incident documentation, ticket categorization, prioritization, customer communication, and resolution tracking.

## 7. Screenshots & Evidence

Screenshots will be organized into the following categories:

- osTicket installation and configuration.
- Help desk dashboard and ticket management.
- Windows Server and Active Directory administration.
- Network troubleshooting.
- DNS configuration and resolution.
- File-sharing and permissions.
- Windows service troubleshooting.
- Completed incident tickets.

All screenshots represent work performed in the virtual lab environment.

## 8. Project Deliverables

The planned project documentation includes:

- Incident troubleshooting screenshots.
- Problems and Solutions Log.
- Technical Knowledge Base articles.
- osTicket configuration documentation.
- Ticket resolution records.
- Lessons learned and troubleshooting procedures.

## 9. Skills Demonstrated

**IT Support & Help Desk**
- Incident management.
- Ticket documentation.
- Troubleshooting methodology.
- User communication.
- Technical documentation.

**Windows Administration**
- Active Directory.
- User and group management.
- DNS and DHCP.
- Windows services.
- File and folder permissions.

**Networking**
- TCP/IP fundamentals.
- DNS troubleshooting.
- Network connectivity testing.
- SMB and shared folders.
- Network drive mapping.

**Linux & Server Administration**
- Ubuntu Server.
- Apache.
- MariaDB.
- PHP.
- Web application deployment.

**Virtualization**
- VMware Workstation.
- Virtual machine configuration.
- Host-only and NAT networking.

## 10. Project Status

**Status:** In Progress

The initial osTicket deployment and multiple troubleshooting scenarios have been completed. Additional incidents, knowledge base articles, reporting, and project documentation will be added as the lab develops.

## Disclaimer

This project was completed in a controlled virtual lab environment for educational and professional portfolio purposes. All incidents were simulated using virtual machines and test accounts.
