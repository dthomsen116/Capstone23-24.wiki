# Intro
This milestone I chose to set up was inspired a bit by [SYS-350](https://github.com/dthomsen116/SYS-350) and I decided to create a virtual environment in which I would be able to test different applications and software. Along with this server brought a bit of trial and error learning the [ProxMox](https://www.proxmox.com/en/) interface, however, it was relatively straight forward and I have included a mini-build doc of the server I put together and my plans with it. 

# Objectives:
Before going into the build doc, I would like to state what the objectives of this project are:

- [x] Research different tools, applications, services, etc. and begin a running [database](https://github.com/dthomsen116/Capstone23-24/wiki/Database) of this information
> (Started but havent been able to test anything yet)
- [x] Source Hardware and build the Physical PC that would be needed for the ProxMox Host
- [x] Install and Manage the [ProxMox server](https://github.com/dthomsen116/Capstone23-24/wiki/Design-Project-1-Objectives/#proxmox) so that it would be operational for Virtualization
- [x] Create a [P2P VPN Tunnel](https://github.com/dthomsen116/Capstone23-24/wiki/Design-Project-1-Objectives/#VPN) so that it would be operational for Virtualization so that with my laptop I am able to access and work on the server remotely
- [x] Create a working environment that can be utilized for sandboxing

# Build Doc

 ## ProxMox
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

> ### Install: 
> The actual [install for ProxMox](https://www.proxmox.com/en/proxmox-virtual-environment/get-started) was relatively simple. It was an ISO installation which needed to be turned into a bootable image, then used to boot the PC. Once it was booted and I was able to access it remotely, I was met with the following interface:

> ![image](https://github.com/dthomsen116/Capstone23-24/assets/71229951/78657df7-05f4-45fc-b2e7-09ba248ecfff)

> The first thing I did was initialize the disks so that they were able to be accessed by the system and then I ran a system update and it was ready to go for the most part.

---

## Host Creation

Once the server was up and running, I had to set up a few background configurations and management, then I was able to create my first virtual machine. This was just a basic ubuntu server VM I used to test the abilities of the ProxMox. I had wanted to test out the host creation by making a mincraft server, as that was a simple project and had allowed me to work with forwarding ports through the server/firewall using NAT configurations within my router as well as local firewall rules on the machine. This had worked without any issues so I was able to move on to the VPN Tunnel. 

![image](https://github.com/dthomsen116/Capstone23-24/assets/71229951/cc896a59-cf8c-4b8e-86c0-ceebb78be003)

---

## VPN/Remote Connection to the server
This part I struggled with and had gone through a few different options:

- Windows built in VPN to a virtual machine installed on the plex -- This worked alright short-term, but was not near the ideal outcome and took much work for a sub-par outcome
- Wireguard P2P -- This was a possible option and one that was recommended by friends running a plex with this as their remote connection option. I had issues with this personally but believe with a bit more trial and error I could have made this work
-OpenVPN P2P -- I had tried this as I am familiar with this interface and hoped it would be slightly better than the wireguard-install* 

With this, I had decided on [openvpn](https://openvpn.net/) which was what the school was using for the exact same purpose, remote connection to campus internet. I was able to find a step-by-step of the process [here](https://www.youtube.com/watch?v=m4i_kkx50lw). In this video, he walks through the creation of a container within ProxMox, as well as configuring it, and running the install-scripts. I followed this video pretty much exactly with a couple of minor tweaks and it had worked much more smoothly than the attempted wireguard install. 

> \* A note: Early into looking into this, I found two scripts dedicated to easily installing and configuring both [WireGuard](https://github.com/angristan/wireguard-install) and [OpenVPN](https://github.com/angristan/openvpn-install), and used them. This was also mentioned in the video but wanted to link them here as well. 
---

## Demonstration

The demonstration is going to be the most simple way to show off all of the objectives in one; Connect to the ProxMox Server from outside of my home network and create a desktop made for accessibility that can be the subject of following tests or projects. 

### Connection to VPN
<p>
<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/87e9283d-4e69-4a5c-944e-23306a3ff96a" alt="VPN" width="400"/>
</p>

<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/20ad5cf9-a64b-4f94-8992-fa8f39bbf701" alt="VPN" width="400"/>


### Connection to server from OpenVPN

<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/2ab0241d-d78e-4ab9-85b2-bb0dcb53e4c7" alt="ProxCon" width="400"/>


### Create a desktop for Tool Sandboxing


<p>
<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/1b0e545e-dedd-499a-b544-c3a8d4723242" alt="Create" width="500"/>
</p>

<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/83923b09-785d-480d-8dd7-9f774217236a" alt="Resouces" width="500"/>


> Creating a Windows 10 machine was a bit more work than just booting the ISO and having it update. I had to include the additional media of the windows drivers (included in CD DRIVE ide0). These were necessary for installing the necessary drivers for the computer to function. [Here](https://poweradm.com/install-windows-proxmox-vm/) is the source I used for installation. 

<img src="https://github.com/dthomsen116/Capstone23-24/assets/71229951/2fbb7298-5851-4d8d-ad2a-76e5afb2ecca" alt="Desktop" width="500"/>


---

# Moving Forward:

- Work on improving and collecting different tools to add to the database. 
- Look into the default accessibility settings within windows, as well as different distributions of linux. I also plan to use a Mac laptop to explore the Mac OS as creating a Mac VM is quite difficult as well as questionably legal. 
- Work on testing out these tools and applications
- Look into hardware that can also be applied and include it in the database. 