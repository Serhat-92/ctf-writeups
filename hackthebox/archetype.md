# Archetype

## Room info
Platform: Hack The Box, Starting Point.
Tier: 2.
Category: Windows (MSSQL).
Difficulty: Very Easy.

## Summary
This box has an anonymous SMB share with a configuration file that leaked MSSQL credentials. I used those credentials to enable command execution on the database and get a shell. A PowerShell history file left on disk contained the Administrator password in plain text.

## Reconnaissance
An nmap scan showed several open ports, including:
- 135/tcp, 139/tcp, 445/tcp, SMB
- 1433/tcp, MSSQL

## Enumeration
I listed the available SMB shares:
```
smbclient -L \\<TARGET_IP> -N
```
A share called `backups` allowed anonymous access. Inside it was a file named `prod.dtsConfig`, an XML configuration file. Reading it showed a connection string with a username and a plain text password for the MSSQL service account.

## Exploitation
I connected to the database using the leaked credentials with impacket's MSSQL client:
```
mssqlclient.py sql_svc@<TARGET_IP> -windows-auth
```
The `xp_cmdshell` stored procedure was disabled by default, so I enabled it and used it to run commands:
```sql
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1;
RECONFIGURE;
EXEC xp_cmdshell 'whoami';
```
I used `xp_cmdshell` to run a reverse shell payload and caught it on a listener, giving me a shell as `sql_svc`. I read the user flag from this account's desktop.

## Privilege Escalation
While looking through the user's files, I found a PowerShell history file:
```
type C:\Users\sql_svc\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```
It contained an old command that included the Administrator password in plain text. I used these credentials to connect as Administrator:
```
evil-winrm -i <TARGET_IP> -u Administrator -p <password>
```
This gave me an Administrator shell and access to the root flag.

## What I Learned
Configuration files on shared folders can leak service account credentials, especially deployment or backup configs. `xp_cmdshell` on MSSQL is disabled by default but can be re-enabled by any account with the right privileges, turning database access into full command execution. PowerShell command history files are worth checking, since old commands sometimes contain credentials typed directly on the command line.

## Flag
Found and submitted on HTB platform.
