---
event: TryHackMe Advent of Cyber 2026
day: 2
room: Password Security
category: Security Awareness
status: solved
points: 56
date: 2026-12-03
tags:
  - ctf/thm-aoc
  - passwords
  - authentication
  - mfa
---

# Day 2 · Password Security

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 2 · Security Awareness · 56 pts
> Learn why weak passwords fail, what makes one strong, and how password managers and MFA stop real attacks.
> Room: [Day 2](https://tryhackme.com/aocday2) · Static site only, no AttackBox or VM needed.

> [!quote] Scenario
> The alerts keep coming after Day 1: **unauthorized access confirmed on SleighTrack**, the gift-tracking system. Someone logged into several elf accounts and changed shipment routes for three regions. Every compromised account had a terrible password:
>
> | Elf | Password | Problem |
> |---|---|---|
> | Frosty | `snowflake123` | Word + number |
> | Jingle | `santa` | Single dictionary word |
> | Tinsel | `wareville1` | Place name + number |
>
> McSkidy contained it. Before the team writes a password policy, you need to know exactly why these fail.

---

## 1 · What makes a password weak

Humans like shortcuts, so we create patterns. Those patterns are what attackers guess.

![Most common password errors](images/d02-weak-password-errors.png)

| Mistake | Example | Why it fails |
|---|---|---|
| Keyboard walk pattern | `qwerty`, `123456` | First thing in every wordlist |
| Personal data | `sarah1990` | Name + birth year, found on social media |
| Dictionary word | `password` | On every attacker's list |
| Common phrase | `iloveyou` | Top 20 leaked passwords every year |
| Pet name + number | `Fluffy99` | Personal info + short |
| Password reuse | Same password everywhere | 1 leak = everything lost |
| Poor storage | Notes app, `.txt` files | Steal the file, get everything |

`123456` is the #1 most common password in the world.

### Three attacks

| Attack | How it works | What it exploits |
|---|---|---|
| Brute force | Tries every character combination | Short passwords, few character types |
| Dictionary | Pre-built list of words, phrases, leaked passwords | Dictionary words, common swaps, patterns |
| Credential stuffing | Reuses stolen username/password pairs on other services | Password reuse |

`123456` falls to brute force in under a second. `password` is one of the first dictionary entries. If Frosty used `snowflake123` on SleighTrack **and** his personal email, one breach opens both.

> [!example] Real case (from UnixGuy's walkthrough video)
> An employee at a telco signed up to a cinema site with their **work email and work password**. The cinema got breached, and the attacker used that pair to get into the company.

---

## 2 · Building a strong password

![Strong password: length, complexity, uniqueness](images/d02-strong-password.png)

| Rule | Detail | Defends against |
|---|---|---|
| **Length** (most important) | **Min. 16 characters**. 8 is the old standard | Brute force |
| **Complexity** | Upper, lower, numbers, special | Dictionary |
| **Uniqueness** | 1 account = 1 password | Credential stuffing |

Step by step:

| Step | Password | Problem left |
|---|---|---|
| Start | `dragon` | One short dictionary word |
| 1. Make it longer | `dragoncastlefirekingdom` | Words are related (a theme) |
| 2. Make it unpredictable | `marbletrumpetcactusrailway` | Still plain words |
| 3. Sprinkle in complexity | `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!` | ✅ |

> [!tip] Pick words with a tool or dice
> Words you pick yourself "feel" random but usually aren't. Your brain goes for related ideas.

> [!warning]
> Complexity is the finishing touch. `password` → `P@ssw0rd!` doesn't fool cracking tools. **Length and randomness do the heavy lifting.**

---

## 3 · Password managers and MFA

### Password manager

The real danger in Wareville: elves reused the same weak password on SleighTrack and their personal accounts.

![Password manager benefits](images/d02-password-manager.png)

A vault that generates a unique random password for every account, autofills logins, and warns you when one leaks. You remember one thing: the **master password**.

| Type | Example | Stores passwords in |
|---|---|---|
| Online | 1Password | Cloud |
| Offline | KeePass | Local file on your machine |

### MFA

Even a perfect 30-character passphrase is **something you know**, and anything you know can be stolen, e.g. typed into a fake SleighTrack login page (phishing).

![Password + verification = access](images/d02-mfa.png)

| Factor | Example |
|---|---|
| Something you know | Password, PIN |
| Something you have | Phone, authenticator app, hardware key |
| Something you are | Fingerprint, face |

Steal one factor and you're still locked out.

---

## 4 · PassSec game

Elf Robin built **PassSec**: three mini-games, one flag each. Open it with **View Site**.

![PassSec menu](images/d02-passsec-menu.png)

### 4.1 The Break-In

Attackers don't start with brute force. They run a checklist from top to bottom, fastest first:

![Attacker's checklist](images/d02-checklist.png)

1. **Famous-passwords list**: `123456`, `password`, `qwerty`
2. **Every word in the dictionary**, plus names, teams, pets
3. **Word + number or year**: `sunset` → `Sunset2019`. The #1 human habit
4. **Letter-for-symbol swaps**: `a→@`, `o→0`, `s→$`, `i→1`
5. **Try every combination**: last resort, only works if the password is short

| Password | Caught at |
|---|---|
| `Sunset2019` (Elf Tom) | Word + year |
| `P@ssw0rd!` (Elf Dana) | Symbol swaps. Barely tougher than `Password` |
| `river otter maple cloud` | Nothing. Only brute force is left, and length makes that take forever |

![P@ssw0rd! question](images/d02-symbol-swap.png)

**20-password quiz: 20/20**

![Quiz part 1](images/d02-quiz-1.png)
![Quiz part 2](images/d02-quiz-2.png)

| Cracked | Survives |
|---|---|
| `P@ssword`, `qwerty123`, `123456`, `dolphin`, `Tiger2024`, `Adm1n2020`, `kX9!q`, `elephant`, `Soccer2019`, `iloveyou` | `zprmvqxutbnhskcw`, `acorn feather quartz willow`, `7yQ$mK2pLxRt9nZ`, `velvet cactus harbor plum`, `jL8wQznFtkPa3xR`, `xhqzvupmertbn`, `quiet glacier violin nine`, `otter maple river cloud`, `b3Kx9mQwZaFtrQp`, `gecko harbor lantern comet` |

> [!warning] Two traps
> - `kX9!q`: no pattern and has a symbol, but it's **short**, so brute force gets it fast.
> - `zprmvqxutbnhskcw`: lowercase only, no symbols, but **long and random**, so it survives. Length alone can be enough.

Flag: `THM{Ch3ckl1st_B34ts_H4ck3rs}`

### 4.2 The Stalker's Notebook

A targeted attacker doesn't use a generic list. They read your public posts and build a **custom wordlist from your life**.

**Elf Maya**

| Post | Clue |
|---|---|
| "Coco being adorable again" | Dog: Coco |
| "Turning 32 next week!" | Born 1994 |
| "Tigers game tonight!" | Team: Tigers |
| "Sunsets in Bristol never get old" | City: Bristol |

Guess list: `Coco`, `Coco1`, `Coco!`, `C0co1994`, `1994`, `Maya1994`, `Coco1994`, `Tigers`, `Tigers94`, `GoTigers`, `Bristol`, `Bristol30`, `Bristol!`

![Maya match](images/d02-maya-match.png)

Match: **`C0co1994`**. Maya thought the zero was clever, but the notebook adds the obvious swaps automatically, the same way real attacker tools do. Two public posts were enough.

Safe option out of three: `kettle-harbor-violet-spoon`. Nothing from her life in it.

**My turn: 3 profiles, 5 guesses each. Score 2/3**

| Elf | Key clues | My guesses | Password |
|---|---|---|---|
| Jake | "Meet **Bessie**, my new (used) Mustang!", Class of **2015**, Denver, pizza, Nickels | `elif` ❌ `pizza2015` ❌ `class2015` ❌ `nickels2015` ❌ `bessie2015` ✅ | `bessie2015` (car nickname + grad year) |
| Priya | "**Milo** is judging me again 🐱", "7 years married today! **2019**", Bali, bike, wine | `bali2019` ❌ `milo2019` ✅ | `milo2019` (cat + anniversary) |
| Tom | Name **Tom**, "State champs in **2011**", new job, coffee, gaming, movies | `coffee2019` ❌ `gaming2019` ❌ `champs2019` ❌ `movie2019` ❌ `tom2019` ❌ | `Tom2011` (own name + champs year) |

![Jake](images/d02-jake.png)
![Priya](images/d02-priya.png)
![Tom](images/d02-tom.png)

> [!failure] Where I went wrong on Tom
> I stuck to **2019** for every guess, even after seeing "State champs in **2011**". `tom2019` had the right word and the wrong year. Lesson: pull the year from the post, don't carry it over from the last profile.

> [!tip] Recon note (from the video)
> Graduation year on LinkedIn → rough birth year. Pentesters use this.

Flag: `THM{Y0ur_P0st5_4r3_Clu35}`

### 4.3 The Spare Key

Elf Sam uses one password everywhere. PizzaGo gets breached and leaks:

```
sam.rivera@example.com / Sunshine2015
```

![Credential stuffing start](images/d02-stuffing-start.png)

**Credential stuffing:** try the stolen pair on every site.

| Service | Result |
|---|---|
| MailBox | ✅ In |
| NorthBank | ❌ Different password |
| Snapgram | ✅ In |
| ShopMart | ❌ Different password |
| CloudDrive | Password correct, then **blocked by a 6-digit SMS code** sent to Sam's phone (ending ••92) |

![CloudDrive MFA](images/d02-clouddrive-mfa.png)

> [!danger] Why the mailbox matters most
> With the inbox, the attacker can hit "forgot password" on the bank and get the reset link sent there.

**The fix:** create a master password, then **Generate** new passwords for the reused accounts.

![Elf Sam's vault](images/d02-vault.png)

| Account | Before | After |
|---|---|---|
| MailBox | `Sunshine2015` | Generated, unique |
| NorthBank | Already unique | Same |
| Snapgram | `Sunshine2015` | Generated, unique |
| ShopMart | Already unique | Same |
| PizzaGo | `Sunshine2015` | Generated, unique |

Re-run the attack with the old leak: **broken into 0, tried 4/4.**

![Re-run attack](images/d02-rerun-attack.png)

Takeaway from the game: reuse turns one small breach into a full account takeover. A password manager makes unique-everywhere easy, and 2-step verification protects the important accounts even when a password leaks.

Flag: `THM{MFA_St0ps_Br34ch3s}`

![All clear](images/d02-all-clear.png)

---

## ✅ Answers

| Question | Answer |
|---|---|
| Ready to start securing passwords! | No answer needed |
| Which attacker technique reuses the same leaked password across multiple services? | Credential Stuffing |
| What is the name of the error users make with passwords like `qwerty` or `1234`? | keyboard walk pattern |
| What is the most important best practice you should use in a password? | length |
| What is the name of the password you can't forget when using a password manager? | master password |
| Flag: The Break-In | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| Flag: The Stalker's Notebook | `THM{Y0ur_P0st5_4r3_Clu35}` |
| Flag: The Spare Key | `THM{MFA_St0ps_Br34ch3s}` |

![Flags accepted](images/d02-flags.png)

![Room complete](images/d02-room-complete.png)

---

## 📚 Next rooms suggested by TryHackMe

- Red team: **Enumeration & Brute Force**
- Blue team: **Phishing Analysis Fundamentals**

---

## 💡 Lessons

> [!tip]- Click to expand
> - Attackers try the cheap guesses first. Brute force is the last step, so a strong password must dodge every list above it and also be long enough that brute force takes forever.
> - Length > symbols. `kX9!q` gets cracked, `zprmvqxutbnhskcw` survives. Aim for 16+ characters.
> - `@` for `a` and `0` for `o` fool nobody. Swaps are built into cracking tools.
> - Public posts = custom wordlist. Pet/car/own name + a meaningful year is the classic. Take the year from the clue.
> - Reuse turns one breach into many. The inbox is the master key because of password resets.
> - MFA stopped the attack even with the correct password. It also covers what a strong password can't: phishing.
> - Link to Day 1: the intruder got in through a default admin password. Day 2 covers the whole class of problem.
>
> **SOC angle**
> - Brute force in logs: many `4625` against one account from one source in a short time.
> - Password spraying: one or two `4625` per account across many accounts.
> - Credential stuffing: `4625` spread across many usernames, often from many IPs, then a `4624` when a reused password works.
> - A `4624` right after a known breach, or from a new location, is worth checking for password reuse.
