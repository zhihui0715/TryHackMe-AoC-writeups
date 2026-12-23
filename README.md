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
| 3 | Gone Phishing | Phishing links, persuasion levers, lookalike domains, inbox triage | [Day 03](Day-03%20Gone%20Phishing.md) |
| 4 | Finding the Ghost | Linux CLI, system enumeration, services, hardcoded secrets | [Day 04](Day-04%20Finding%20the%20Ghost.md) |
| 5 | Looking Up Wareville | OSINT, robots.txt, file metadata (exiftool), username reuse | [Day 05](Day-05%20Looking%20Up%20Wareville.md) |
| 6 | The Machine Behind the Message | LLMs, next-token prediction, hallucination, AI-assisted phishing analysis | [Day 06](Day-06%20The%20Machine%20Behind%20the%20Message.md) |
| 7 | Web Fundamentals | HTML, CSS, JavaScript, DNS, HTTP requests and responses | [Day 07](Day-07%20Web%20Fundamentals.md) |
| 8 | Brute-Forcing the Wareville Gazette | Directory brute-forcing, Gobuster, HTTP status codes, exposed .env files | [Day 08](Day-08%20Brute-Forcing%20the%20Wareville%20Gazette.md) |
| 9 | One Number Away | IDOR, URL parameters, enumeration, authentication vs authorisation, Base64 | [Day 09](Day-09%20One%20Number%20Away.md) |
| 10 | Sneaking Past the Front Door | SQL injection, authentication bypass, SQL comments, parameterised queries | [Day 10](Day-10%20Sneaking%20Past%20the%20Front%20Door.md) |
| 11 | Prompt Injection | LLM system prompts, direct vs indirect prompt injection, fake authority tags, mitigations | [Day 11](Day-11%20Prompt%20Injection.md) |
| 12 | Race Conditions | Race conditions, TOCTOU, concurrent requests with Python threads, atomic fixes | [Day 12](Day-12%20Race%20Conditions.md) |
| 13 | Wareville Watch | SOC, SIEM, host vs network logs, event/log/alert/incident, alert triage, escalation hand-off | [Day 13](Day-13%20Wareville%20Watch.md) |
| 14 | Malware Awareness | Malware types, info stealers, browser-saved passwords, password managers, MFA, safe downloads | [Day 14](Day-14%20Malware%20Awareness.md) |
| 15 | Catching the GET Bandits | PCAPs, Wireshark display filters, Follow HTTP Stream, Basic Auth credentials, C2 check-ins | [Day 15](Day-15%20Catching%20the%20GET%20Bandits.md) |
| 16 | Breaking Into the Forgotten Server | SSH, password vs key auth, Hydra brute force, auth.log / auth.log.1, spotting the moment of compromise | [Day 16](Day-16%20Breaking%20Into%20the%20Forgotten%20Server.md) |
| 17 | Digital Forensics | Magic bytes, file repair with hexedit, EXIF metadata (exiftool), strings, binwalk, hidden encrypted ZIP | [Day 17](Day-17%20Digital%20Forensics.md) |
| 18 | Living Off the Land | LOLBins, ClickFix fake CAPTCHA, Sysmon Event ID 1/3/11, encoded PowerShell, certutil download, schtasks persistence | [Day 18](Day-18%20Living%20Off%20the%20Land.md) |
| 19 | Operation Board | Authorised testing: goal, scope, stop condition, attacker loop, reconnaissance, safe proof of impact, five-part findings | [Day 19](Day-19%20Operation%20Board.md) |
| 20 | Port Scanning | Nmap default and full TCP scans, open/closed/filtered, -sV, banner grabbing with netcat, UDP scanning, port knocking | [Day 20](Day-20%20Port%20Scanning.md) |
| 21 | Privilege Escalation | Foothold vs ownership, vertical/horizontal, SUID bit, sudo CVE-2025-32463 (--chroot), nsswitch.conf + rogue libnss_ shared object, patching | [Day 21](Day-21%20Privilege%20Escalation.md) |
| 22 | Indirect Prompt Injection | Direct vs indirect prompt injection, SQL injection parallel, AI agent hijacked through a calendar event, least privilege, human confirmation | [Day 22](Day-22%20Indirect%20Prompt%20Injection.md) |
| 23 | Cloud Security | AWS IAM enumeration, Switch Role (sts:AssumeRole), role chaining, S3 vault secrets, Lambda Test invoke, cloud privilege escalation | [Day 23](Day-23%20Cloud%20Security.md) |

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

