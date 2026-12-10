# Objective
A small Software Development company has hired you to test their web and cloud security posture, you must obtain initial foothold and escalate your privileges within the EC2 instance running the application.

They have planted flags within the EC2 instance. Retrieve both flags to demonstrate impact.

This lab provides me with a public IP address and no access keys and secret keys

# Enumeration
## Open ports
```python
❯❯❯ nmap -p- --min-rate=1000 -sT -Pn 3.239.35.252 -vv

Nmap scan report for ec2-3-239-35-252.compute-1.amazonaws.com (3.239.35.252)
Host is up, received user-set (0.099s latency).
Scanned at 2026-12-10 16:52:32 GMT for 132s
Not shown: 65533 filtered tcp ports (no-response)
PORT     STATE SERVICE    REASON
22/tcp   open  ssh        syn-ack
8080/tcp open  http-proxy syn-ack

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 131.46 seconds
```

# SSH (22)
## Auth method
```python
❯❯❯ ssh root@3.239.35.252                 
The authenticity of host '3.239.35.252 (3.239.35.252)' can't be established.
ED25519 key fingerprint is: SHA256:bjqUVSdElI+wmxlFY1TN5KWb3DTy21BWNkl+syCt1n8
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '3.239.35.252' (ED25519) to the list of known hosts.
root@3.239.35.252: Permission denied (publickey).
```

Key based auth

# HTTP (8080)

![](Pasted%20image%2020261210165601.png)

![](Pasted%20image%2020261210165710.png)

I can use wappalyzer to fingerprint the site

The only real functionality is `/editor`

![](Pasted%20image%2020261210165823.png)

It looks to be pulling from a file and displaying the output on the screen!

# LFI (local file inclusion)

![](Pasted%20image%2020261210170030.png)

I have confirmed LFI

This shows the user `gregor`

![](Pasted%20image%2020261210170337.png)

I look at `/proc/self/environ` and i find a secret key and access key

# Initial access on the cloud environment

![](Pasted%20image%2020261210170911.png)

Ill configure a new profile in AWS

And now i can check these creds are valid

```python
❯❯❯ aws sts get-caller-identity --profile queued
{
    "UserId": "AIDA52VUEI3YAJKLZ3Y36",
    "Account": "950639281904",
    "Arn": "arn:aws:iam::950639281904:user/web"
}
```

Now i can run this command which essentially tells me who i am in the cloud environment, similar to `whoami` in linux and windows

Now ill use a tool called pacu which is a tool for AWS exploitation

https://github.com/rhinosecuritylabs/pacu

```python
❯❯❯ pacu 

Pacu (queued:No Keys Set) > import_keys queued
  Imported keys as "imported-queued"
Pacu (queued:imported-queued) > 
```

Ill start pacu then use it to import the aws profile i made

```python
Pacu (queued:imported-queued) > run iam__enum_permissions
  Running module iam__enum_permissions...
[iam__enum_permissions] Confirming permissions for users:
[iam__enum_permissions]   web...
[iam__enum_permissions]     List groups for user failed
[iam__enum_permissions]       FAILURE: MISSING REQUIRED AWS PERMISSIONS
[iam__enum_permissions]     List user policies failed
[iam__enum_permissions]       FAILURE: MISSING REQUIRED AWS PERMISSIONS
[iam__enum_permissions]     List attached user policies failed
[iam__enum_permissions]       FAILURE: MISSING REQUIRED AWS PERMISSIONS
[iam__enum_permissions]     Confirmed Permissions for web
[iam__enum_permissions] iam__enum_permissions completed.

[iam__enum_permissions] MODULE SUMMARY:

  0 Confirmed permissions for 0 user(s).
  0 Confirmed permissions for 0 role(s).
  0 Unconfirmed permissions for user: web.
  0 Unconfirmed permissions for 0 role(s).
Type 'whoami' to see detailed list of permissions.

Pacu (queued:imported-queued) >
```

I dont have the permission to enumerate the permissions in IAM

![](Pasted%20image%2020261210181305.png)

![](Pasted%20image%2020261210182249.png)

But i can brute force the perms i have, it looks like it uncovers some more credentials for another user

But after hearing on the discord, this is an unintended path

But what is also interesting is there is a queue URL

However i cant really do anything with this yet

# CronTab discovery

![941](Pasted%20image%2020261210191841.png)

After hitting a dead end i return to LFI and find a crontab running which is interesting since its called `report.sh` and the Queue URL is called `/reports`

