---
event: TryHackMe Advent of Cyber 2026
day: 16
room: Breaking Into the Forgotten Server
category: Blue Team
status: done
points:
date: 2026-12-17
tags:
  - ctf/thm-aoc
  - blue-team
  - ssh
  - brute-force
  - hydra
  - auth-log
  - linux
---

# Day 16 · Breaking Into the Forgotten Server

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 16
> The GET Bandits found a forgotten server on Wareville's network and hammered its SSH login. McSkidy's SOC saw hundreds of failed logins from one machine, but the server was compromised before anyone could block it. The job: SSH into the server as an analyst, read `/var/log/auth.log.1`, and work out where the attack came from, which accounts it hit, and when it got in.
> VM: target server `cort-srv` (`10.48.181.51`) + AttackBox (`10.48.162.177`). No split screen, so everything runs from the AttackBox terminal.

![Room](images/d16-room.png)

### Learning objectives

- Understand what SSH is and how remote authentication works
- Learn how attackers brute-force SSH passwords
- Recognise brute-force activity in authentication logs
- Know how to defend SSH servers against password attacks

---

## 1 · SSH and how it checks who you are

SSH gives you a remote shell on another machine. Admins use it every day to manage servers. Attackers want it for the same reason: one good login = a real account with a command line.

| Step | What happens |
|---|---|
| 1. Connection | Client connects to the SSH service (port 22) |
| 2. Username | Client says which account it wants |
| 3. Password | Client proves it owns the account |
| 4. Verification | Server checks the credentials |
| 5. Access | Success = remote shell session |

```bash
ssh username@server_ip            # password login
ssh -i id_rsa.pem username@server_ip   # key login
```

| Method | Strength | Weakness |
|---|---|---|
| Password | Simple to set up | Can be guessed by brute force |
| SSH key | Private key can't realistically be guessed | Keys have to be managed and protected |

### Connecting to the compromised host

From the AttackBox:

```bash
ssh analyst@10.48.181.51
# password: Analyst123!
```

I mistyped the password twice first (`Permission denied, please try again.`). Those two failures end up in the server's log too, which comes back later.

![SSH login](images/d16-ssh-login.png)

```text
analyst@cort-srv:~$ id
uid=1002(analyst) gid=1002(analyst) groups=1002(analyst),4(adm),27(sudo)
```

![id output](images/d16-id.png)

UID is **1002**. Being in `adm` is what lets the analyst read files in `/var/log`.

---

## 2 · The attacker's side: brute force with Hydra

No exploit needed. The Bandits just kept guessing passwords until one worked. An attacker needs three things: a target server, a username, and a list of passwords.

Typing passwords into `ssh` by hand is far too slow, so they use **Hydra**:

```bash
hydra -l it-backup -P wordlist.txt ssh://10.81.116.39
```

| Option | Meaning |
|---|---|
| `-l` | One username to try (`-L` = a file of usernames) |
| `-P` | File of passwords to try |
| `ssh://` | Service to attack |
| server IP | Target |

```text
[DATA] max 16 tasks per 1 server, overall 16 tasks, 99 login tries
[22][ssh] host: 10.81.116.39   login: it-backup   password: Password321!
```

![Hydra](images/d16-hydra.png)

Note **16 tasks**: Hydra runs 16 login attempts in parallel by default. That detail shows up in the logs below.

Brute force works because of weak passwords, reused passwords from old leaks, known usernames, and automation that can try thousands of guesses a minute. The SSH service itself was never broken.

---

## 3 · Reading the logs

On Ubuntu, SSH logins are written to `/var/log/auth.log`. When the log gets rotated, the older entries move to `/var/log/auth.log.1`.

| Log text | Meaning |
|---|---|
| `Failed password` | Attempt made, password wrong |
| `invalid user` | Username doesn't exist on this system |
| `Accepted password` | Successful password login |

![Log table](images/d16-log-table.png)

Brute-force patterns to look for: one IP with many attempts, many attempts on one username, attempts on many usernames, and a success after a run of failures.

### Two mistakes worth recording

**Mistake 1: reading logs on the wrong machine.** I first ran `cat /var/log/auth.log.1` in a terminal with the prompt `root@ip-10-48-162-177`. That's the AttackBox, not the target. It only showed the AttackBox's own boot and cron entries.

![Wrong box](images/d16-wrong-box.png)

Always check the prompt. The evidence is on `analyst@cort-srv`.

