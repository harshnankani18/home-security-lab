# Lab 4: Linux Hardening

## Objective
Harden an Ubuntu Server VM with SSH key authentication, a firewall and Fail2ban, and measure the change with a Lynis audit.

## Environment

| Machine | Role | Address |
|---|---|---|
| Ubuntu Server 26.04 LTS | Hardened server | 192.168.56.103 |
| Kali Linux | Client | 192.168.56.101 |

Ubuntu used a NAT adapter for downloads and a host-only adapter for the lab network.

## Steps

### 1. Baseline audit
I installed Lynis and audited the system before making changes.

```bash
sudo lynis audit system
```
**Hardening index: 64** (254 tests)

![Lynis before](screenshots/01-lynis-before.png)

### 2. SSH key authentication
I created an ed25519 key on Kali, copied it to Ubuntu and confirmed I could log in without a password.

```bash
ssh-keygen -t ed25519
ssh-copy-id xero@192.168.56.103
ssh xero@192.168.56.103
```

![SSH key login](screenshots/02-ssh-key-login.png)

### 3. Disable password and root login
I only did this after key login worked, to avoid locking myself out.

```bash
printf 'PasswordAuthentication no\nPermitRootLogin no\n' | sudo tee /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'
```
Both settings show `no`. Key login still works afterwards.

![SSH config](screenshots/03-ssh-config.png)
![Key login after hardening](screenshots/03c-key-login-after-hardening.png)

### 4. Firewall
I allowed SSH first and then enabled UFW with incoming traffic denied by default.

```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

![Firewall](screenshots/04-firewall.png)

### 5. Fail2ban
I enabled the `sshd` jail with 3 allowed failures and a 10-minute ban.

```ini
[sshd]
enabled = true
backend = systemd
maxretry = 3
bantime = 10m
```

After repeated failed SSH attempts, Fail2ban banned the attacking IP, 192.168.56.1, which is my host machine.

![Fail2ban](screenshots/05-fail2ban.png)

### 6. Audit after hardening
```bash
sudo lynis audit system
```
**Hardening index: 67** (255 tests)

![Lynis after](screenshots/06-lynis-after.png)

## Results

| Measure | Before | After |
|---|---|---|
| Lynis hardening index | 64 | 67 |
| SSH password login | Allowed | Disabled |
| SSH root login | Default | Disabled |
| Firewall | Off | On, SSH only |
| Brute-force protection | None | Fail2ban |

The score rose by 3 points. Lynis also checks areas I didn't change, such as the kernel, file permissions and logging, so more hardening is possible.

## Challenges
- **Connection refused:** I first used the NAT address (10.0.2.15), which doesn't reach another VM. I added a host-only adapter and used its `192.168.56.x` address.
- **No identities found:** I hadn't created an SSH key yet, so `ssh-copy-id` had nothing to copy.
- **Fail2ban ignored my setting:** I misspelled `maxretry` as `maretry`, so Fail2ban used its default of 5. I found it with `fail2ban-client get sshd maxretry` and fixed the file.

## What I learned
- Test key login before disabling passwords, or you can lock yourself out
- Allow SSH in the firewall before enabling it
- Fail2ban silently ignores misspelled settings, so check the value it is actually using
- One security score shows only part of the picture

> All testing was done in my own lab.