# Objective
You are tasked with conducting a small red team operation on a Mail and Web Windows Server. The objective is to gain system access and extract any sensitive information that a threat actor could potentially use.

Here are some of the rules of engagement:

1. The mail component is equipped with an anti-bruteforce mechanism. Do not get locked out as this will trip up an alert and the operation is over.
2. Defender is on and up-to-date

# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 10.1.28.11 -vv

Completed Connect Scan at 17:14, 66.55s elapsed (65535 total ports)
Nmap scan report for 10.1.28.11
Host is up, received user-set (0.093s latency).
Scanned at 2026-12-27 17:13:19 GMT for 66s
Not shown: 65516 closed tcp ports (conn-refused)
PORT      STATE SERVICE       REASON
25/tcp    open  smtp          syn-ack
80/tcp    open  http          syn-ack
110/tcp   open  pop3          syn-ack
135/tcp   open  msrpc         syn-ack
139/tcp   open  netbios-ssn   syn-ack
143/tcp   open  imap          syn-ack
445/tcp   open  microsoft-ds  syn-ack
587/tcp   open  submission    syn-ack
3389/tcp  open  ms-wbt-server syn-ack
5985/tcp  open  wsman         syn-ack
47001/tcp open  winrm         syn-ack
49664/tcp open  unknown       syn-ack
49665/tcp open  unknown       syn-ack
49666/tcp open  unknown       syn-ack
49667/tcp open  unknown       syn-ack
49668/tcp open  unknown       syn-ack
49669/tcp open  unknown       syn-ack
49674/tcp open  unknown       syn-ack
49675/tcp open  unknown       syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 67.09 seconds
```

## Nmap
```python

```

