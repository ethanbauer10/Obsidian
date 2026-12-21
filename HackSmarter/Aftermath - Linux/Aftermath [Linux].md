# Objective
You have been assigned a penetration test against a Linux server in the client's network. Your objective is to gain root access. The client has planted three flags on the system, retrieving each of these flags demonstrates impact.

Another team member pulled down a list of names and passwords from DeHashed... but are unsure if any of them are valid.

# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 10.0.27.236 -vv

Nmap scan report for 10.0.27.236
Host is up, received user-set (0.093s latency).
Scanned at 2026-12-21 17:30:44 GMT for 64s
Not shown: 65532 closed tcp ports (conn-refused)
PORT   STATE SERVICE REASON
22/tcp open  ssh     syn-ack
25/tcp open  smtp    syn-ack
80/tcp open  http    syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 64.89 seconds
```

## Nmap
```python

```