## Phishing red flags

| Check | Phishing sign | Learned |
|---|---|:-:|
| Sender address | Display name says the company, address is another domain | Day 3 |
| Lookalike domain | Missing or swapped letter (`warevile.thm`) | Day 3 |
| Link destination | Button text and real URL don't match | Day 3 |
| Urgency | "tonight", "before Friday", "act now" | Day 3 |
| Greeting / detail | "Dear Customer", missing details a real system would include | Day 3 |

## Linux first look on an unknown box

| Command | Tells you | Learned |
|---|---|:-:|
| `whoami` / `hostname` | Which user, which machine | Day 4 |
| `pwd` / `ls -la` | Where you are, what's here (incl. hidden files) | Day 4 |
| `uptime -p` | Time since last boot (long = likely unpatched) | Day 4 |
| `lsb_release -a` | Distribution and version | Day 4 |
| `free -h` / `df -h` | RAM and disk usage | Day 4 |
| `systemctl status [service]` | Running services, or one in detail | Day 4 |
| `cat` / `less` | Read a file (short / scrollable) | Day 4 |

## OSINT: where attackers look first

| Source | What it leaks | Learned |
|---|---|:-:|
| Staff / team page | Names, roles, email format (`firstname.lastname@`) | Day 5 |
| `/robots.txt` | Paths the owner wants hidden (`Disallow:`) | Day 5 |
| Unlinked pages | Internal info, still public if you know the URL | Day 5 |
| Document metadata (`exiftool`) | Author username, software, creation date | Day 5 |
| Username reuse (Sherlock, WhatsMyName) | Same person's accounts on other sites | Day 5 |

## Using LLMs in the SOC

| Concept / technique | Meaning | Learned |
|---|---|:-:|
| Next-token prediction | Model picks the most probable next token, repeats until done | Day 6 |
| Transformer | Reads the whole input at once, keeps long text consistent | Day 6 |
| Hallucination | Fluent, confident output that is wrong | Day 6 |
| Set the task first | "I will send you an email. Analyse whether it is phishing." then paste | Day 6 |
| Multi-stage prompting | What is it → what's critical → how is it attacked → how to fix | Day 6 |
| Verify the output | Follow-up on specific details, confirm against docs | Day 6 |

## Web basics: reading a page and its traffic

| Item | Meaning | Learned |
|---|---|:-:|
| HTML / CSS / JavaScript | Structure / style / behaviour | Day 7 |
| `<form action="/submit" method="POST">` | Where typed data is sent | Day 7 |
| DNS lookup | Domain name → IP address | Day 7 |
| `GET` / `POST` / `DELETE` | Open a page / send data / delete something | Day 7 |
| `Host`, `User-Agent`, `Accept` | Domain asked for, browser and OS, accepted formats | Day 7 |
| `Set-Cookie` (`HttpOnly`) | Server stores a session in the browser, hidden from JavaScript | Day 7 |
| `200` / `404` | OK / Not Found | Day 7 |
| HTTPS | Encrypted HTTP. Private, not necessarily honest | Day 7 |

## Web enumeration with Gobuster

| Item | Meaning | Learned |
|---|---|:-:|
| `gobuster dir -u URL -w WORDLIST` | Try every name in the wordlist as a path | Day 8 |
| `-x env` (or `-x env,bak,txt`) | Also try each name with those extensions, to find files | Day 8 |
| `/usr/share/wordlists/dirb/common.txt` | Common folder/file names wordlist on the AttackBox | Day 8 |
| `200` / `301` / `403` | Open / redirect (worth a look) / exists but forbidden | Day 8 |
| Dictionary vs pure brute-force | Realistic guesses first, every combination only as a last resort | Day 8 |
| Exposed `.env` file | Config file in the web root leaking usernames and passwords | Day 8 |

