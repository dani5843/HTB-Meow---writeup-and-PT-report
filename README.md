# HTB-Meow---writeup-and-PT-report

# HTB — Meow

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![OS](https://img.shields.io/badge/OS-Linux-blue)
![Status](https://img.shields.io/badge/Status-Pwned-red)

## Machine Info

| Field      | Details              |
|------------|----------------------|
| IP         | 10.129.18.12         |
| OS         | Linux (Ubuntu 20.04) |
| Difficulty | Very Easy            |
| Date       | 2026-03-28           |

## Summary

Telnet service exposed on port 23/TCP with no root password.
Instant unauthenticated remote access as root.

## Steps

1. Nmap scan → port 23/tcp open (Telnet)
2. Connect: `telnet 10.129.18.12`
3. Login as `root` with no password
4. `cat flag.txt` → flag

## Flag

`*******************`

## Files

- `PT_Report_Meow.docx` — Full penetration test report
- `screenshots/` — Evidence screenshots
- `notes/` — Notes from the assessment
