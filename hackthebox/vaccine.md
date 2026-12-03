# Vaccine

## Room info
Platform: Hack The Box, Starting Point.
Tier: 2.
Category: Web (SQL Injection) + File Upload.
Difficulty: Very Easy.

## Summary
This box allowed anonymous FTP login to download a password-protected backup archive. Cracking the archive gave me a password that was reused for SSH. The web login page was also vulnerable to SQL injection. After logging in, a sudo misconfiguration let me get a root shell.

## Reconnaissance
An nmap scan showed three open ports:
- 21/tcp, FTP (vsftpd)
- 22/tcp, SSH
- 80/tcp, Apache

## Enumeration
FTP allowed anonymous login:
```
ftp <TARGET_IP>
```
I downloaded a file called `backup.zip`. It was protected with a password, so I converted it to a crackable hash format and ran john against it:
```
zip2john backup.zip > backup.hash
john --wordlist=rockyou.txt backup.hash
```
This recovered the archive password. Inside the archive were `index.php` and `style.css`, the source code of the website's login page. Reading `index.php` showed that the login query built a SQL statement directly from the username field, which looked vulnerable to SQL injection.

## Exploitation
I opened the login page in the browser and submitted a classic SQL injection payload in the username field to bypass the password check:
```
' OR 1=1 -- -
```
This logged me in without a valid password and confirmed the SQL injection.

The password recovered from the zip archive turned out to be reused for SSH, so I logged in directly:
```
ssh sysadmin@<TARGET_IP>
```
This gave me a shell as `sysadmin` and access to the user flag.

## Privilege Escalation
I checked my sudo rights:
```
sudo -l
```
This showed that `sysadmin` could run a text editor as root without a password. I used it to spawn a root shell, following the GTFOBins technique for that editor:
```
sudo vi -c ':!/bin/sh'
```
This gave me a root shell and access to the root flag.

## What I Learned
A password-protected archive found over anonymous FTP is worth cracking, since the recovered password is often reused elsewhere, such as for SSH. Reading leaked PHP source code can reveal SQL injection in the login logic. A sudo rule that allows running an editor as root can usually be abused with GTFOBins to escape to a full shell.

## Flag
Found and submitted on HTB platform.
