# IT Support Home Lab

A virtual lab I made to practice Windows Server admin, Active Directory, and common help desk troubleshooting.
Everything runs in VirtualBox on my own computer, and I documented each step, including what went wrong, how I fixed it, and what I practiced.

## Lab Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | Windows Server 2022 Standard (Desktop Experience), hostname `DC01` |
| Domain | `lab.local` (NetBIOS name `LAB`) |
| Lab network | Internal network `labnet`, `192.168.10.0/24` |
| Internet access | NAT adapter (`10.0.2.15`) |
| DC01 VM specs | 2 CPUs, 4 GB RAM, 50 GB virtual disk |
---

## Building the Domain Controller

### Steps
- Created the DC01 virtual machine in VirtualBox
- Added a second network adapter on an internal network (`labnet`) and kept the first on NAT for internet access
- Installed Windows Server 2022 Standard (Desktop Experience)
- Renamed the server to `DC01`
- Renamed the network adapters to `Internet` (NAT) and `LAB` (internal)
- Set a static IPv4 address on the LAB adapter:
  - IP address: `192.168.10.10`
  - Subnet mask: `255.255.255.0`
  - Default gateway: none
  - Preferred DNS server: `192.168.10.10` (the server itself)

### Verification
I used `hostname`, `ipconfig /all`, and `ping` to confirm the config and tested connectivity to both the server itself and the internet (`8.8.8.8`).

![ipconfig verification #1](domain-controller-images/ipconfig-all_1.png)
![ipconfig verification #2](domain-controller-images/ipconfig-all_2.png)
![Ping test](domain-controller-images/ping-test.png)

---
<br>

## Active Directory Domain Services

### Steps
- Installed the **Active Directory Domain Services** role through Server Manager
- Promoted DC01 to a domain controller by creating a new forest (`lab.local`)
- Set a DSRM password
- Verified the domain with `Get-ADDomain` and `nslookup lab.local`
- Added a DNS forwarder (`8.8.8.8`) so DC01 can still resolve internet names
- Created an OU structure: `Employees`, `IT`, and `Workstations`
- Created test user accounts in the `Employees` OU
- Created an admin-style user in the `IT` OU

### OU structure

```
lab.local
├── Employees      (standard test users)
├── IT             (admin account)
└── Workstations   (reserved for client computers)
```

### Verification
```powershell
Get-ADDomain
nslookup lab.local
nslookup google.com
```

![AD DS install](active-directory-images/AD-DS-Installation.png)
![Domain ver](active-directory-images/Domain-Ver.png)
![Active Directory Users and Computers](active-directory-images/AD-Users-and-Computers.png)
---

## Skills Practiced

- Static IP addressing and basic TCP/IP troubleshooting (`ipconfig`, `ping`, `nslookup`)
- Active Directory Domain Services
- DNS configuration and forwarders
- User, group, and OU management in Active Directory

---
<br>

## DHCP and Windows Client

### Steps
- Installed the **DHCP Server** role on DC01 and authorized it in Active Directory
- Created a DHCP scope named `LabScope`:
  - Range: `192.168.10.100` to `192.168.10.200`
  - Subnet mask: `255.255.255.0`
  - DNS server: `192.168.10.10`
  - Default gateway
- Created a second VM, `CLIENT01`, running Windows 11 Enterprise:
  - 2 CPUs, 4 GB RAM, 64 GB virtual disk
  - One network adapter on the internal network (`labnet`)

### Verification
On CLIENT01, I confirmed the following by using ipconfig /all:
- IPv4 address: `192.168.10.100`
- DHCP server: `192.168.10.10`
- DNS server: `192.168.10.10`
- DNS suffix: `lab.local`

```
ipconfig /all
ping 192.168.10.10
nslookup lab.local
```

![ipconfig all](dhcp-windows-images/ipconfig-success-conf.png)
![CLIENT01 ipconfig](dhcp-windows-images/OU-CLIENT01-conf.png)
![domain whoami](dhcp-windows-images/whoami-domain.png)

### Issue I ran into
Although there weren't many problems on this section, I ran into the issue where the client VM could not reach the DHCP server, so Windows
assigned itself an address. To fix this, I matched the `labnet` adapter name on both VMs then ran `ipconfig /release` & `ipconfig /renew`.
