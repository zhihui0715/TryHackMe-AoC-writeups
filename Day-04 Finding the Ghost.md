---
event: TryHackMe Advent of Cyber 2026
day: 4
room: Finding the Ghost
category: Linux Basics
status: in-progress
points:
date: 2026-12-05
tags:
  - ctf/thm-aoc
  - linux
  - linux-cli
  - system-enumeration
  - hardcoded-secrets
---

# Day 4 · Finding the Ghost

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 4 · Linux Basics
> McSkidy finds a forgotten test machine during her SOC inventory. Theme: **the Linux command line**. Move around the file system, read files, check system info and look at a running service.
> Target machine: `ECTO1-WEB` (split-screen VM, auto-login as `mcskidy`). No AttackBox needed.

![Room](images/d04-room.png)

> [!quote] Scenario
> Wareville is deserted, so McSkidy spends the day on an inventory of the Wareville Data Centre: what is plugged in, what is running, what could be weaponised. In the back corner she finds a dusty old test machine. She still has the login, from a time she can't quite remember.

### Learning objectives

- Move around a Linux file system
- Read the contents of a file from the terminal
- Check basic system information
- Investigate a running service

---

## 1 · Where am I? (`pwd`, `ls`)

The login banner prints `ECTO1` in ASCII art with a little ghost under it.

![pwd](images/d04-pwd.png)

```bash
mcskidy@ECTO1-WEB:~$ pwd
/home/mcskidy
mcskidy@ECTO1-WEB:~$ ls
notes.txt
```

| Command | What it does |
|---|---|
| `pwd` | Print working directory: where you are right now |
| `ls` | List the folder's contents |
| `ls -l` | Long view: permissions, owner, size, last modified |
| `ls -a` | Also show hidden files (names starting with `.`) |

`~` in the prompt is shorthand for your home folder, here `/home/mcskidy`.

---

## 2 · Who and what is this? (`whoami`, `hostname`, `uptime`)

![whoami and hostname](images/d04-whoami.png)

```bash
mcskidy@ECTO1-WEB:~$ whoami
mcskidy
mcskidy@ECTO1-WEB:~$ hostname
ECTO1-WEB
mcskidy@ECTO1-WEB:~$ uptime -p
up 397 days, 8 hours, 37 minutes
```

![uptime](images/d04-uptime.png)

The default Linux prompt already shows both: `username@hostname:directory$`. `whoami` and `hostname` matter more on a box where the prompt has been customised.

**397 days of uptime** = no reboot for over a year. On Linux that usually means no kernel patches either. In an inventory this machine goes straight onto the "forgotten and unpatched" list.

---

## 3 · Reading the dev notes (`cat`)

![notes.txt](images/d04-notes.png)

```text
2025-11-02 23:07  starting development / TODO: think of a name
2025-11-09 21:47  branching is horrible, might need regex
                  thought of calling it ELIZA but could be misleading
                  TECHNO does not sound right either
2025-11-15 01:17  it does something, not sure what, answers are all over the place
                  named it ECTO1 in the end
2025-11-16 16:40  milk, potatoes, eggs, candy  (grocery list in a dev log)
2025-11-30 11:56  leaving everything running before the holidays, hope nothing breaks
                  TODO: add guardrails
```

What the notes tell an investigator:

- It is a **chatbot** built on keyword matching ("might need regex"). ELIZA is the famous 1960s pattern-matching chatbot, hence the name idea.
- It was left **running on purpose** before the holidays.
- **"TODO: add guardrails"** never got done. That's the hint for what comes next.

`cat` prints a whole file at once. Fine for short files; for long ones use `less`.

---

## 4 · System health check (`lsb_release`, `free`, `df`)

![lsb_release](images/d04-lsb-release.png)

```bash
mcskidy@ECTO1-WEB:~$ lsb_release -a
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
```

![free and df](images/d04-free-df.png)

```bash
mcskidy@ECTO1-WEB:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           435Mi       301Mi        10Mi       1.2Mi       159Mi       134Mi
Swap:             0B          0B          0B
mcskidy@ECTO1-WEB:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   17G  2.4G  88% /
```

| Check | Result | Note |
|---|---|---|
| OS | Ubuntu 24.04.4 LTS (noble) | Supported LTS release, but 397 days unpatched |
| RAM | 435 MiB total, 134 MiB available, no swap | Tiny box |
| Disk | 20G root, **88% used**, 2.4G left | McSkidy: "I must have forgotten to automate log rotation" |

Without `-h`, `free` and `df` print raw numbers (`446112`, `20252352` 1K-blocks). `-h` = human-readable MB/GB. I typed `dh -h` by mistake first: `Command 'dh' not found`.

A disk filling with logs is a real ops and security problem: once `/` hits 100%, services crash and **new logs stop being written**, which blinds the SOC.

---

## 5 · What is running? (`systemctl status`)

![systemctl status](images/d04-systemctl.png)

`systemctl status` with no service name shows the whole system: state, failed units, and a tree of every running service and its processes. Press `q` to leave the scroll view.

