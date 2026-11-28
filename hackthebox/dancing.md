# Dancing

## Room info
Platform: Hack The Box, Starting Point.
Tier: 0.
Difficulty: Very Easy.
OS: Windows.

## Summary
This box exposes an SMB service that allows anonymous access to a share. I used this access to reach a user directory and download the flag.

## Reconnaissance
I ran an nmap scan on the target. The scan found one open port: 445/tcp (SMB).

## Enumeration
I used `smbclient -L -N` to list the available shares without a password. This showed an accessible share that contained two user directories.

## Exploitation
I connected to the share with smbclient. I navigated into one of the user directories and found the flag file there. I downloaded it to my machine.

## Privilege Escalation
Not needed.

## What I Learned
Null session access to SMB shares is a serious misconfiguration. It is always worth trying the `-N` flag (no password) when listing and connecting to SMB shares.

## Flag
Found and submitted on HTB platform.
