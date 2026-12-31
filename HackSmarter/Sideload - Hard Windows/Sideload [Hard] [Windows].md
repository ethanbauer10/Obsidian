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
❯❯❯ nmap -p 135,139,445,3389 -A --min-rate=1000 -sT -Pn sideload.hsm 
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-31 17:24 +0000
Nmap scan report for sideload.hsm (10.0.26.97)
Host is up (0.095s latency).
rDNS record for 10.0.26.97: EC2AMAZ-KQH42LS.EC2AMAZ-KQH42LS

PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc?
139/tcp  open  netbios-ssn?
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| ssl-cert: Subject: commonName=EC2AMAZ-KQH42LS
| Not valid before: 2026-12-30T17:19:44
|_Not valid after:  2027-07-01T17:19:44
|_ssl-date: TLS randomness does not represent time
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port139-TCP:V=7.993%I=7%D=12/31%Time=6B368FD0%P=x86_64-pc-linux-gnu%r(G
SF:etRequest,5,"\x83\0\0\x01\x8f");
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
Network Distance: 3 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

# Host file setup

```python
❯❯❯ sudo /home/kali/.local/bin/nxc smb 10.0.26.97 --generate-hosts-file /etc/hosts
[sudo] password for kali: 
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [*] Windows 11 / Server 2025 Build 26100 x64 (name:EC2AMAZ-KQH42LS) (domain:EC2AMAZ-KQH42LS) (signing:False) (SMBv1:False)
```

There is no SMB signing here

# SMB (445)

No null authentication

The guest account is enabled

```python
❯❯❯ nxc smb sideload.hsm -u 'Guest' -p '' 
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [*] Windows 11 / Server 2025 Build 26100 x64 (name:EC2AMAZ-KQH42LS) (domain:EC2AMAZ-KQH42LS) (signing:False) (SMBv1:False)
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [+] EC2AMAZ-KQH42LS\Guest:
```

I can use this to enumerate

## Shares
```python
❯❯❯ nxc smb sideload.hsm -u 'Guest' -p '' --shares
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [*] Windows 11 / Server 2025 Build 26100 x64 (name:EC2AMAZ-KQH42LS) (domain:EC2AMAZ-KQH42LS) (signing:False) (SMBv1:False)
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [+] EC2AMAZ-KQH42LS\Guest: 
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  [*] Enumerated shares
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  Share           Permissions     Type       Remark
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  -----           -----------     ----       ------
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  ADMIN$                          DISKTREE   Remote Admin
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  C$                              DISKTREE   Default share
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  IPC$            READ            IPC        Remote IPC
SMB         10.0.26.97      445    EC2AMAZ-KQH42LS  IT              READ            DISKTREE   
```

Read access on `IT`

## Users
```python
❯❯❯ nxc smb sideload.hsm -u 'Guest' -p '' --rid-brute 20000 | grep SidTypeUser | cut -d '\' -f 2 | cut -d ' ' -f 1 | tee users.txt
Administrator
Guest
DefaultAccount
WDAGUtilityAccount
jade.moreno
lewis.hopkins
```

# `IT` share

```python

```