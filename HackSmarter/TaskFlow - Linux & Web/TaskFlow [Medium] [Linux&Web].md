# Objective
You have been hired to perform a penetration test against the client's development infrastructure. The dev team relies heavily on a project management application, which they have provided you access to.

Your task is to start as an unauthenticated attacker, identify all vulnerabilities, and demonstrate full impact by compromising the underlying host (if possible).

The client has provided you with VPN access to their environment, but no other information.

# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 10.0.29.166 -vv

Nmap scan report for 10.0.29.166
Host is up, received user-set (0.094s latency).
Scanned at 2026-12-26 17:27:21 GMT for 128s
Not shown: 65533 filtered tcp ports (no-response)
PORT   STATE SERVICE REASON
22/tcp open  ssh     syn-ack
80/tcp open  http    syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 127.89 seconds
```

## Nmap
```python

```