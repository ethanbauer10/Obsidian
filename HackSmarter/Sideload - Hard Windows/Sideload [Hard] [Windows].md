# Objective
As a member of the Red Team, your objective is to establish initial access by compromising a critical Windows workstation. While this machine is currently in a workgroup and not domain-joined, it serves as a strategic pivot point. Successfully gaining a foothold here is essential for the team to advance laterally and achieve the engagement's primary objectives.

# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 10.0.26.97 -vv

Completed Connect Scan at 17:23, 127.55s elapsed (65535 total ports)
Nmap scan report for 10.0.26.97
Host is up, received user-set (0.094s latency).
Scanned at 2026-12-31 17:21:37 GMT for 127s
Not shown: 65531 filtered tcp ports (no-response)
PORT     STATE SERVICE       REASON
135/tcp  open  msrpc         syn-ack
139/tcp  open  netbios-ssn   syn-ack
445/tcp  open  microsoft-ds  syn-ack
3389/tcp open  ms-wbt-server syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 128.08 seconds
```

## Nmap
```python

```

# Host file setup

```python
❯❯❯ sudo /home/kali/.local/bin/nxc smb 10.0.26.97 --generate-hosts-file /etc/hosts
[sudo] password for kali: 
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [*] Windows 11 / Server 2025 Build 26100 x64 (name:EC2AMAZ-KQH42LS) (domain:EC2AMAZ-KQH42LS) (signing:False) (SMBv1:False)
```

There is no SMB signing here

# SMB (445)

N