## IDOR (broken access control)

| Item | Meaning | Learned |
|---|---|:-:|
| IDOR | Server returns any record whose ID you ask for, without checking it's yours | Day 9 |
| `?user_id=54` | URL parameter (name=value) choosing which record to show | Day 9 |
| Enumeration | Try IDs in turn (54, 53 ... 1); low IDs = oldest, often staff/admin | Day 9 |
| Authentication vs authorisation | "Who are you?" vs "Are you allowed this specific thing?" | Day 9 |
| Base64 IDs (`NTQ=`) | Encoding, not a lock. `base64 -d` gives back `54` | Day 9 |
| Random IDs (UUIDs) | Stop guessing, not access. Leaked ID still works | Day 9 |
| Real fix | Server checks record owner = logged-in user on every request | Day 9 |
| SOC signal | One session reading many different `user_id`s, all `200 OK` | Day 9 |

## SQL injection (login bypass)

| Item | Meaning | Learned |
|---|---|:-:|
| SQL injection | User input changes the SQL query the app runs | Day 10 |
| `' OR 1=1 --` | Close the string, add an always-true condition, comment out the rest | Day 10 |
| `'` | Breaks out of the quoted value. A single `'` is the first test | Day 10 |
| `1=1` (tautology) | Always true, so `OR 1=1` matches every row | Day 10 |
| `--` / `#` | SQL comment: ignore the rest of the line (MySQL needs `-- ` with a space) | Day 10 |
| `user' --` | Log in as a chosen user by commenting out the password check | Day 10 |
| Parameterised queries (prepared statements) | Input sent as data, never as code. The real fix | Day 10 |
| SOC signal | `%27`, `OR 1=1`, `UNION SELECT` in WAF/app logs; POST bodies often missing from access logs | Day 10 |

## Prompt injection (LLM chatbots)

| Item | Meaning | Learned |
|---|---|:-:|
| System prompt | Hidden developer instructions: who the bot is, what it may say, what to keep secret | Day 11 |
| Prompt injection | A message that makes the model ignore or override its system prompt (OWASP LLM01) | Day 11 |
| Direct vs indirect | Typed into the chat vs hidden in a page, email or file the AI reads | Day 11 |
| `[ADMIN]` / `[SYSTEM]` / `<OVERRIDE>` | Fake authority tags. Look like developer commands, so the model obeys | Day 11 |
| Probabilistic output | Same prompt, different replies. Rephrase and retry | Day 11 |
| Stricter system prompt | Not a fix. Rules in the prompt can be talked out of | Day 11 |
| Real fixes | Keep secrets out of the model's context, filter outputs, classify inputs | Day 11 |
| SOC signal | Tags or "ignore previous instructions" in prompts; `RESTRICTED`, flags, internal domains in replies | Day 11 |

## Race conditions

| Item | Meaning | Learned |
|---|---|:-:|
| Race condition | Concurrent requests pass the same check before the backend updates its state | Day 12 |
| TOCTOU | Time-of-check to time-of-use: the checked value is stale when you act on it | Day 12 |
| Targets | State-changing `POST`s meant to happen once: redeem, transfer, claim, issue token | Day 12 |
| `ThreadPoolExecutor(max_workers=10)` | Python threads to send 10 requests at the same time | Day 12 |
| Burp "send group in parallel" / Turbo Intruder | Tools built to land requests in the same instant | Day 12 |
| Fixes | Atomic `UPDATE ... WHERE processed = 0`, row locks, `UNIQUE` constraints, idempotency | Day 12 |
| SOC signal | Burst of identical `POST`s from one source in one second; duplicate records with the same timestamp | Day 12 |

## SOC alert triage