**Mistake 2: reading the current log instead of the rotated one.** On `cort-srv`, `grep "Failed password" /var/log/auth.log` only returned my own two typos from `10.48.162.177` today. The attack happened back in July, so it's in `auth.log.1`.

![Current log](images/d16-current-log.png)

### The real evidence

```bash
grep "Failed password" /var/log/auth.log.1
```

![Failed logins](images/d16-failed.png)

```text
2026-07-28T10:27:12.252834+00:00 cort-srv sshd[2016]: Failed password for it-support from 192.168.130.54 port 50241 ssh2
2026-07-28T10:27:12.273011+00:00 cort-srv sshd[2018]: Failed password for it-support from 192.168.130.54 port 50242 ssh2
2026-07-28T10:27:12.333603+00:00 cort-srv sshd[2004]: Failed password for it-support from 192.168.130.54 port 50231 ssh2
...
```

What the log shows:

- **Same source every time:** `192.168.130.54`
- **Several attempts per second**, far faster than a person can type
- **Many `sshd` PIDs and source ports running side by side** (2000 to 2026, ports 50227 to 50250). That's parallel connections, exactly what Hydra's 16 tasks look like in a log
- Usernames tried: `it-admin`, `it-backup`, `it-support`

Which of those accounts are real? `id` answers it:

```text
analyst@cort-srv:~$ id it-support
uid=1001(it-support) gid=1001(it-support) groups=1001(it-support)
```

Only **`it-support`** exists. Attempts on the other two were wasted guesses.

### Did they get in?

```bash
grep "Accepted password" /var/log/auth.log.1
```

```text
2026-07-28T10:27:29.630578+00:00 cort-srv sshd[2036]: Accepted password for it-support from 192.168.130.54 port 50260 ssh2
2026-07-28T10:34:00.742491+00:00 cort-srv sshd[2355]: Accepted password for it-support from 192.168.130.54 port 50600 ssh2
```

![Accepted logins](images/d16-accepted.png)

Yes. The first success is at **10:27:29**, seconds after the flood of failures, from the same IP. That's the moment the password was cracked. The second login at **10:34:00** is the attacker coming back about 6.5 minutes later with the working password, this time on purpose, likely to do the actual work on the box.

---

## ✅ Answers

| Question | Answer |
|---|---|
| What UID number do you see after running the `id` command on the compromised host? | `1002` |
| Was the server actually under a brute-force attack? | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted by the brute-force attack? (alphabetical) | `it-admin, it-backup, it-support` |
| Which of the user accounts actually exists on the system? | `it-support` |
| When was the active user's password first cracked during the brute-force attack? | `2026-07-28 10:27:29` |

![Answers](images/d16-answers.png)

---

## 💡 Lessons

> [!tip]- Click to expand
> - Check the prompt before you trust the output. Same command, wrong machine, useless result.
> - Logs rotate. If `auth.log` is empty for the date you need, check `auth.log.1`, then `auth.log.2.gz` (`zgrep` reads the compressed ones).
> - Many PIDs and source ports from one IP in the same second = an automated tool running in parallel, not a user typing.
> - The first `Accepted password` after a burst of failures, from the same IP, is the moment of compromise. A later login from that IP is the attacker using the stolen password.
> - Brute force never "broke" SSH. A weak password on a forgotten account did the damage.
>
> **SOC angle**
> - Quick counts on a box: `grep "Failed password" /var/log/auth.log.1 | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr` gives attempts per source IP. Swap the field to count per username.
> - Detection rule idea: more than ~10 `Failed password` from one IP within a minute, then any `Accepted password` from that IP = high-severity alert.
> - On Windows the same story is Event ID 4625 (failed) followed by 4624 (success), from Day 1.
> - Containment here: block `192.168.130.54`, lock or reset `it-support`, kill its active sessions, then review what it did after 10:27:29 (`last it-support`, its `~/.bash_history`, new files, cron jobs, added SSH keys in `~/.ssh/authorized_keys`).
> - Hardening: SSH keys only (`PasswordAuthentication no`), no root login (`PermitRootLogin no`), `fail2ban` or rate limits on port 22, MFA, and disable accounts nobody uses. A "forgotten server" is a forgotten patch list too.
> - Hand-off (Day 13 style): asset `cort-srv`, observed SSH brute force from `192.168.130.54` against 3 usernames, `it-support` login succeeded 2026-07-28 10:27:29 UTC and again at 10:34:00, next action contain the host and reset the account.
