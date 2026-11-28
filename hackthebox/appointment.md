# Appointment

## Room info
Platform: Hack The Box, Starting Point.
Tier: 1.
Difficulty: Easy.
OS: Linux/Web.

## Summary
This box runs a web application with a login form vulnerable to SQL injection. I bypassed authentication without knowing the password.

## Reconnaissance
I ran an nmap scan on the target. The scan found one open port: 80/tcp (HTTP), hosting a login page.

## Enumeration
I tested the login form for SQL injection, since the user input was not sanitized.

## Exploitation
I logged in using the username `admin'#` and any password. The `#` character comments out the rest of the SQL query in MySQL/MariaDB, so the password check was skipped entirely.

## Privilege Escalation
Not applicable. This was a web application vulnerability, not a system-level privilege escalation.

## What I Learned
Unsanitized user input in SQL queries allows authentication bypass. This maps to OWASP Top 10 2021 A03:2021-Injection. It is always worth testing special characters like `'`, `"`, `#`, `--` in login forms.

## Flag
Found and submitted on HTB platform.
