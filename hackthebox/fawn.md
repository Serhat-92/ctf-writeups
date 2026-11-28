# Fawn

## Room info
Platform: Hack The Box, Starting Point.
Tier: 0.
Difficulty: Very Easy.
OS: Linux.

## Summary
This box has an FTP server that allows anonymous login. I used this access to find and download the flag.

## Reconnaissance
I ran an nmap scan on the target. The scan found one open port: 21/tcp (FTP).

## Enumeration
I checked the FTP service for anonymous login. The server accepted a login with the username "anonymous" and no password.

## Exploitation
I connected to the FTP server. Since Arch Linux removed the classic ftp package from its official repositories, I used lftp instead. I logged in as "anonymous" with a blank password. Inside the server, I found a flag file and downloaded it.

## Privilege Escalation
Not needed.

## What I Learned
Anonymous FTP access is a common misconfiguration. It is always worth testing anonymous login on FTP services. On Arch Linux, lftp is a good alternative to the ftp client, since the ftp package is no longer in the official repositories.

## Flag
Found and submitted on HTB platform.
