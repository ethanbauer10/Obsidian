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

```