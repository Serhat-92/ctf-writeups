# Sequel

## Room info
Platform: Hack The Box, Starting Point.
Tier: 1.
Difficulty: Easy.
OS: Linux.

## Summary
This box exposes a MySQL/MariaDB database with unauthenticated root access. I enumerated the database and found a flag in a custom table.

## Reconnaissance
I ran an nmap scan on the target. The scan found one open port: 3306/tcp, identified as MariaDB 10.3.27, a community-developed fork of MySQL.

## Enumeration
I connected using the mysql client with `-u root --skip-ssl`, since the server did not support SSL. I ran `SHOW DATABASES` and found one database beyond the three default ones (information_schema, mysql, performance_schema).

## Exploitation
I used `USE`, `SHOW TABLES`, and `DESCRIBE` to explore the custom database. I found a table with a flag value, then used `SELECT *` to retrieve it.

## Privilege Escalation
Not needed. This was direct root access to the database.

## What I Learned
Databases should never allow unauthenticated root access. It is always worth enumerating non-default databases and tables when given direct DB access. On Arch Linux, the mariadb-clients package provides the mysql command, and `--skip-ssl` may be needed for older servers.

## Flag
Found and submitted on HTB platform.
