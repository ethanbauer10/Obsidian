# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=2000 -sT -Pn 10.129.6.67 -vv   

❯❯❯ nmap -p- --min-rate=2000 -sT -Pn 10.129.6.67 -vv                                    
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-29 16:59 +0000
Initiating Parallel DNS resolution of 1 host. at 16:59
Completed Parallel DNS resolution of 1 host. at 16:59, 0.50s elapsed
Initiating Connect Scan at 16:59
Scanning 10.129.6.67 [65535 ports]
Discovered open port 80/tcp on 10.129.6.67
Connect Scan Timing: About 48.62% done; ETC: 17:00 (0:00:32 remaining)
Discovered open port 5985/tcp on 10.129.6.67
Completed Connect Scan at 17:00, 65.67s elapsed (65535 total ports)
Nmap scan report for 10.129.6.67
Host is up, received user-set (0.014s latency).
Scanned at 2026-12-29 16:59:51 GMT for 66s
Not shown: 65533 filtered tcp ports (no-response)
PORT     STATE SERVICE REASON
80/tcp   open  http    syn-ack
5985/tcp open  wsman   syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 66.20 seconds
```

## Nmap
```python

```

# HTTP (80)

![](Pasted%20image%2020261229170326.png)

Going to the IP in the browser shows a redirect to this domain

