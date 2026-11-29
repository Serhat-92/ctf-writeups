# Redeemer

## Room info
Platform: Hack The Box, Starting Point.
Tier: 0.
Category: Database (Redis).
Difficulty: Very Easy.

## Summary
This box runs a Redis database with no authentication. I connected with the Redis client and read the flag directly from the keys stored in the database.

## Reconnaissance
I ran a full port scan with nmap:
```
sudo nmap -p- --min-rate=5000 <TARGET_IP>
```
This found one open port: 6379/tcp. A follow-up version scan confirmed the service:
```
nmap -sV -p6379 <TARGET_IP>
```
It reported Redis version 5.0.7.

## Enumeration
I connected to the Redis server with the Redis CLI:
```
redis-cli -h <TARGET_IP>
```
No password was requested. I checked the keyspace info and selected the default database:
```
INFO keyspace
SELECT 0
DBSIZE
```
Database 0 had 4 keys. I listed them all:
```
KEYS *
```
I first tried `GET` on a key name I guessed, which failed. I had to use the exact key names returned by `KEYS *` instead.

## Exploitation
Redis had no `requirepass` set, so any client could read and write data without authentication. I retrieved the flag directly:
```
GET flag
```
This returned the flag value.

## Privilege Escalation
Not needed. The flag was readable directly from the database.

## What I Learned
Redis without a password is open to anyone who can reach the port, so `requirepass` should always be enabled and port 6379 should never be exposed publicly. The `KEYS *` command is useful for listing all available keys, since guessing key names does not work reliably.

## Flag
Found and submitted on HTB platform.
