# Raspberry Pi Firewall Setup

## Overview

This project demostrate how to install and configure UFW on a Raspberry Pi 4 running Raspberry Pi OS. the objective is to improve the system's security by controlling incoming and outgoing trafic while allowing only essential services.

---

## Requirements

- Raspberry Pi 4
- Raspberry Pi OS
- Internet connection
- Administrator (sudo) privilages

---

## Installation

Update the Os (Operating system):

```bash
sudo apt update
sudo apt upgrade -y
```

Install the Frewall:

```bash
sudo apt install ufw -y
```

Verify the installation:

```bash
ufw --version
```

---

## Firewall Configuration

Allow SSH before enabling the firewall:

```bash
sudo ufw allow openSSH
```

Configure the default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Enable the firewall rules:

```bash
sudo ufw status numbered
```

---

## Verification

The following commands were used to verify te firewall configuration: 

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show added
```

The output confirmed that:

- UFW is active
- The firewall starts automatically during system boot.
- SSH traffic is allowed.
- Incoming traffic is denied by default.
- Outgoing traffic is allowed by default.

---

## Maintenance

To keep the firewall up to date; 

```bash
sudo apt update
sudo apt upgrade -y
```

To check the firewall status: 

```bash
sudo ufw status verbose
```

To review the configured rules:

```bash
sudo ufw status numbered
```

---

## Security Best Practices

- Keep Raspberry Pi OS updated.
- Only allow services that are required
- Use strong passwords or SSH keys. 
- Regularly review firewall rules.
- Monitor firewall logs for suspicious activity.
