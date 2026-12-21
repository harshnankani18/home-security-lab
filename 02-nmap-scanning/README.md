	# Lab 2: Network Scanning with Nmap

## Objective
Find the open ports, services and operating system of my Metasploitable 2 VM, assess the risks and suggest fixes.

## Environment

| Machine | Role | IP address |
|---|---|---|
| Kali Linux | Scanner | 192.168.56.101 |
| Metasploitable 2 | Target | 192.168.56.102 |

Tool: Nmap 7.95, on an isolated host-only network.

## Steps

### 1. Host discovery
```bash
nmap -sn 192.168.56.102
```
Checks that the target is up without scanning ports.

![Host discovery](screenshots/01-host-discovery.png)

### 2. Default port scan
```bash
nmap 192.168.56.102
```
Scans the 1,000 most common TCP ports. **Result:** 23 open.

![Port scan](screenshots/02-port-scan.png)

### 3. Service version detection
```bash
nmap -sV 192.168.56.102
```
Identifies the software behind each open port.

![Service versions](screenshots/03-service-versions.png)

### 4. Operating system detection
```bash
sudo nmap -O 192.168.56.102
```
**Result:** Linux 2.6.9 - 2.6.33 (estimate).

![OS detection](screenshots/04-os-detection.png)

### 5. Full port scan
```bash
sudo nmap -sV -p- -oN full-scan.txt 192.168.56.102
```
Scans all 65,535 TCP ports. **Result:** 30 open. See the [full output](full-scan.txt).

![Full scan](screenshots/05-full-scan.png)

## Key findings

| Port | Service | Risk | Fix |
|---|---|---|---|
| 21 | vsftpd 2.3.4 | Version known for a backdoor (CVE-2011-2523) | Replace with a trusted, updated version |
| 23 | Telnet | Unencrypted logins | Disable and use SSH |
| 1524 | Bindshell | Open root shell | Stop it, block the port and rebuild the system |
| 3632 | distccd | May allow remote command execution (CVE-2004-2687) | Disable or restrict to trusted hosts |
| 6667 | UnrealIRCd | Some releases had a backdoor | Remove or reinstall a verified version |

These risks are based on detected services and versions. I did not exploit them.

## Recommendations
- Disable services that aren't needed
- Update outdated software
- Use a firewall to allow only required ports
- Replace unencrypted protocols with encrypted ones

## What I learned
- The default scan missed 7 open ports that the full scan found
- Version detection helps identify outdated software
- Closing unused services reduces the attack surface

> All scanning was done on my own isolated lab.