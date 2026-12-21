# Lab 3: Network Traffic Analysis with Wireshark

## Objective
Capture traffic between Kali and Metasploitable 2 and compare unencrypted and encrypted protocols.

## Environment
- Kali Linux: 192.168.56.101
- Metasploitable 2: 192.168.56.102
- Wireshark, capturing on `eth0` in an isolated host-only network

[Capture file](lab3-capture.pcapng)

## Findings

### 1. ICMP (ping)
Filter: `icmp`. I saw 4 echo requests and 4 replies.

![ICMP](screenshots/01-icmp.png)

### 2. HTTP
Filter: `http`. The `GET /` request and `200 OK` response are not encrypted.

![HTTP](screenshots/02-http.png)

### 3. FTP
Filter: `ftp`. The username and password are visible in plain text, including mistyped attempts.

![FTP](screenshots/03-ftp-password.png)

### 4. SSH
Filter: `ssh`. After the key exchange, the login and session are encrypted.

![SSH](screenshots/04-ssh-encrypted.png)

## Summary

| Protocol | Encrypted | Safer choice |
|---|---|---|
| HTTP | No | HTTPS |
| FTP | No | SFTP |
| SSH | Yes | Keep it updated and use keys |

## What I learned
- Anyone who can capture FTP traffic can read the password
- Encryption hides the content, but IP addresses and packet sizes remain visible
- Wireshark filters make it quick to find specific traffic

> All traffic was captured in my own lab.