| Service | Why it matters here |
|---|---|
| `apache2.service` | A web server is running, so something on this box faces the network |
| `ssh.service` | Remote login is open |
| `cron.service` | Scheduled jobs: a common place for persistence |
| `snap.amazon-ssm-agent` | Cloud management agent (it's an AWS instance) |

`systemctl status apache2` zooms in on one service: whether it's active, since when, its main PID and memory use. The room's example shows Apache running since `2025-11-02`, the same day as the first dev note.

Apache serves files from `/var/www/` by default, so that's the next place to look.

---

## 6 · Finding the ghost (`cd`, `less`)

```bash
mcskidy@ECTO1-WEB:~$ cd /var/www/
mcskidy@ECTO1-WEB:/var/www$ ls
ecto1  html
mcskidy@ECTO1-WEB:/var/www$ cd ecto1
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls
call-ecto1.sh  index.html  quotes.txt
```

![cd typo](images/d04-cd-typo.png)

My first try was `cd ectol` (letter **l**) and failed with `No such file or directory`. The folder is `ecto1` (digit **1**). In many terminal fonts they look almost the same. **Tab completion** avoids this: type `cd ec` and press Tab.

`call-ecto1.sh` is a **bash script** (`.sh`), sitting in a web folder. Read it with a pipe:

```bash
cat call-ecto1.sh | less
```

`|` sends the output of `cat` into `less`, so you can scroll with the arrow keys. `q` quits. (`less call-ecto1.sh` does the same in one command.)

![Script in less](images/d04-script.png)

What the script does:

- Header says **"dual CLI/CGI script"**: it runs from the terminal *and* from the web server.
- `urldecode()` turns web-encoded input back into text.
- `random_quote()` picks a random line from `quotes.txt`.
- `reply()` lowercases your input and checks keywords in priority order:

| Priority | Keywords (regex)                                                                                         | Reply                                                               |
| :------: | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
|    1     | <code>secret&#124;code&#124;password&#124;christmas&#124;xmas&#124;santa&#124;holiday&#124;winter</code> | "Glad you asked, I have something for you: **the flag**"            |
|    2     | <code>general&#124;kenobi&#124;star wars</code>                                                          | A random Star Wars quote                                            |
|    3     | <code>eliza&#124;techno</code>                                                                           | "That name sounds familiar."                                        |
|    4     | `mcskidy`                                                                                                | "Glad you're back, McSkidy. We haven't spoken in such a long time." |

So ECTO1 is a tiny ELIZA-style bot, and the "secret" is hardcoded in plain text in its source:

```bash
echo "Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}"
```

McSkidy: *"No real AI in here, just pattern-matching on keywords. Classic past-me, even putting secrets in scripts."*

---

## ✅ Answers

| Task | Question | Answer |
|:-:|---|---|
| 2 | What is the secret revealed in the script file? | `THM{m3rry_chr1stm4s_mcsk1dy}` |
| 3 | Epilogue | _not done yet_ |



---

## 🐧 Command cheat sheet

| Command | Purpose |
|---|---|
| `pwd` | Where am I |
| `ls` | List files in the current folder |
| `ls -l` | Long view: permissions, owner, size, date |
| `ls -a` | Include hidden files (names starting with `.`) |
| `cd <dir>` | Change directory, e.g. `cd /var/www/` (absolute) or `cd ecto1` (relative) |
| `cat <file>` | Print a whole file |
| <code>cmd1 &#124; cmd2</code> | Pipe: output of `cmd1` becomes input of `cmd2` |
| <code>cat &lt;file&gt; &#124; less</code> | Scroll through long output with arrow keys |
| `q` | Quit `less` or the `systemctl` scroll view |
| `whoami` | Current user |
| `hostname` | Machine name |
| `uptime` / `uptime -p` | Time since last boot (`-p` = plain English) |
| `lsb_release -a` | Linux distribution and version (`-a` = all info) |
| `free` / `free -h` | RAM usage (`-h` = MB/GB instead of raw numbers) |
| `df` / `df -h` | Disk usage (`-h` = human-readable) |
| `systemctl status` | Whole system: state, failed units, every running service |
| `systemctl status apache2` | One service: active or not, since when, PID, memory |

Extras not used in the room: `cd ~` (home), `cd ..` (up one folder), `less <file>` (same as the pipe, one command), Tab to autocomplete names.

---

## 💡 Lessons

> [!tip]- Click to expand
> - Same first checks on every unknown box: `whoami`, `hostname`, `pwd`, `uptime`, `lsb_release -a`, `free -h`, `df -h`, `systemctl status`. Five minutes, and you know what you're dealing with.
> - Long uptime = no reboots = likely no kernel patches.
> - Developer notes and TODOs are evidence. "TODO: add guardrails" pointed straight at the weak spot.
> - **Hardcoded secrets** are a classic finding: anyone who can read the file gets the secret. Secrets belong in a secrets manager or environment variables with tight permissions, never in source.
> - Follow the services: `apache2` running → check `/var/www/` → find what it serves.
> - Read `ls` output carefully and use Tab completion. `l` vs `1` cost me a failed `cd`.
>
> **SOC angle**
> - This is **asset inventory**: you can't defend a machine you don't know exists. Forgotten "test" boxes with old credentials are a common way in.
> - A shell script used as a **CGI** endpoint passes web input into bash. If any input reaches a command unsafely, that becomes command injection. Worth a closer look.
> - Disk at 88% with no log rotation: at 100%, logging stops and you lose visibility. Monitor disk usage on log-heavy hosts.
> - Findings for the ECTO1-WEB report: unpatched for 397 days, internet-facing web service, hardcoded secret in web root, disk near full, owner was on holiday.
