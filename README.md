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

### Issues I ran into

**Drives not being found during setup**
- *Cause:* the VM had no virtual hard disk attached.
- *Fix:* shut down the VM and manually added a 50 GB VDI disk on the SATA controller.

**Reboot loop after installation**
- *Cause:* Windows had installed, but the VM kept booting from the ISO instead of the hard disk.
- *Fix:* removed the ISO from the virtual optical drive and changed hard disk to be first in boot priority.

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

![AD DS installation succeeded](active-directory-images/AD-DS-Installation.png)
![Domain verification](active-directory-images/Domain-Ver.png)
![Active Directory Users and Computers](active-directory-images/AD-Users-and-Computers.png)
---

## Skills Practiced

- VM creation, NAT and internal networking, snapshots
- Static IP addressing and basic TCP/IP troubleshooting (`ipconfig`, `ping`, `nslookup`)
- Active Directory Domain Services: forest creation, domain controller promotion
- DNS configuration and forwarders
- User, group, and OU management in Active Directory
- Documenting and troubleshooting
