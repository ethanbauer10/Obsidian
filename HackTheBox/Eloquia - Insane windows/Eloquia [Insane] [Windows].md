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
❯❯❯ nmap -p 80,5985 -A --min-rate=2000 -Pn -sT 10.129.6.67                               
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-29 17:01 +0000
Nmap scan report for 10.129.6.67
Host is up (0.014s latency).

PORT     STATE SERVICE VERSION
80/tcp   open  http    Microsoft IIS httpd 10.0
|_http-title: Did not follow redirect to http://eloquia.htb/
|_http-server-header: Microsoft-IIS/10.0
5985/tcp open  http    Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running (JUST GUESSING): Microsoft Windows 2019|10 (97%)
OS CPE: cpe:/o:microsoft:windows_server_2019 cpe:/o:microsoft:windows_10
Aggressive OS guesses: Microsoft Windows Server 2019 (97%), Microsoft Windows 10 1903 - 22H2 (91%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

Its running IIS 10.0 which is vulnerable to NemesIIS, but this is unintended as this exploit was discovered after the machines release
# HTTP (80)

![](Pasted%20image%2020261229170326.png)

Going to the IP in the browser shows a redirect to this domain

![1059](Pasted%20image%2020261229170553.png)

There is a few bits of functionality here:
- Register / login
- Article create (Need an account to do this)
- Contact
- Article search / Article visit (Uses URL parameter)

Ill register an account on the platform and login

![](Pasted%20image%2020261229172826.png)

There is quite a lot running on this site

![660](Pasted%20image%2020261229174544.png)

Once logged in i can see there is a Oauth2 provider called `qooqle.htb`, once adding this to `/etc/hosts` i can set it up and get this screen

![755](Pasted%20image%2020261229174740.png)

I can now create an account here, since my other logon will not work, then im shown this 

Now the account is reigstered ill go back connect my accounts

![1120](Pasted%20image%2020261229174944.png)

![](Pasted%20image%2020261229174952.png)

Ill authorize this

# XSS in CKEditor 5 version 41.0.0

> CKEditor 5 is a JavaScript rich-text editor. Starting in version 40.0.0 and prior to version 43.1.1, a Cross-Site Scripting (XSS) vulnerability is present in the CKEditor 5 clipboard package. This vulnerability could be triggered by a specific user action, leading to unauthorized JavaScript code execution, if the attacker managed to insert a malicious content into the editor, which might happen with a very specific editor configuration. This vulnerability only affects installations where the Block Toolbar plugin is enabled and either the General HTML Support (with a configuration that permits unsafe markup) or the HTML Embed plugin is also enabled. A fix for the problem is available in version 43.1.1. As a workaround, one may disable the block toolbar plugin.



