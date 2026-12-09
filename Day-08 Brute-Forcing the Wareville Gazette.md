---
event: TryHackMe Advent of Cyber 2026
day: 8
room: Brute-Forcing the Wareville Gazette
category: Web
status: done
points:
date: 2026-12-09
tags:
  - ctf/thm-aoc
  - web
  - directory-brute-forcing
  - gobuster
  - enumeration
  - exposed-config
---

# Day 8 · Brute-Forcing the Wareville Gazette

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 8 · Web
> Every GET Bandits target so far has been a website. Echo and Techno don't break in, they click around until they find a door nobody locked. Their next target looks like **The Wareville Gazette**, the town's newspaper site. McSkidy wants to find the Gazette's hidden pages before the bandits do.
> AttackBox + target VM (`10.49.167.141`).

![Room](images/d08-room.png)

### Learning objectives

- Explain what a "hidden" web page or folder really is
- Understand directory brute-forcing
- Use Gobuster to find hidden pages on a website
- Find an exposed configuration file and use it to log in to an admin panel

---

## 1 · What a hidden folder really is

A website is a set of folders and files on a web server. Clicking "About" just opens another path on the same server.

Some paths are never linked from the homepage: an admin login, a backup folder, a settings file a developer forgot to delete. They are not protected. They are only unlisted. Type the address directly and the server still answers.

![Hallway of doors](images/d08-hallway.png)

Guessing `/admin`, `/staff`, `/backup` by hand works, but it is slow. **Directory brute-forcing** automates it: a tool tries thousands of common names in seconds and reports which ones exist.

### Dictionary attack vs pure brute-force

| Method | How it guesses | Speed | When to use |
|---|---|---|---|
| **Dictionary attack** | Runs through a wordlist of realistic names (`admin`, `login`, `backup`, `config`) | Seconds | First choice. Gobuster does this |
| **Pure brute-force** | Every combination in order (`0000` → `9999`) | Hours or days | Only when the wordlist comes up empty. Guaranteed to work eventually |

![Dictionary vs brute-force](images/d08-dictionary-vs-bruteforce.png)

A **wordlist** is a text file with one name per line. Security folks share huge ready-made ones, so nobody writes their own from scratch. On the AttackBox they live in `/usr/share/wordlists`.

![Task 2 answer](images/d08-task2-answer.png)

---

## 2 · Scan 1: find the hidden folder

The Gazette homepage has articles and a search bar. No login link anywhere.

```bash
gobuster dir -u http://10.49.167.141 -w /usr/share/wordlists/dirb/common.txt
```

| Part | Meaning |
|---|---|
| `gobuster dir` | Directory/file enumeration mode |
| `-u http://10.49.167.141` | Target website |
| `-w .../dirb/common.txt` | Wordlist to try (4,614 names) |

![Gobuster dir scan](images/d08-gobuster-dir.png)

```text
/.htaccess      (Status: 403) [Size: 278]
/.htpasswd      (Status: 403) [Size: 278]
/.hta           (Status: 403) [Size: 278]
/admin          (Status: 301) [Size: 314] [--> http://10.49.167.141/admin/]
/index.html     (Status: 200) [Size: 5548]
/server-status  (Status: 403) [Size: 278]
```

### Reading the status codes

| Code | Meaning | Here |
|:-:|---|---|
| 200 | Found and open | `/index.html`, the homepage |
| 301 | Found, redirects somewhere else. Worth a look | `/admin` → `/admin/` |
| 403 | Found but forbidden | Apache's own files (`.htaccess`, `.htpasswd`, `server-status`) |

`/admin` is the odd one out. Opening `http://10.49.167.141/admin/` lands on the **Staff Login** page of the Gazette's CMS.

![Admin login page](images/d08-admin-login.png)

Found the door. Still need the key.

---

## 3 · Scan 2: hunt for exposed files

Developers sometimes leave configuration files in the public web folder. Same tool, one extra flag:

