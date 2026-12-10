---
event: TryHackMe Advent of Cyber 2026
day: 9
room: One Number Away
category: Web
status: done
points:
date: 2026-12-10
tags:
  - ctf/thm-aoc
  - web
  - idor
  - broken-access-control
  - enumeration
  - base64
---

# Day 9 · One Number Away

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 9 · Web
> McSkidy now knows who she's up against: the GET Bandits, who work through a website one endpoint at a time. Her biggest worry is the Gazette's **subscriber portal**, where thousands of Wareville residents keep their names, addresses and payment details. She still has her own subscriber login, so she logs in as herself and tries the first thing the bandits would have tried.
> AttackBox + target VM (`10.49.128.111`).

![Room](images/d09-room.png)

### Learning objectives

- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

---

## 1 · The coat check

You hand your coat to a hotel coat check and get ticket 42. Your coat goes on hook 42. Later you hand back the ticket and get whatever is on hook 42.

Now imagine the attendant never looks at you. You say "forty-three, please" and walk away with a stranger's coat. No lock picked, nobody snuck past. You asked for something that wasn't yours and nobody checked.

![Coat check](images/d09-coat-check.png)

**IDOR** (Insecure Direct Object Reference) is that attendant. A website stores records in numbered slots and puts the slot number in the web address so it knows which one to fetch. It becomes an IDOR when the site fetches **whatever number you ask for** without checking the record belongs to you.

---

## 2 · Your own account first

Log in to the Gazette subscriber portal at `http://10.49.128.111` with McSkidy's details from the room: `mcskidy` / `h0meAl0ne2026`.

![Subscriber portal login](images/d09-login.png)

You land on her account page: name, subscription, email, delivery address, member since, and private account notes. All hers, all fine.

