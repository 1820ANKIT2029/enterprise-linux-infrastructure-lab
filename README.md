# Enterprise linux infrastructure lab
An automated, multi-VM enterprise Linux infrastructure lab featuring DNS, DHCP, LDAP, web and mail services, distributed storage, virtualization, security hardening, monitoring and disaster recovery across Ubuntu Server Linux.


## Business Scenario
- 200 employees
- 3 departments: Engineering, HR and Finance
- Centralized user authentication
- Internal applications and DNS
- Shared file storage
- Internal email and communication
- Secure remote administration
- Automated backup and disaster recovery

## Hardware reqirement
- 4 or more CPU cores.
- 16 GB RAM.
- 100–150 GB free SSD space.
- Windows 10/11 host.
- Hardware virtualization enabled in BIOS.

## Network Topology

```mermaid
---
config:
  layout: elk
  theme: base
  themeVariables:
    primaryColor: "#FDE8DD"
    primaryTextColor: "#6E3B1E"
    primaryBorderColor: "#F3D2C1"
    lineColor: "#A6A6A6"
    clusterBkg: "#F5F5F5"
    clusterBorder: "#DCDCDC"
    fontFamily: "Inter, Segoe UI, sans-serif"
---
flowchart TB
    HOST("Windows Host Machine")
    VB("VirtualBox Hypervisor")
    NAT("NAT Network - Internet Access")
    LAN("Host-Only Network<br/>10.10.10.0/24")

    HOST --- VB
    VB --- NAT
    VB --- LAN

    subgraph VMS["Ankit Private Infrastructure"]
      direction LR
      DC1("DC01 Ubuntu<br/>10.10.10.10<br/>DNS / DHCP / LDAP")
      DC2("DC02 Rocky<br/>10.10.10.11<br/>Secondary DNS")
      APP("APP01 Rocky<br/>10.10.10.20<br/>Apache / Mail / SSH")
      S1("STORAGE01 Ubuntu<br/>10.10.10.30<br/>NFS / Samba")
      S2("STORAGE02 Rocky<br/>10.10.10.31<br/>GlusterFS")
      CLIENT("CLIENT01<br/>DHCP Client")
      S3("STORAGE03<br/>Optional")
    end

    LAN --- DC1
    LAN --- DC2
    LAN --- APP
    LAN --- S1
    LAN --- S2
    LAN --- CLIENT
    LAN --- S3

    style VMS fill:#F5F5F5,stroke:#DCDCDC,stroke-width:1px
```

## VirtualBox network configuration
Each VM will have two network adapters.

|Adapter|Mode|Purpose|
| :--- | :---: | ---: |
|Adapter 1|NAT|Download packages and access internet|
|Adapter 2|	Host-only|Communication between lab servers|

<br>
For the host-only network:

- Network: 10.10.10.0/24
- Host adapter: 10.10.10.1
- Subnet mask: 255.255.255.0
- VirtualBox DHCP server: Disabled
- own DHCP server will handle client leases.

## IP addressing plan

Domain name: **lab.ankit.home.arpa**

|IP address|Machine/service|Allocation|Domain name|
| :--- | :---: | :---: | ---: |
|10.10.10.1|Host adapter|Reserved| - |
|10.10.10.10|Primary DNS / LDAP / DHCP|Static|dc01.lab.ankit.home.arpa|
|10.10.10.11|Secondary DNS|	Static|dc02.lab.ankit.home.arpa|
|10.10.10.20|Application server|Static|app01.lab.ankit.home.arpa|
|10.10.10.30|Storage server 1|Static|storage01.lab.ankit.home.arpa|
|10.10.10.31|Storage server 2|Static|storage02.lab.ankit.home.arpa|
|10.10.10.32|Storage server 3|Static|storage03.lab.ankit.home.arpa|
|10.10.10.100–199|Client machines|DHCP| - |
|10.10.10.200–249|Future lab machines|Reserved| - |

## VM specifications
|Name|linux|RAM|CPU|Disk|IP|Hostname|responsibilities|
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---: |
|VM-01: ANKIT-DC01|Ubuntu Server 24.04 LTS|1.5 GB|2 cores|15 GB|10.10.10.10|dc01.lab.ankit.home.arpa|Primary DNS (BIND9), DHCP (Kea), Primary LDAP directory, Infrastructure administration|
|VM-02: ANKIT-DC02|Ubuntu Server 24.04 LTS|1.5 GB|2 cores|15 GB|10.10.10.11|dc02.lab.ankit.home.arpa|Secondary DNS, LDAP replica (later phase), DNS failover testing|
|VM-03: ANKIT-APP01|Ubuntu Server 24.04 LTS|2 GB|2 cores|20 GB|10.10.10.20|app01.lab.ankit.home.arpa|Apache web server, SMTP and IMAP, FTP/FTPS, SSH bastion, Asterisk VoIP, CUPS printing|
|VM-04: ANKIT-STORAGE01|Ubuntu Server 24.04 LTS|2 GB|2 cores|25 GB|10.10.10.30|storage01.lab.ankit.home.arpa|NFS server, Samba server, GlusterFS node, Backup repository|
|VM-05: ANKIT-STORAGE02|Ubuntu Server 24.04 LTS|2 GB|2 cores|25 GB|10.10.10.31|storage02.lab.ankit.home.arpa|GlusterFS node,Replicated storage, Backup repository|
|VM-06: ANKIT-CLIENT01|Ubuntu Server 24.04 LTS|1.5 GB|2 cores|15 GB|DHCP, initially .100|client01.lab.ankit.home.arpa|DNS and DHCP testing, LDAP authentication, NFS/Samba client, SSH client, Service integration testing|
|VM-07: ANKIT-STORAGE03|Ubuntu Server 24.04 LTS|1 GB|1 cores|25 GB|10.10.10.32|storage03.lab.ankit.home.arpa|Third GlusterFS node, Quorum and failure testing, Distributed storage redundancy|
- note: I used 512 md of RAM, 10 GB of storage and 1 core due to my laptop limitation, but in cloud based environment, use above one.
- note: during creating VM, I used 1 GB RAM because 512 MB VM taking too much time. Later I changed 1 GB to 512 MB. 

# User and group design
- Three Linux groups

| Group | GID | Department |
| :--- | :--- | :--- |
| `engineering` | `21001` | Engineering |
| `hr` | `21002` | Human Resources |
| `finance` | `21003` | Finance |

- Employee accounts

| Username | UID | Primary group |
| :--- | :--- | :--- |
| `ankit` | `20001` | `engineering` |
| `muskan` | `20002` | `engineering` |
| `aryan` | `20003` | `engineering` |
| `krishna` | `20004` | `hr` |
| `anup` | `20005` | `hr` |
| `waquar` | `20006` | `hr` |
| `alok` | `20007` | `finance` |
| `ankitanand` | `20008` | `finance` |
| `ritu` | `20009` | `finance` |


## Reference
- See the [VirtualBox Networking Manual](https://www.virtualbox.org/manual/ch06.html) for adapter details.
- [Network in VM](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- Use `.home.arpa` for isolated local networks [IETF RFC 8375](https://datatracker.ietf.org/doc/html/rfc8375) and `.internal` for private enterprise zones [ICANN Board Resolution (July 2024)](https://www.icann.org/en/board-activities-and-meetings/materials/approved-resolutions-special-meeting-of-the-icann-board-29-07-2024-en).