```bash
gobuster dir -u http://10.49.167.141 -w /usr/share/wordlists/dirb/common.txt -x env
```

`-x env` makes Gobuster try every word twice: as-is and with `.env` on the end (`config.env`, `backup.env`). The wordlist goes from 4,614 to 9,228 requests.

![Gobuster with -x env](images/d08-gobuster-env.png)

One new line:

```text
/config.env     (Status: 200) [Size: 76]
```

The first scan could never find it. It's a file, not a folder, and `config` alone doesn't exist on the server.

`.env` files hold settings an application reads at startup: database logins, API keys, admin passwords. They are meant for the server's code, never for a visitor's browser. Sitting in a public folder, nothing stops anyone from opening one.

---

## 4 · Read the leak

Visit `http://10.49.167.141/config.env`. No login needed. Plain text:

```text
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!
```

![config.env contents](images/d08-config-env.png)

---

## 5 · Log in

Back at `/admin/`, username `admin`, password `Gazette2026!`.

![Flag on the staff dashboard](images/d08-flag.png)

The Staff Dashboard shows the flag, 3 drafts, 128 published articles and 1 pending review. The top draft is **"Two Strangers Spotted Casing Downtown Storefronts"**, probably about the GET Bandits.

### The full chain

![Full chase](images/d08-full-chase.png)

| Step | Action | Result |
|:-:|---|---|
| 1 | Gobuster with `common.txt` | `/admin` (301) |
| 2 | Open `/admin/` | Staff login page |
| 3 | Gobuster again with `-x env` | `/config.env` (200) |
| 4 | Open `/config.env` | `CMS_USERNAME` / `CMS_PASSWORD` |
| 5 | Log in as `admin` | Staff Dashboard + flag |

Each step only worked because the one before it did. Break any link and the attack stops.

---

## ✅ Answers

![Task 3 answers](images/d08-answers.png)

| Task | Question | Answer |
|:-:|---|---|
| 2 | What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly? | `directory brute-forcing` |
| 3 | What is the path of the hidden admin panel that Gobuster discovered? | `/admin` |
| 3 | What is the admin password disclosed in the `config.env` file? | `Gazette2026!` |
| 3 | What is the flag value after logging in to the admin panel's dashboard? | `THM{WEBSITE_HACKED001}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - "Hidden" is not "protected". If a page exists on a public server, assume someone will find it.
> - A dictionary attack with a good wordlist beats pure brute-force almost every time. Try the list first.
> - Scan for folders, then scan again for files. `-x` adds extensions (`-x env,bak,txt,php`) and finds things a folder-only scan misses.
> - 301 and 403 are still hits. 404 is the only true "nothing here".
> - Secrets in `.env`, `.bak` or `.git` files inside the web root are one of the most common real-world leaks.
>
> **How real companies stop this**
> - Put real authentication (and MFA) in front of admin panels, or restrict them to the internal network/VPN.
> - Keep `.env` and config files outside the web root, and block dotfiles and `*.env` at the web server.
> - Delete leftover config and backup files before deploying.
> - Rotate any credential that was ever publicly readable. `Gazette2026!` is also a weak, guessable password (name + year + `!`, see Day 2).
>
> **SOC angle**
> - Directory brute-forcing is loud. In web server logs it looks like one IP making thousands of requests in a minute, mostly `404`, with a few `200`/`301`/`403` mixed in.
> - Default User-Agent here was `gobuster/3.6`. Alert on scanner User-Agents (`gobuster`, `dirb`, `ffuf`, `nikto`), but remember they are easy to change. The request rate and the 404 ratio are harder to hide.
> - High-value log events: a `200` on `/config.env` (secret exposed), followed by a `POST` to the admin login from the same IP, then a successful session. That sequence is scan → leak → account takeover.
> - Response: block the source IP, remove the file, reset the admin password, review what the attacker did inside the CMS (draft edits, new users, uploads).