![875](Pasted%20image%2020261210192000.png)

So interestingly this file is a bash script that gives me crucual info

From this i now have the format of the message to send to the queue URL

This means i can pass anything into the filename and content parameters in the message

As seen from the script it saves it in `gregors` home dir but i can make the file save somewhere else

# Access as `gregor`

So the plan is to write a new SSH public key to `gregors` home dir using path traversal

Ill first use ssh-keygen to generate new keys in the current dir

![](Pasted%20image%2020261210193422.png)

Ill then send my public key in the `content=` and save it to `.ssh/authorized_keys`, i did this with path traversal, `../` essentially moves back a dir and then goes into `.ssh` then `authorized_keys`

And since this is a cronjob ill just wait for it to run

```python
❯❯❯ ssh gregor@3.239.35.252 -i id_rsa      
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 7.0.0-1021-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Thu Dec 10 19:36:32 UTC 2026

  System load:  0.0                Temperature:           -273.1 C
  Usage of /:   21.7% of 10.58GB   Processes:             116
  Memory usage: 30%                Users logged in:       0
  Swap usage:   0%                 IPv4 address for ens5: 10.20.1.34

 * Ubuntu Pro delivers the most comprehensive open source security and
   compliance features.

   https://ubuntu.com/aws/pro

Expanded Security Maintenance for Applications is not enabled.

22 updates can be applied immediately.
22 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

gregor@ip-10-20-1-34:~$ 
```

I now have access over SSH as `gregor`

# AWS Credentials found in `gregor` home directory

![](Pasted%20image%2020261210193904.png)

I can now use this and configure a new profile for this new user and then check perms in pacu

![](Pasted%20image%2020261210194004.png)

Ill use both of these to make a new user profile

# Enumeration of new user

![](Pasted%20image%2020261210194331.png)

First off ill make the new profile

```python
❯❯❯ aws sts get-caller-identity --profile gregor-creds
{
    "UserId": "AIDA52VUEI3YMUZTLOV5I",
    "Account": "950639281904",
    "Arn": "arn:aws:iam::950639281904:user/gregor"
}
```

As seen here i am now a different user

```python
Pacu (queued:imported-queued) > import_keys gregor-creds
  Imported keys as "imported-gregor-creds"
Pacu (queued:imported-gregor-creds) > 
```

Then ill set these new keys in pacu

I now have this profile setup and imports into pacu

![](Pasted%20image%2020261210195251.png)

Using the access i have over SSH ill check for s3 buckets, i find a backups bucket

![](Pasted%20image%2020261210195453.png)

And now i can use the profile to get the contents

It contains a file called `access.enc`

![](Pasted%20image%2020261210195633.png)

Ill download the file

![](Pasted%20image%2020261210195826.png)

> An admin on the platform made it clear to make sure any secret is redacted, since i dont yet know what this encrypted blob is it will be redacted

![](Pasted%20image%2020261210200132.png)

Now using this profile in pacu i can this users permissions

With these permissions i can dump the key use to encrypt this blob

To make this simpler i can do this using the AWS CLI

# Decrypting encrypted blob

![](Pasted%20image%2020261210200915.png)

Ill first decode it from base64 and place it in a file

![](Pasted%20image%2020261210201236.png)

Ill use the aws cli and the profile with the kms permisssions and the file

Now ill take the plaintext and decode that again from base64

![](Pasted%20image%2020261210201421.png)

And i now have an SSH private key

# Access as root

So this private key can only be for the root user at this point

![](Pasted%20image%2020261210201525.png)

Ill put it into a file and change the permissions

```python
❯❯❯ ssh root@3.239.35.252 -i root_key 
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 7.0.0-1021-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Thu Dec 10 20:15:47 UTC 2026

  System load:  0.0                Temperature:           -273.1 C
  Usage of /:   21.7% of 10.58GB   Processes:             122
  Memory usage: 31%                Users logged in:       0
  Swap usage:   0%                 IPv4 address for ens5: 10.20.1.34

 * Ubuntu Pro delivers the most comprehensive open source security and
   compliance features.

   https://ubuntu.com/aws/pro

Expanded Security Maintenance for Applications is not enabled.

22 updates can be applied immediately.
22 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

New release '26.04.1 LTS' available.
Run 'do-release-upgrade' to upgrade to it.



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

root@ip-10-20-1-34:~# 
```

And now i can log in as root!

![](Pasted%20image%2020261210201700.png)

Lab complete!



















