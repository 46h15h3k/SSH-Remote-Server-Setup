# AWS EC2 SSH Multi-Key Access + Fail2Ban

> 📌 Project page: (https://roadmap.sh/projects/ssh-remote-server-setup)

## Overview

This project demonstrates core Linux/DevOps fundamentals around secure remote access:

- Generating and managing multiple SSH key pairs
- Configuring `authorized_keys` for multi-key access on a single user account
- Using SSH client config (`~/.ssh/config`) to simplify connections via aliases
- Hardening SSH against brute-force login attempts with Fail2Ban

## Architecture

```
Local Machine                          AWS EC2 Instance
┌─────────────────┐                    ┌──────────────────────┐
│ server_key1      │ ── SSH (22) ──►   │ ~/.ssh/authorized_keys│
│ server_key2      │ ── SSH (22) ──►   │  - server_key1.pub    │
│ ~/.ssh/config    │                    │  - server_key2.pub    │
│  (aliases)        │                    │ Fail2Ban (sshd jail) │
└─────────────────┘                    └──────────────────────┘
```

## Prerequisites

- An AWS EC2 Linux instance (Amazon Linux or Ubuntu)
- The `.pem` key pair created at instance launch (for initial access)
- OpenSSH installed locally (macOS/Linux native, or WSL/Git Bash on Windows)

## Setup

### 1. Generate two local SSH key pairs

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/server_key1
ssh-keygen -t ed25519 -f ~/.ssh/server_key2
```

### 2. Connect to the instance using the AWS launch key

```bash
# Amazon Linux
ssh -i aws-key.pem ec2-user@<SERVER-IP>

# Ubuntu
ssh -i aws-key.pem ubuntu@<SERVER-IP>
```

### 3. Prepare `~/.ssh` on the server

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

### 4. Add both public keys to `authorized_keys`

```bash
cat ~/.ssh/authorized_keys
```

Append the contents of `server_key1.pub` and `server_key2.pub` (each on its own line), then lock down permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

### 5. Verify both keys work

```bash
ssh -i ~/.ssh/server_key1 ec2-user@<SERVER-IP>
ssh -i ~/.ssh/server_key2 ec2-user@<SERVER-IP>
```

### 6. Configure SSH aliases

`~/.ssh/config`:

```
Host aws-key1
    HostName <SERVER-IP>
    User ec2-user
    IdentityFile ~/.ssh/server_key1

Host aws-key2
    HostName <SERVER-IP>
    User ec2-user
    IdentityFile ~/.ssh/server_key2
```

```bash
chmod 600 ~/.ssh/config
```

Connect with:

```bash
ssh aws-key1
ssh aws-key2
```

**Optional — single alias, multiple keys:**

```
Host myserver
    HostName <SERVER-IP>
    User ec2-user
    IdentityFile ~/.ssh/server_key1
    IdentityFile ~/.ssh/server_key2
    IdentitiesOnly yes
```

## Stretch Goal: Harden SSH with Fail2Ban

**Ubuntu**

```bash
sudo apt update
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Amazon Linux**

```bash
sudo dnf install epel-release -y
sudo dnf install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Enable the SSH jail** — `/etc/fail2ban/jail.local`:

```ini
[sshd]
enabled = true
port = ssh
maxretry = 5
findtime = 10m
bantime = 1h
```

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

## Results

- ✅ Two independent SSH key pairs generated and authorized on the same EC2 user
- ✅ Passwordless access verified with both keys individually
- ✅ SSH aliases configured for one-word connections (`ssh aws-key1`)
- ✅ Fail2Ban actively banning IPs after repeated failed SSH attempts

## Key Takeaways

- `authorized_keys` supports multiple public keys per user — useful for shared access or backup credentials without sharing a single private key.
- `IdentitiesOnly yes` prevents SSH from trying every key in `~/.ssh` before the intended one, avoiding "too many authentication failures" errors.
- Fail2Ban provides a lightweight, effective first line of defense against SSH brute-force attempts, complementing (not replacing) security groups and key-only auth.

## Tech Stack

`AWS EC2` · `OpenSSH` · `Fail2Ban` · `Linux (Amazon Linux / Ubuntu)`

---

Part of a series of hands-on DevOps/Linux projects based on the [roadmap.sh](https://roadmap.sh) DevOps curriculum.
