# IT Support Home Lab

A virtual lab I built to practice Windows Server admin, Active Directory,
and some common help desk troubleshooting.

## Environment
- Host: VirtualBox
- Domain Controller: Windows Server 2022 (DC01)
- Network: NAT adapter + internal network

## Domain Controller Setup
- Created the DC01 VM (2 CPUs, 4 GB RAM, 50 GB disk)
- Added a second network adapter on an internal network
- Installed Windows Server 2022 Standard (Desktop Experience)
- Renamed the server to DC01
- Set a static IP on the LAB adapter: 192.168.10.10 / 255.255.255.0
- Pointed DNS to itself (192.168.10.10)

### Verification
![ipconfig output #1](screenshots/ipconfig-all_1.png)
![ipconfig output #2](screenshots/ipconfig-all_2.png)
![Ping test](screenshots/ping-test.png)

### Issues I ran into
- **I couldn't find any drives" during install:** the VM had no virtual hard
  disk attached. Fixed it by adding a 50 GB VDI under Settings > Storage.
- **Install looped back to setup:** the VM kept booting from the ISO. Fixed by
  removing the ISO from the virtual drive.
