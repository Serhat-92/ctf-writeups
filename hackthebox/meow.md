# Meow

## Room info
Platform: Hack The Box, Starting Point.
Tier: 0.
Difficulty: Very Easy.
OS: Linux.

## Summary
This box has an open Telnet port with no authentication required. I logged in directly as root.

## Reconnaissance
I ran a full port scan with nmap. The scan found one open port: 23/tcp (Telnet).

## Enumeration
I checked the Telnet service. It allowed unauthenticated access, so no credentials were needed to connect.

## Exploitation
I connected to the target using telnet. I logged in with the username "root" and a blank password. This gave me a root shell right away.

## Privilege Escalation
Not needed. The Telnet login already gave me root access.

## What I Learned
Misconfigured authentication is one of the most common and critical vulnerabilities. It is always worth trying blank or default credentials first, especially on old or legacy services like Telnet.

## Flag
Found and submitted on HTB platform.