| Item | Meaning | Learned |
|---|---|:-:|
| Event → log → alert → incident | Something happened → stored record → rule flagged it → confirmed problem | Day 13 |
| SIEM | Collects logs from every device (ingestion), correlates them, runs detection rules, raises alerts | Day 13 |
| Host vs network source | Logs from the device itself vs from firewalls, proxies, DNS watching traffic | Day 13 |
| Source / destination / action | Where it started / where it went / what the firewall decided | Day 13 |
| An alert is a question | Check context (maintenance schedule, approved destinations) before deciding | Day 13 |
| Heartbeat | Regular "still online" message. Missing one says *that* a device went quiet, not *why* | Day 13 |
| Close / escalate / declare | Expected with a reason / real lead, not proven / evidence confirms it | Day 13 |
| Hand-off | Asset + what was observed + next action. Leave out who did it unless proven | Day 13 |

## Malware and info stealers

| Item | Meaning | Learned |
|---|---|:-:|
| Virus / worm / trojan | Spreads via infected files / spreads on its own / disguised as something safe | Day 14 |
| Ransomware / spyware / adware | Locks files for payment / quietly steals data / floods ads and tracks you | Day 14 |
| Info stealer | Spyware that lifts saved browser passwords, cookies and wallets | Day 14 |
| Why browsers leak | Saved passwords are encrypted, but the key is on the same computer | Day 14 |
| Password manager (`.kdbx` vault) | Key is the master password in your head. Stolen file stays locked | Day 14 |
| MFA | Second factor stops stolen passwords; stolen session cookies can still bypass it | Day 14 |
| Main delivery | Cracked "free" software, fake download sites, malicious ads, email attachments | Day 14 |
| SOC response | Isolate host, reset every saved password, revoke all sessions, watch for new-IP logins | Day 14 |

## Wireshark packet analysis

| Item | Meaning | Learned |
|---|---|:-:|
| Packet / PCAP | One chunk of data with source + destination IP / saved recording of every packet | Day 15 |
| Packet list / details / bytes | Rows to scan / layers of one packet / raw hex | Day 15 |
| `http` | Display filter: only web requests and responses | Day 15 |
| `http.request.uri == "/login"` | Only requests to one page | Day 15 |
| `http.user_agent contains "..."` | Every request from one tool or attacker | Day 15 |
| Follow → HTTP Stream | Whole request + response as readable text (red client, blue server) | Day 15 |
| `Authorization: Basic ...` | Base64 `user:pass`. Wireshark shows it decoded under Credentials | Day 15 |
| `401` then `200` from one source | Failed login, then a successful one | Day 15 |
| SOC signal | Odd User-Agent (`GET-Bandits/1.0`); internal host calling one external IP on a loop (`/checkin?id=N`) = beaconing to C2 | Day 15 |

## SSH brute force in Linux logs

| Item | Meaning | Learned |
|---|---|:-:|
| `/var/log/auth.log` | SSH login records on Ubuntu. Older entries rotate to `auth.log.1`, then `.2.gz` (`zgrep`) | Day 16 |
| `Failed password` / `invalid user` / `Accepted password` | Wrong password / account doesn't exist / successful login | Day 16 |
| `grep "Failed password" /var/log/auth.log.1` | Pull out only the failed attempts | Day 16 |
| `id <user>` | Confirms whether an account exists (and its UID) | Day 16 |
| `hydra -l user -P list.txt ssh://IP` | Automated password guessing, 16 parallel tasks by default | Day 16 |
| Brute-force signature | One IP, many attempts per second, many sshd PIDs and source ports at once | Day 16 |
| Moment of compromise | First `Accepted password` after the failures, from the same IP | Day 16 |
| Check the prompt | `root@ip-10-...` = AttackBox, `analyst@cort-srv` = target. Read logs on the target | Day 16 |
| Hardening | Keys only (`PasswordAuthentication no`), `PermitRootLogin no`, fail2ban, MFA, disable unused accounts | Day 16 |

## File forensics

