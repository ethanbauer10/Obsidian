![](Pasted%20image%2020261203172148.png)

# Objective
You have been hired to conduct a penetration test against GearVault - a small outdoor and camping retailer that runs its business almost entirely through a single online shop. GearVault operates on a tight budget with a lean, part-time IT function and no dedicated security staff.

Your team learned through social engineering that admins log directly into the Domain Controller and keep their tools and maintenance scripts on it (C:\IT), and run scheduled jobs (such as nightly directory backups) from the same machine.

Your task is to start from the web shop and assess whether an attacker can gain a foothold... move laterally through the network... and eventually escalate privileges to Domain Admin.

The client has provided you with VPN access to their network, but no credentials.

# Enumeration

The lab page gives me the open ports for both hosts

## Web server
```python
PORT     STATE SERVICE
80/tcp   open  http
3389/tcp open  ssl/ms-wbt-server
```

## DC
```python
PORT      STATE SERVICE
53/tcp    open  domain
88/tcp    open  kerberos-sec
135/tcp   open  msrpc
139/tcp   open  netbios-ssn 
389/tcp   open  ldap
445/tcp   open  microsoft-ds
464/tcp   open  kpasswd5?
593/tcp   open  ncacn_http
636/tcp   open  tcpwrapped
3268/tcp  open  ldap
3269/tcp  open  tcpwrapped
3389/tcp  open  ssl/ms-wbt-server
5985/tcp  open  http
9389/tcp  open  mc-nmf
49664/tcp open  msrpc
49666/tcp open  msrpc
49671/tcp open  msrpc
49674/tcp open  msrpc
49675/tcp open  msrpc
49676/tcp open  ncacn_http
49699/tcp open  msrpc
49711/tcp open  msrpc
49714/tcp open  msrpc
```

From the lab description it tells me to start from the webserver and then move laterally to the DC

# HTTP (80) (Web)

![](Pasted%20image%2020261203172720.png)

Navigating to the IP shows me the domain name

![](Pasted%20image%2020261203173104.png)

There is a few different html pages here, also another subdomain `shop.gearvault.local`

Also going to `http://gearvault.local` redirects to `www`

![](Pasted%20image%2020261203173539.png)

The team page could hold some potential users

```python
markus brandt
lena brandt
sofia keller
daniel fischer
```

I have run these names through username anarchy to generate some potential users, after attempting to validate them with kerbrute none of them are valid on the domain

![](Pasted%20image%2020261203174638.png)

Looking at the contact page i find an interesting bit of info `b.brown` is a web admin!

```python
❯❯❯ nxc smb dc01.gearvault.local -u b.brown -p '' -k
SMB         dc01.gearvault.local 445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         dc01.gearvault.local 445    DC01             [-] gearvault.local\b.brown: KDC_ERR_PREAUTH_FAILED
```

This is a valid domain user, i can tell from the kerberos error

This also gives me a username format

```python
❯❯❯ nxc smb dc01.gearvault.local -u a.carter -p '' -k
SMB         dc01.gearvault.local 445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         dc01.gearvault.local 445    DC01             [-] gearvault.local\a.carter: KDC_ERR_PREAUTH_FAILED
```

The other name mentioned is also a valid user!

However there isnt actually contact functionality on this page

At this point ill move into testing `shop` subdomain

![](Pasted%20image%2020261203175055.png)

This page has much more functionality

![](Pasted%20image%2020261203175329.png)

![](Pasted%20image%2020261203175337.png)

The categories are being passed into a URL parameter

![](Pasted%20image%2020261203175822.png)

It may be vulnerable to SQLi

Ill grab the request from my proxy and place it in a file

# SQL injection

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch


```

