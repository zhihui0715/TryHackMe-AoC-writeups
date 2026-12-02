# TryHackMe Advent of Cyber 2026 Writeups

My writeups for [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), a free 24-day beginner cyber security event. A new room unlocks every day at 4 PM GMT (12 AM MYT).

I am working toward a SOC analyst role, so each writeup focuses on the investigation steps and what they mean for blue team work, not only the answers.

> Spoiler warning: writeups include flags. Try the rooms yourself first.

**TryHackMe:** [zhihuihong0715](https://tryhackme.com/p/zhihuihong0715)

## Progress

| Day | Room | Topic | Writeup |
|:-:|---|---|---|
| 1 | Who's Home? | User accounts, Windows Event Logs | [Day 01](Day-01%20Who's%20Home.md) |
| 2 | Password Security | Weak passwords, password attacks, password managers, MFA | [Day 02](Day-02%20Password%20Security.md) |

## Windows Event ID cheat sheet

| Event ID | Meaning | Learned |
|:-:|---|:-:|
| 4720 | A user account was created | Day 1 |
| 4624 | An account logged on successfully | Day 1 |
| 4625 | An account failed to log on | Day 1 (extra) |
| 4726 | A user account was deleted | Day 1 (extra) |

## Logon types (Event 4624 / 4625)

| Type | Meaning |
|:-:|---|
| 2 | Interactive (at the keyboard) |
| 3 | Network (e.g. shared folder) |
| 5 | Service |
| 7 | Unlock |
| 10 | Remote (RDP) |
| 11 | Cached credentials |

## Password attacks

| Attack | How | Defence | Learned |
|---|---|---|:-:|
| Brute force | Every character combination | Length | Day 2 |
| Dictionary | Wordlists + rules (word+year, symbol swaps) | Random words, complexity | Day 2 |
| Targeted wordlist | Guesses built from the victim's social media | Nothing personal in passwords | Day 2 |
| Credential stuffing | Leaked email + password tried on other sites | Unique passwords (password manager), MFA | Day 2 |