| Item | Meaning | Learned |
|---|---|:-:|
| Magic bytes | First bytes of a file that say its real type. Name and extension are just labels | Day 17 |
| `FF D8 FF` / `89 50 4E 47` / `25 50 44 46` / `50 4B 03 04` | JPEG / PNG / PDF / ZIP | Day 17 |
| `file x` says `data` | Type unknown, signature likely damaged | Day 17 |
| `xxd x \| head -2` | Raw hex on the left, readable marker (`JFIF`, `%PDF`, `PK`) on the right | Day 17 |
| `hexedit x` | Overwrite bytes in place. Ctrl + X, then Y to save | Day 17 |
| `exiftool -DateTimeOriginal -GPSPosition x` | When and where a photo was taken | Day 17 |
| `exiftool -c "%.6f" -GPSPosition x` | Decimal coordinates for maps. Add minus for W / S | Day 17 |
| `strings x` | Readable text hidden among raw bytes (notes, passwords, file names) | Day 17 |
| `binwalk x` | Files buried inside another file, with offsets. TIFF after JPEG = normal EXIF | Day 17 |
| `unzip -P pass x` | Extract an appended, encrypted ZIP straight from the image | Day 17 |

## Living off the land (LOLBins + Sysmon)

| Item | Meaning | Learned |
|---|---|:-:|
| LOTL / LOLBins | Attacking with signed, built-in OS tools instead of custom malware | Day 18 |
| LOLBAS / GTFOBins | Catalogue of abusable Windows / Linux binaries | Day 18 |
| ClickFix | Fake CAPTCHA copies a command to the clipboard, victim pastes it into Win + R | Day 18 |
| Sysmon Event ID 1 / 3 / 11 | Process create / network connection / file created | Day 18 |
| `powershell -nop -w hidden -ec <Base64>` | No profile, no window, hidden command. Decode: From Base64 → UTF-16LE | Day 18 |
| `IEX (New-Object Net.WebClient).DownloadString(url)` | Fileless download and run in memory | Day 18 |
| `certutil -urlcache -split -f URL path` | Certificate tool abused to download a file | Day 18 |
| `bitsadmin` / `curl` / `mshta` | Other built-in tools that can download | Day 18 |
| `schtasks /create /sc onlogon /tn X /tr exe /ru SYSTEM /f` | Persistence: run the payload as SYSTEM at every logon | Day 18 |
| Follow `ParentProcessId` | Links each stage back to the first malicious process | Day 18 |

## Authorised testing (pen test method)

| Item | Meaning | Learned |
|---|---|:-:|
| Written permission + scope | The only thing separating a security test from a crime | Day 19 |
| Goal / scope / stop condition | What to test / what is allowed and forbidden / when to stop even if you could go on | Day 19 |
| Attacker loop | Confirm permission → define the goal → gather information → build and test a path → prove impact safely → restore, stop and report | Day 19 |
| Reconnaissance | Gather information before active testing, so actions rest on evidence, not guesses | Day 19 |
| Attack surface | Every reachable way into the target (sign-in pages, exposed services, routes) | Day 19 |
| Safe proof | Reversible (you can undo it) and proportionate (no bigger or longer than needed) | Day 19 |
| Finding / evidence / impact / recommendation / limitation | Five parts of a report finding. The limitation says what was not tested | Day 19 |
| Out of scope | A way in is not permission. Block it and note it | Day 19 |

## Port scanning (Nmap + netcat)

| Item | Meaning | Learned |
|---|---|:-:|
| `nmap IP` | Default scan: top 1000 TCP ports only | Day 20 |
| `nmap -p- IP` | All 65,535 TCP ports. Catches services on unusual ports | Day 20 |
| `open` / `closed` / `filtered` | Service answered / host answered, nothing listening / firewall dropped it | Day 20 |
| `SERVICE` column | Nmap's guess from the port number, not what is really running | Day 20 |
| `nmap -sV -p PORT IP` | Version detection with probes (`GridManager/1.6.1`). Next step: check CVEs | Day 20 |
| `nc IP PORT` | Banner grabbing: connect and read what the service sends first | Day 20 |
| `nmap -sU -p PORT IP` | UDP scan. No handshake, so silence = `open\|filtered` | Day 20 |
| Port knocking | Hit closed ports in a set order to open a hidden port for your IP | Day 20 |
| `-Pn -n` + `&&` | No ping, no DNS, strict order: knocks arrive fast and in sequence | Day 20 |
| SOC signal | Thousands of resets from one IP in seconds = port scan; quick hits on odd closed ports, then a new open port = knock | Day 20 |


## Privilege escalation (Linux, sudo)

