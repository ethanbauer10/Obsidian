# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=2000 -sT -Pn 10.129.2.111 -vv

Nmap scan report for 10.129.2.111
Host is up, received user-set (0.012s latency).
Scanned at 2026-12-14 16:50:47 GMT for 65s
Not shown: 65533 filtered tcp ports (no-response)
PORT     STATE SERVICE       REASON
443/tcp  open  https         syn-ack
3389/tcp open  ms-wbt-server syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 66.21 seconds
```

## Nmap
```python
❯❯❯ nmap -p 443,3389 -A --min-rate=2000 -sT -Pn 10.129.2.111
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-14 16:52 +0000
Nmap scan report for 10.129.2.111
Host is up (0.012s latency).

PORT     STATE SERVICE       VERSION
443/tcp  open  ssl/https?
| tls-alpn: 
|   h2
|_  http/1.1
| ssl-cert: Subject: commonName=DarkTrust
| Subject Alternative Name: DNS:DarkTrust
| Not valid before: 2026-12-10T05:40:49
|_Not valid after:  2126-12-10T05:50:44
|_ssl-date: TLS randomness does not represent time
3389/tcp open  ms-wbt-server Microsoft Terminal Services
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=DarkTrust
| Not valid before: 2026-12-08T15:20:03
|_Not valid after:  2027-06-09T15:20:03
| rdp-ntlm-info: 
|   Target_Name: DARKTRUST
|   NetBIOS_Domain_Name: DARKTRUST
|   NetBIOS_Computer_Name: DARKTRUST
|   DNS_Domain_Name: DarkTrust
|   DNS_Computer_Name: DarkTrust
|   Product_Version: 10.0.26100
|_  System_Time: 2026-12-14T16:53:13+00:00
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running (JUST GUESSING): Microsoft Windows 2022|11|2012|2016 (88%)
OS CPE: cpe:/o:microsoft:windows_server_2022 cpe:/o:microsoft:windows_11 cpe:/o:microsoft:windows_server_2012:r2 cpe:/o:microsoft:windows_server_2016
Aggressive OS guesses: Microsoft Windows Server 2022 (88%), Microsoft Windows 11 24H2 (85%), Microsoft Windows Server 2012 R2 (85%), Microsoft Windows Server 2016 (85%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

# HTTPS (443)

![](Pasted%20image%2020261214165558.png)

![](Pasted%20image%2020261214165617.png)

The landing page reveals some potential users

# NemesIIS (CVE-2026-142748)

https://www.slcyber.io/research/nemesiis-writeup

https://github.com/l3tchupkt/NemesIIS-CVE-2026-142748


