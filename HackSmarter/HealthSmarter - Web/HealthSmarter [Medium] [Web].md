# Objective
Health Smarter is releasing a new portal for patients and employees to manage appointments and healthcare data. You have been hired to perform a full web application penetration test against this portal. Identify all vulnerabilities and demonstrate impact by gaining access to the admin portal (if possible).

After searching for breached credentials on DeHashed, you have identified a list of potential usernames and passwords, which are attached below.

# Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 10.0.16.113 -vv

Nmap scan report for 10.0.16.113
Host is up, received user-set (0.093s latency).
Scanned at 2026-12-19 23:00:19 GMT for 61s
Not shown: 65533 closed tcp ports (conn-refused)
PORT   STATE SERVICE REASON
22/tcp open  ssh     syn-ack
80/tcp open  http    syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 61.66 seconds
```

# SSH (22)
```python
❯❯❯ ssh root@10.0.16.113                               
The authenticity of host '10.0.16.113 (10.0.16.113)' can't be established.
ED25519 key fingerprint is: SHA256:2czT+apyDRwKEjeSk/H5GAFyqLzDCPm6agO7oxVPRIw
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.16.113' (ED25519) to the list of known hosts.
root@10.0.16.113: Permission denied (publickey).
```

Key based auth, more secure

# HTTP (80)

I have been provided with both a username and password list

![808](Pasted%20image%2020261219230937.png)

The landing page is a login form

![](Pasted%20image%2020261219231026.png)

On attempting a login request i see it makes a request to an API

# Brute force on logon portal

Ill attempt a brute force using the user and password list given to me