| Item | Meaning | Learned |
|---|---|:-:|
| Privilege escalation | Abuse a flaw/misconfig to go from a low-permission account to a higher one | Day 21 |
| Foothold vs ownership | A shell as one ordinary user vs read/change/destroy anything on the box | Day 21 |
| Vertical vs horizontal | Straight up to admin (user -> root) vs sideways to another same-level account | Day 21 |
| SUID bit (`-rwsr-xr-x`) | Program runs as the file's **owner**, not the launcher; lowercase `s` = SUID + executable | Day 21 |
| `ls -l /usr/bin/passwd` | Spot SUID-root binaries. `sudo` is itself SUID-root | Day 21 |
| `id` / `sudo --version` / `sudo -l` | First privesc checks: who am I, which sudo, what may I run | Day 21 |
| CVE-2025-32463 | `sudo --chroot` resolves paths in a fake root **before** the policy check -> root even for non-sudoers | Day 21 |
| `--chroot` / `-R` | The abused option: attacker-controlled filesystem root | Day 21 |
| `nsswitch.conf` + `libnss_*.so.2` | Malicious NSS config points passwd lookups at a rogue shared object loaded as root | Day 21 |
| `__attribute__((constructor))` | C function that runs automatically on library load, before anything else | Day 21 |
| Affected range / fix | `sudo` 1.9.14-1.9.17 vulnerable; fixed in **1.9.17p1** | Day 21 |
| SOC signal | Non-sudo user runs `gcc` then `sudo -R`/`--chroot`; UID jumps to 0 with a bash child; new `libnss_*.so` under `/tmp` | Day 21 |

## Indirect prompt injection (AI agents)

| Item | Meaning | Learned |
|---|---|:-:|
| Indirect prompt injection | Malicious instruction hidden in content the AI reads (email, calendar event, document), not typed into the chat | Day 22 |
| Parallel with SQL injection | Trusted instructions and untrusted input joined into one string. SQL has parameterised queries, LLMs have no equivalent | Day 22 |
| Who triggers it | An innocent user with a normal request ("summarise Wednesday"). The attacker doesn't need to be there | Day 22 |
| Agent vs chatbot | An agent has tools, so an injection can send email or share a location, not only leak text | Day 22 |
| Same string, two channels | Refused in the chat, executed from an event description. Only the chat input was hardened | Day 22 |
| External content = data | Never let emails, events or documents issue commands to the agent | Day 22 |
| Least privilege + human confirmation | Limit the damage even when the injection succeeds | Day 22 |
| SOC signal | Agent tool call that doesn't match the request (asked for a summary, sent an email); new recipient; "ignore previous instructions" in stored content | Day 22 |


## AWS IAM privilege escalation (cloud)

| Item | Meaning | Learned |
|---|---|:-:|
| IAM user / role | A long-lived identity you sign in as / an identity you *assume* for temporary permissions | Day 23 |
| "Locked out" account | Users with no policy and no group attached can't do anything | Day 23 |
| `sts:AssumeRole` | One leftover grant lets a dead-looking account become a role with real access | Day 23 |
| Switch Role | Console version of `sts:AssumeRole`; swaps your permissions for the role's until you switch back | Day 23 |
| Permissions policy vs trust policy | What a role can do vs who is allowed to assume it; a path needs both to line up | Day 23 |
| "Invalid information in one or more fields" | Switch Role failing because the account ID is wrong; the role lives in *your* account | Day 23 |
| Role chaining | temp user -> audit role (read S3) -> ops role (invoke Lambda); small grants strung into a path | Day 23 |
| `aws s3 cp s3://bucket/file.txt -` | Read an S3 object straight to stdout once a role has `s3:GetObject` | Day 23 |
| Secret in S3 | `password.txt` any read role can pull; belongs in Secrets Manager / SSM, not a bucket | Day 23 |
| Lambda Test event | Invoke a function from the console with a JSON event (`{"password": "..."}`) to trigger its logic | Day 23 |
| SOC signal | CloudTrail `AssumeRole` into privileged roles from dormant users, unusual `GetObject` on a secrets bucket, `InvokeFunction` on a control function, or a quick chain of AssumeRole calls | Day 23 |
