# Lab 1: Home Security Lab

An isolated virtual lab with an attacking machine and a vulnerable target, built as the base for my security practice.

## Objective
- Run Kali Linux and Metasploitable 2 side by side in VirtualBox
- Keep the vulnerable machine off the internet using a host-only network
- Confirm that the two machines can communicate

## Environment

| Machine | Role | IP address |
|---|---|---|
| Kali Linux | Attacking/testing machine | 192.168.56.101 |
| Metasploitable 2 | Vulnerable target | 192.168.56.102 |

## Network diagram
```mermaid
graph LR
    A["Kali Linux<br>192.168.56.101"] <-->|Host-only network| B["Metasploitable 2<br>192.168.56.102"]
```

## Steps

### 1. Set up the virtual machines
I set up both VMs in VirtualBox and ran them together.

![Both VMs running](screenshots/01-virtualbox-vms.png)

### 2. Configure the network
I attached Adapter 1 on both VMs to the same Host-only Adapter.

![Metasploitable network settings](screenshots/02a-metasploitable-network.png)
![Kali network settings](screenshots/02b-kali-network.png)

### 3. Find the IP addresses
I used `ip a` on Kali and `ifconfig` on Metasploitable.

![Kali IP address](screenshots/03-kali-ip.png)
![Metasploitable IP address](screenshots/04-metasploitable-ip.png)

### 4. Test the connection
From Kali, I ran:

```bash
ping -c 4 192.168.56.102
```

**Result:** 4 packets sent, 4 received, 0% packet loss.

![Successful ping](screenshots/05-ping-success.png)

## Challenge faced
I typed the Metasploitable username into the Metasploit console on Kali and got an "Unknown command" error. I learned that Metasploit is a tool inside Kali, while Metasploitable is a separate target VM.

## What I learned
- A host-only network keeps a vulnerable machine separated from the internet
- How to find IP addresses on two Linux systems
- How to use `ping` to verify network connectivity

## Next lab
Scanning the target with Nmap to find open ports and services.

> This lab is for learning only. All testing is done on machines I own.