# Ignition — HackTheBox Writeup

**Platform:** HackTheBox · Starting Point  
**Difficulty:** Very Easy | **OS:** Linux  
**Vulnerability:** Default Credentials on Magento  
**Techniques:** Virtual Host enumeration · Directory Brute Force  
**Date:** February 12, 2026

---

## Overview

Ignition is a Linux machine running **Magento**, a popular PHP e-commerce CMS.
The attack is straightforward: identify the virtual host, find the admin panel with Gobuster, and log in using default credentials.

---

## Steps

### 1. Nmap scan

```bash
nmap -p- 10.129.1.27
nmap -sV -sC -p 22,80 10.129.1.27
```

| Port | Service | Version |
|------|---------|---------|
| 22/tcp | SSH | OpenSSH |
| 80/tcp | HTTP | nginx 1.14.2 |

---

### 2. Identifying the Virtual Host

Visiting `http://10.129.1.27/` returns a 302 redirect. I use curl to inspect the response headers:

```bash
curl -v http://10.129.1.27/
```

The `Location` header reveals the virtual host:

```
Location: http://ignition.htb/
```

I add it to `/etc/hosts` so my machine can resolve the domain:

```bash
echo "10.129.1.27 ignition.htb" | sudo tee -a /etc/hosts
```

---

### 3. Directory brute force with Gobuster

I run Gobuster to find hidden directories on the web server:

```bash
gobuster dir -u http://ignition.htb/ -w /usr/share/wordlists/dirb/common.txt
```

Gobuster finds `/admin` with status 200. Full URL:

```
http://ignition.htb/admin
```

---

### 4. Login with default credentials

I navigate to `http://ignition.htb/admin` and try common Magento default credentials.
The working combination is:

```
Username: admin
Password: qwerty123
```

Login successful. ✅

---

### 5. Flag

After login the flag is visible directly on the Magento Dashboard:

```
797d6c988d9dc5865e010b9410f247e0
```

**Flag obtained** ✅

---

## Lessons learned

- **Virtual Host** — a server can host multiple sites with different names. If a redirect reveals a hostname, always add it to `/etc/hosts` to be able to browse it
- **Gobuster** — essential tool for brute-forcing hidden directories and files on web servers
- **Magento** — popular PHP e-commerce CMS, admin panel usually at `/admin`. Always test default credentials
- **Default credentials** — a very common vulnerability, always one of the first things to try during a pentest
- **302 redirect** — a redirect can leak information about the server's virtual host configuration

---

*Writeup by Olga · HackTheBox Starting Point · February 12, 2026*