![McSkidy's account, user_id=54](images/d09-own-account.png)

The interesting part is the address bar:

```text
http://10.49.128.111/account.php?user_id=54
```

| Part | Meaning |
|---|---|
| `account.php` | The page you want |
| `?` | Everything after this tells the page what to show |
| `user_id=54` | A **parameter**: name `user_id`, value `54` (McSkidy's slot) |

![URL parameter theory](images/d09-url-param.png)

The page doesn't show McSkidy's account because she logged in as McSkidy. It shows it because the address says `54`. And nothing stops you typing another number.

---

## 3 · Change one number

Edit the address bar to `user_id=53` and press Enter.

![user_id=53, Emeka Vane](images/d09-user53.png)

**Emeka Vane**, subscriber 53. Email `emeka.vane@wareville.thm`, delivery address, private notes ("Renewal reminder sent. No outstanding balance."). Somebody else's data, served to McSkidy.

That's the whole break-in. No tools, no payload, nothing that looks odd in a log.

### What the server actually returned

Opening DevTools (F12) → **Network** on the same request:

![Network tab for user_id=53](images/d09-network.png)

| Field | Value | What it tells you |
|---|---|---|
| Request | `GET /account.php?user_id=53` | A normal page load |
| Status | `200 OK` | The server happily said yes |
| `Server` | `Apache/2.4.58 (Ubuntu)` | Same web server stack as Day 8 |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | The dev did care about caching private pages. Just not about who asks for them |

A correct fix would have answered `403 Forbidden` (or `404`) here. A `200` for someone else's record is the bug.

---

## 4 · How far does it go: enumeration

Every subscriber sits behind a number. Accounts are created in order, so the **lowest numbers are the oldest accounts**, usually the people who set the system up.

Working down to `user_id=1`:

![user_id=1, Head of Security](images/d09-flag.png)

**Wendell Barlowe**, subscriber 1, *Staff account, Head of Security*, member since March 2004. His private notes are the real story:

- Every household that clicked had someone named on the Gazette's own **staff page**.
- Every one of those emails quoted something the Gazette had **already published**.
- So whoever is behind it read the town first, then wrote to it.
- He raised it with the council twice and was told both times not to alarm anyone.

That ties straight back to earlier days: staff pages leak names and email formats (Day 5 OSINT), and convincing phishing quotes real, public details (Day 3).

The notes end with the flag as the **portal recovery key**:

```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

**Enumeration** means trying every number in turn. By hand it's a few accounts. An attacker scripts it. As an illustration of the idea (not something I ran here):

```bash
for i in $(seq 1 100); do
  curl -s -b "PHPSESSID=<session>" "http://10.49.128.111/account.php?user_id=$i" -o "user_$i.html"
done
```

A site with 50,000 subscribers empties in a couple of minutes this way. Many real customer-data breaches started exactly like this.

---

## 5 · Why it worked: authentication vs authorisation

![Same login, one number changed](images/d09-diagram.png)

| Check | Question | Gazette portal |
|---|---|:-:|
| **Authentication** | "Who are you?" Answered by logging in | ✅ Done |
| **Authorisation** | "Are you allowed **this specific** record?" Answered by the server, every request | ❌ Skipped |

The portal confirms you are logged in as *somebody*, then trusts the number in the address bar. Being logged in as one user is treated as permission to see every user.

The missing check was there on the very first request too. `user_id=54` only looked safe because it happened to be McSkidy's. The flaw shows up only when you ask for something that isn't yours.

> "They checked my ticket," McSkidy says. "They never checked my face."

---

## 6 · Hiding the number is not a fix

![Task 3](images/d09-task3.png)

### Attempt 1: disguise it with Base64

Instead of `user_id=54` the site sends `user_id=NTQ=`. Looks like a token. It isn't:

```bash
echo NTQ= | base64 -d     # 54
echo -n 55 | base64       # NTU=
```

Base64 is an **encoding**, not encryption. No key, no password. Decode, add one, encode, carry on. The disguise costs an attacker about ten seconds (or one CyberChef recipe).

> [!tip] Spotting Base64
> Letters, digits, `+` and `/`, length a multiple of 4, often ending in `=` or `==`. If a "random" ID looks like that, try decoding it.

### Attempt 2: long random IDs (UUIDs)

`user_id=3f9c2a1e-...` instead of counting up. This genuinely helps: there's no "next" number to guess, so mass enumeration stops. But if an attacker gets a valid ID some other way (a shared link, a forwarded email, a log, an API response), the server still hands the account over. Guessing got harder. Asking didn't.

### The only real fix

| "Fix" | Stops guessing? | Stops access? |
|---|:-:|:-:|
| Base64 the ID | ❌ | ❌ |
| Random UUIDs | ✅ mostly | ❌ |
| **Server-side ownership check on every request** | ✅ | ✅ |

The server must compare the requested record with the logged-in user's session, every time, before sending anything back. It has to happen on the server, because anything the browser enforces can be changed or skipped.

---

## ✅ Answers

![Task 2 answers](images/d09-answers.png)

| Task | Question | Answer |
|:-:|---|---|
| 2 | What is the name of the parameter in the address bar that decides which account is displayed? | `user_id` |
| 2 | What flag is stored in the head of security's account notes? | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |
| 3 | If you enjoyed this room, check out the IDOR room | No answer needed |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Any ID you can see (URL, form field, cookie, JSON body) is an ID you can change. Always try your neighbour's number on a target you're authorised to test.
> - Low IDs are old accounts, and old accounts are often admins and staff. Start at `1`.
> - Logging in proves who you are. It says nothing about what you're allowed to see. Most IDORs are **horizontal** access (same role, another user's data); some are vertical (a normal user reaching admin data).
> - Encoding (Base64) is not security. Random IDs slow attackers down but don't stop them. Only a server-side ownership check fixes IDOR.
> - IDOR is part of **Broken Access Control**, #1 on the OWASP Top 10.
>
> **How real companies stop this**
> - Look up records through the session, not the URL: `/account` shows *my* account, no ID needed.
> - Where an ID is needed, check `record.owner == session.user` (or role) on every request, in one shared function so no endpoint forgets it.
> - Return `403`/`404` for records you don't own, and test for it: log in as user A, request user B's record, expect a refusal.
> - Use random IDs as a second layer, never as the only one.
>
> **SOC angle**
> - IDOR traffic looks normal: `GET` requests, `200` responses, a valid session. No scanner User-Agent, no `404` storm like Day 8's Gobuster.
> - What gives it away: **one session reading many different `user_id` values**, usually sequential (54, 53, 52 ... 1) and fast. A real subscriber only ever opens their own.
> - Useful detection: count distinct `user_id` values per session or IP in the web logs over 5 minutes. Anything above 1 or 2 on a "my account" page is worth an alert.
> - Response: kill the session, block the IP, fix the check, then work out **which records were read** from the logs. That's the breach scope, and with names, addresses and payment details it likely means notifying affected users (in Malaysia, under the PDPA).
