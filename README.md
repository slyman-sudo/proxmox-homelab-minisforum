# Proxmox Homelab – Minisforum Mini PC

## Overview
This project documents the installation and configuration of a Proxmox VE virtualization server on a Minisforum NAB6 Lite mini PC. The system is used as a home infrastructure lab to practice virtualization, Linux administration, and networking technologies.

## Hardware Used
- Minisforum NAB6 Lite Mini PC
- Intel Core i5-12600H CPU
- NVMe SSD
- Bootable USB installer created with Rufus
- Ethernet network connection

## Installation Steps
1. Downloaded the Proxmox VE ISO
2. Created a bootable USB using Rufus
3. Booted the Minisforum PC from the USB drive
4. Installed Proxmox VE as a bare-metal hypervisor
5. Configured management network interface
6. Accessed the Proxmox web interface

## Features
- Bare metal hypervisor installation
- Virtual machine hosting
- Linux virtualization environment
- Network bridge configuration

## Purpose of the Lab
This lab will be used to practice:

- Linux system administration
- Networking configuration
- Virtual infrastructure management
- Future projects including pfSense, Active Directory, and Kubernetes

## Future Plans
- Deploy Linux virtual machines for LPI Linux Essentials labs
- Create a pfSense firewall VM
- Build a Windows Server Active Directory environment
- Implement VLAN segmentation
## Lab Network Architecture

```
Internet
   │
Router
   │
Proxmox Host (Minisforum)
   ├── Linux VM
   ├── pfSense Firewall VM
   └── Windows Server VM
```