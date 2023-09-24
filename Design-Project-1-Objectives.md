# Intro
This milestone I chose to set up was inspired a bit by [SYS-350](https://github.com/dthomsen116/SYS-350) and I decided to create a virtual environment in which I would be able to test different applications and software. Along with this server brought a bit of trial and error learning the [ProxMox](https://www.proxmox.com/en/) interface, however, it was relatively straight forward and I have included a mini-build doc of the server I put together and my plans with it. 

## Objectives:
Before going into the build doc, I would like to state what the objectives of this project are:
 
- [x] Source Hardware and build the Physical PC that would be needed for the ProxMox Host
- [x] Install and Manage the [ProxMox server](https://github.com/dthomsen116/Capstone23-24/wiki/Design-Project-1-Objectives/#proxmox) so that it would be operational for Virtualization
- [x] Create a [P2P VPN Tunnel](https://github.com/dthomsen116/Capstone23-24/wiki/Design-Project-1-Objectives/#VPN) so that it would be operational for Virtualization so that with my laptop I am able to access and work on the server remotely
- [x] Create a working environment that can be utilized for sandboxing

## Build Doc

---

 ### ProxMox
> #### Hardware:
> I wanted this server to not only have enough storage to create a single desktop, but an entire virtual environment.
> ```
> CPU: Intel i7-5820K
> RAM: 64 GB DDR4
> GPU: NVIDIA Geforce GTX 1080Ti
> Storage: 3x - 1 TB Hard Drives
> ```

> ![image](https://github.com/dthomsen116/Capstone23-24/assets/71229951/3fc9acc6-3d6d-4e74-8bf4-4e9a522c9c86)

> <img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/9dd1dc04-c416-43fe-a425-1132181201b4" alt="Bonzo" width="150"/>

---

> #### Install: 
> The actual [install for ProxMox](https://www.proxmox.com/en/proxmox-virtual-environment/get-started) was relatively simple. It was an ISO installation which needed to be turned into a bootable image, then used to boot the PC. Once it was booted and I was able to access it remotely, I was met with the following interface:

> ![image](https://github.com/dthomsen116/Capstone23-24/assets/71229951/78657df7-05f4-45fc-b2e7-09ba248ecfff)

> The first thing I did was initialize the disks so that they were able to be accessed by the system and then I ran a system update and it was ready to go for the most part.

---

### VPN





## Content
Objectives
Multiple Discrete tasks (your choice)
Demonstration - pilot test/sandbox evironment - ProxMox

## 
https://github.com/angristan/openvpn-install // openvpn-install tool
https://www.youtube.com/watch?v=m4i_kkx50lw // openvpn install