# Crocodile

## Room info
Platform: Hack The Box, Starting Point.
Tier: 1.
Category: FTP + Web.
Difficulty: Very Easy.

## Summary
This box allowed anonymous FTP login, which leaked a set of credentials. I used those credentials to log into a hidden web admin panel and read the flag from the dashboard.

## Reconnaissance
An nmap scan showed two open ports:
- 21/tcp, vsftpd 3.0.3
- 80/tcp, Apache

## Enumeration
I tried anonymous FTP login. The classic `ftp` client failed with a 425 error in active mode, so I used `lftp` instead:
```
lftp -u anonymous, <TARGET_IP>
```
This worked and let me browse and download files. I found two files containing usernames and passwords and downloaded them.

I then enumerated the web server for hidden files and directories:
```
gobuster dir -u http://<TARGET_IP> -w /usr/share/dirb/wordlists/common.txt -x php
```
This found `login.php`, `config.php`, and a `dashboard/` directory.

## Exploitation
I used the admin credentials found in the FTP files to log in at `/login.php`. After logging in, the dashboard page displayed the flag.

## Privilege Escalation
Not needed.

## What I Learned
Anonymous FTP access can leak credentials that are reused elsewhere, such as on a web login page. Running gobuster with `-x php` is useful for finding hidden PHP pages like login panels that are not linked from the main site.

## Flag
Found and submitted on HTB platform.
