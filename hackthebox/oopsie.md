# Oopsie

## Room info
Platform: Hack The Box, Starting Point.
Tier: 2.
Category: Web + Linux Privilege Escalation.
Difficulty: Very Easy.

## Summary
This box has a web application with a hidden admin login that can be reached by editing a cookie value. The admin panel has a file upload feature that can be tricked into accepting a PHP web shell. From there I found reused database credentials and escalated to root through a SUID binary with an insecure PATH.

## Reconnaissance
An nmap scan showed two open ports:
- 22/tcp, SSH
- 80/tcp, Apache

## Enumeration
Browsing the site showed a simple "under construction" page. Looking at the page source revealed a hidden path leading to a login area. Logging in as a guest set a cookie named `role` with the value `guest`. I edited this cookie in the browser developer tools and changed it to `admin`, which gave me access to the admin panel.

The admin panel included a picture upload feature. Testing it showed that it checked the `Content-Type` header of the upload but not the actual file content.

## Exploitation
I intercepted the upload request and changed the file to a small PHP web shell while keeping the `Content-Type` header set to an image type:
```php
<?php system($_GET['cmd']); ?>
```
The upload was accepted, and I could run commands through the uploaded file:
```
curl "http://<TARGET_IP>/uploads/shell.php?cmd=id"
```
I used this to get a reverse shell as `www-data`.

While exploring the web root, I found a configuration file with database credentials. I checked the system users and found that one account reused the same password, so I switched to that user and read the user flag.

## Privilege Escalation
I looked for SUID binaries:
```
find / -perm -4000 -type f 2>/dev/null
```
This showed a custom SUID binary that called another program by name, without a full path, inside its own logic. Because the binary was SUID and trusted the current `PATH`, I created a fake version of that program in a writable directory, added it to the front of `PATH`, and ran the SUID binary again:
```
export PATH=/tmp:$PATH
```
The SUID binary executed my fake program as root, which gave me a root shell and the root flag.

## What I Learned
Client-side cookies should never be trusted to control access to an admin panel, since they can be edited freely in the browser. Upload filters that only check the `Content-Type` header can be bypassed easily. A SUID binary that calls another program without an absolute path is vulnerable to PATH hijacking.

## Flag
Found and submitted on HTB platform.
