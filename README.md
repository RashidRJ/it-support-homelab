# IT Support Home Lab

A virtual lab I'm currently making to practice Windows Server admin, Active Directory, and common help desk troubleshooting.
Everything runs in VirtualBox on my own computer, and I'm documenting each step, including what went wrong, how I fixed it, and what I practiced.

Connected project: [IT support home lab](https://github.com/RashidRJ/AD-user-automation)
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
For this first part, I wanted to build a Windows Server VM (`DC01`) on its own private lab network with a fixed IP address and make it the foundation for AD and the rest of the lab.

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
    
---

### Verification

#### Pinging domain
I used `hostname`, `ipconfig /all`, and `ping` to confirm the config and tested connection to the server itself and the internet.
![ipconfig and ping verification](domain-controller-images/ipconfig-ping-test.png)

---
<br>

## Active Directory Domain Services
The main goal of this step was to turn `DC01` into a domain controller and organize the lab's users into OUs so accounts could be managed in one place.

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
├── Sales          (Sales team users)
├── IT             (admin account)
├── Groups         (security groups)
└── Workstations   (client computers)
```

### Verification
```powershell
Get-ADDomain
nslookup lab.local
nslookup google.com
```

---

#### AD DS successfully installed.
I installed `AD DS`, allowing me to control everything from a single VM.
![AD DS install](active-directory-images/AD-DS-Installation.png)

---

#### Domain Verification
Confirmed that the domain exists and showed domain information using `nslookup`.
![Domain ver](active-directory-images/Domain-Ver.png)

---

#### ADUC verification
Showed newly created users sorted into respective OUs.
![Active Directory Users and Computers](active-directory-images/AD-Users-and-Computers.png)

---
<br>

## DHCP and Windows Client
For this part, I wanted to have a Windows 11 client get its network settings automatically from `DC01` and show how it joins the domain like an actual office computer.

### Steps
- Installed the **DHCP Server** role on `DC01` and authorized it in Active Directory
- Created a DHCP scope named `LabScope`:
  - Range: `192.168.10.100` to `192.168.10.200`
  - Subnet mask: `255.255.255.0`
  - DNS server: `192.168.10.10`
  - Default gateway
- Created a second VM, `CLIENT01`, running Windows 11 Enterprise with:
  - 2 CPUs, 4 GB RAM, 64 GB virtual disk
  - One network adapter on the internal network (`labnet`)
- Joined `lab.local` with `CLIENT01`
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
#### IPConfig verification
Showed `IPv4` and `DHCP` both being enabled and online.
![ipconfig all](dhcp-windows-images/ipconfig-success-conf.png)

---

#### CLIENT01 ipconfig
Joined CLIENT01 to the domain and moved it to the Workstations OU.
![CLIENT01 ipconfig](dhcp-windows-images/OU-CLIENT01-conf.png)

---

#### Whoami confirmation
Verified that user `johnsmith32` is in the domain. 
![domain whoami](dhcp-windows-images/whoami-domain.png)

### Issue I ran into
Although there weren't many problems on this section, I ran into the issue where the client VM could not reach the DHCP server, so Windows
assigned itself an address. To fix this, I matched the `labnet` adapter name on both VMs then ran `ipconfig /release` & `ipconfig /renew`.

---
<br>

## File Shares and Permissions
The goal of this section was to give the Sales team access to a shared folder on `DC01` while showing those who are not members of `SalesData` being denied.

### Steps

- Created a `Groups` OU to hold the security groups
- Created global groups for roles `GG_Sales` & `GG_IT_Admins` and also domain local groups for access to the folders `DL_SalesData_Modify` & `DL_SalesData_FullControl`
- Added users to the global groups, then nested those inside its domain local group
- Created the folder `C:\Shares\SalesData` on DC01 and shared it as `\\DC01\SalesData`
- Set share permissions on the `Sharing` tab
- Set NTFS permissions on the `Security` tab using the domain local groups, giving `modify` permission to `DL_SalesData_Modify` and `full control` to `DL_SalesData_FullControl`
-  Signed into `CLIENT01`, both as an allowed and disallowed user to show them trying to get into the folder

### Access layout

| Users                      | Global group   | Domain local group         | NTFS permission |
| -------------------------- | -------------- | -------------------------- | --------------- |
| Mark Henry, Tasha Withers  | `GG_Sales`     | `DL_SalesData_Modify`      | Modify          |
| admin logon                | `GG_IT_Admins` | `DL_SalesData_FullControl` | Full control    |

### Verification

```
Get-SmbShare SalesData
icacls C:\Shares\SalesData
whoami /groups
```

I gave certain users signed into 0CLIENT01 permission to view and modify data in `C:\Shares\SalesData` while not assigning `John Smith` any permissions. 


---

#### OU groups assignment
Created and assigned new groups. Nested `GG_Sales` under `DL_SalesData_Modify` and `GG_IT_Admins` under `DL_SalesData_FullControl`.

![List of newly created groups](groups-and-permissions/OU-Groups.png)

---

#### Icacls and share verification
Showed verified share and icacls output on `DC01` VM.
![Terminal showing share verification](groups-and-permissions/icacls-output.png)

---

#### Security tab verification
This group was given certain permissions giving them full control over the SalesData folder.
![Permissions for SalesData](groups-and-permissions/security-tab.png)

---

#### Permission successfully granted
User `Mark Henry` is given permission to view and modify data at the location through `GG_Sales` and `DL_SalesData_Modify`.

![Mark's successful file modification](groups-and-permissions/CLIENT01-proof.png)

---

#### Access gets denied
User `John Smith` is denied access to view the data at the location and is given a permission error when an attempt is made.

![John's denied access](groups-and-permissions/denied-access.png)

---

<br>

## Mapping a Drive with Group Policy
The goal of this section was to give the Sales team the `SalesData` share as an `S:` drive when they sign in without setting it up by hand on each computer, while users outside of Sales don't get it.

### Steps

- Created a GPO named `Map S Drive - Sales` and linked it to `lab.local`
- Set the security filtering to `GG_Sales` and removed `Authenticated Users` so only Sales team members get the policy
- Gave `Authenticated Users` the `Read` permission on the `Delegation` tab, since the computer needs to read a policy before it can apply to a user
- Added a mapped drive under `User Configuration > Preferences > Windows Settings > Drive Maps` that points `S:` to `\\DC01\SalesData`

I linked the GPO to the domain instead of the `Sales` OU so that `gpresult` could also show why a user outside of Sales doesn't get the drive.

### Who gets the drive

| User       | OU          | In `GG_Sales` | Gets `S:` | `gpresult` shows                |
| ---------- | ----------- | ------------- | --------- | ------------------------------- |
| Mark Henry | `Sales`     | Yes           | Yes       | Applied                         |
| John Smith | `Employees` | No            | No        | Filtered out, Denied (Security) |

### Verification

On DC01:
```powershell
Get-GPPermission -Name "Map S Drive - Sales" -All | Format-Table @{n='Who';e={$_.Trustee.Name}}, Permission
```

On CLIENT01, as each user:
```
gpresult /r /scope user
```

---

#### GPO permissions
`GG_Sales` can apply the policy, while `Authenticated Users` can only read it.

![GPO permissions in PowerShell](group-policy-images/GGSales-auth.png)

---

#### Drive mapped for Sales
`Mark Henry` gets the `S:` drive, and `gpresult` lists the policy as applied.

![Mark's S: drive and gpresult output](group-policy-images/mhenry-mapped.png)

---

#### Drive not mapped outside of Sales
`John Smith` doesn't get the drive, and `gpresult` shows the policy as `Denied (Security)`.

![John's gpresult output with no S: drive](group-policy-images/jsmith-not-mapped.png)

### Issue I ran into
John didn't get the drive, but his `gpresult` didn't list the policy at all, so it couldn't show why. The output showed that his policy was last applied a while earlier, so the results were out of date. To fix this, I ran `gpupdate /force` as John and then `gpresult` again, which showed the policy as filtered out.

---

<br> 
 

## Password and Account Lockout Policies
This section is to make a custom password policy for the entire domain, lock an account after too many attempts, then reset the user from `DC01` like you would in a professional environment.
 
### Steps
 
- Changed the `Default Domain Policy`, since domain accounts only follow the password and lockout settings set at the top of the domain, not on an OU
- Set the minimum password length under `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`
- Set the three lockout settings under `Account Lockout Policy` in the same place
- Ran `gpupdate /force` on `DC01` and checked the new values in PowerShell
- Entered wrong passwords for `John Smith` on `CLIENT01` until his account locked
- Found the locked account from `DC01` and unlocked it
 
### Policy settings
 
| Setting | Value | Why |
| ----------------------------------- | ------------- | ------------------------------------------------------------- |
| Minimum password length | 14 characters | Longer passwords are harder to guess |
| Account lockout threshold | 10 attempts | Stops repeated guessing but still allows for typos |
| Account lockout duration | 30 minutes | The account unlocks by itself if nobody unlocks it first |
| Reset account lockout counter after | 30 minutes | Wrong attempts stop counting after this long |
 
I left the other password settings as they were: complexity on, the last 24 passwords remembered, and a maximum age of 42 days.
 
### Verification
 
On DC01:
```powershell
# Check the policy
Get-ADDefaultDomainPasswordPolicy
 
# Find locked accounts
Search-ADAccount -LockedOut
 
# Unlock the user and check it worked
Unlock-ADAccount JohnSmith32
Get-ADUser JohnSmith32 -Properties LockedOut
```
 
---
 
#### Policy applied
`DC01` shows the new password length and lockout settings for `lab.local`.
 
![Password and lockout policy in PowerShell](lockout-images/pw-policy-verification.png)
 
---
 
#### Account locked out
`John Smith` can't sign in to `CLIENT01` after too many wrong passwords.
 
![John's locked out message on CLIENT01](lockout-images/locked-account.png)
 
---
 
#### Account unlocked from DC01
`Search-ADAccount` shows John's account as locked. After `Unlock-ADAccount`, `LockedOut` changes to `False`.
 
![John's account before and after unlocking](lockout-images/locked-unlocked-verfication.png)
 
---
 