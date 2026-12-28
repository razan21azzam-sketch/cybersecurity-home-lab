<img width="1600" height="858" alt="project1-ping-test png" src="https://github.com/user-attachments/assets/2a03f890-6e05-4f5e-8747-4f091a56f1b9" />
# Cybersecurity Home Lab

## Overview
Im a second-year engineering student who is diving into the world of cybersecurity, for this matter, I've built a virtual hacking lab on my laptop using VirtualBox, with Kali Linux acting as the attacker machine and Metasploitable 2 as a deliberately vulnerable target. My goal is to practice cybersecurity in a legal and safe matter, without touching any real systems. 

## Lab Setup
| Machine | Role | OS | RAM | CPUs | Network |
|---|---|---|---|---|---|
| Kali Linux 2026.3 | Attacker | Debian-based Linux (64-bit) | 4 GB | 2 | NAT + Host-only |
| Metasploitable 2 | Target | Ubuntu-based Linux (32-bit) | 512 MB | 1 | Host-only |

**Host:** Windows laptop, 12 GB RAM, Oracle VirtualBox

## Network Design
- **Kali** has two network adapters:
  - **NAT**: which gives Kali internet access for updates and tools
  - **Host-only**: connects Kali to the private lab network
- **Metasploitable** is on **host-only only**. It has no internet access and can't be reached from outside, because it's intentionally full of vulnerabilities.
- Lab network range: `192.168.56.x` (target IP: `192.168.56.101`)

## Steps
1. Installed Oracle VirtualBox on Windows
2. Downloaded the official Kali Linux VirtualBox image and imported it (4 GB RAM, 2 CPUs)
3. Created a new VM for Metasploitable 2 using its existing virtual disk (.vmdk)
4. Set Metasploitable's network to host-only **before** its first boot, to keep it isolated
5. Added a second, host-only adapter to Kali so it could reach the lab network
6. Found the target's IP on Metasploitable with `ifconfig`
7. Tested the connection from Kali with `ping 192.168.56.101`
8. Took snapshots of both machines as restore points

## Result
Kali successfully reached Metasploitable. Kali sent 20 ICMP echo requests, and Metasploitable sent back an echo reply to each one of them, proving that the two machines are connected over the host-only network. Kali showed the following data:
**20 packets transmitted, 20 received, 0% packet loss** (average round trip ~0.5 ms).

![Ping test from Kali to Metasploitable](project1-ping-test.jpeg)

## Problems & Fixes
- **VM crashed ("Aborted") while taking a snapshot.** I took the snapshot while Kali was running, so VirtualBox tried to save all 4 GB of its RAM to my hard drive (HDD), which failed.
  **Fix:** shut the VM down properly first, then take the snapshot while it's powered off. Only the disk state is saved, which is faster and safer.
- **Keyboard and mouse stuck inside the VM** (Windows shortcuts like screenshots stopped working).
  **Fix:** press the **Right Ctrl** "host key" to release them back to Windows. For clean screenshots of the VM, I used VirtualBox's own **View → Take Screenshot**.

## What I Learned
- How virtualization works: running several isolated computers on one laptop
- The difference between **NAT** (internet access, VMs isolated from each other) and **host-only** (private network between the VMs and host, no internet)
- Why vulnerable machines must be isolated from the internet
- Basic Linux commands: `ifconfig` (show network settings), `ping` (test connectivity), `sudo poweroff` (safe shutdown)
- How to use snapshots as restore points

## Next Steps
Project 2: scan the target with **Nmap** to find open ports and services, and capture traffic with **Wireshark** to see unencrypted logins in plain text.
