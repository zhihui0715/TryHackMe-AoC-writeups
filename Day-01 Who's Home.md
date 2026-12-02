---
event: TryHackMe Advent of Cyber 2026
day: 1
room: Who's Home?
category: Blue Team / SOC
status: solved
points: 56
date: 2026-12-02
tags:
  - ctf/thm-aoc
  - soc
  - windows
  - event-logs
---

# Day 1 · Who's Home?

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 1 · Blue Team · 56 pts
> McSkidy isn't alone in Wareville. Find out who's home by assessing user accounts.
> Room: [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)

> [!quote] Scenario
> A phishing email hit Wareville. The town emptied at **18:00 on 30 Nov**. When McSkidy logged in at **08:00 on 1 Dec**, someone had been on her workstation overnight. Find the account that shouldn't be there and disable it.

The workstation runs **ElfOS**, a made-up OS that behaves like Windows and uses the same Event IDs. Dates in the lab are day/month.

---

## 0 · Background

| Concept | Meaning |
|---|---|
| Operating system | Tells the hardware what to do, keeps the list of accounts, checks logins, controls access |
| User account | Username (who you are) + password (proof). Accounts stay after people leave |
| Standard user | Uses apps, manages own files, can't change the machine |
| Administrator | Installs software, changes settings, creates or disables accounts |
| Groups | Decide privilege. `Administrators` group = master key |
| Built-in accounts | `Administrator` and `Guest`. Usually unused or disabled, so activity on them is suspicious |
| Disable vs delete | Disabling stops the account and keeps the evidence |

---

## 1 · Who has access?

Opened **Local Users and Groups > Users**.

![Users list](images/d01-users.png)

| Account | Full name | Description | Note |
|---|---|---|---|
| Administrator | | Built-in admin | Built-in |
| betti_user | Betti Dangs | *(none)* | ⚠️ No description |
| buzz | Buzz | | |
| Guest | | Built-in guest | Disabled icon |
| holly | Holly | Town Records | |
| McSkidy_Admin | McSkidy | SOC Lead | Investigator |
| svc_backup | | Nightly backup service account | Service account |
| vihari | Vihari | IT Lead | |

> [!warning] First red flag
> Every real staff account has a role in its description. `betti_user` has none.

---

## 2 · Who are the admins?

Opened **Groups > Administrators**.

![Administrators group](images/d01-administrators.png)

Members: `Administrator`, `betti_user`, `McSkidy_Admin`, `vihari`.

- McSkidy (SOC Lead) and Vihari (IT Lead) need admin for their jobs.
- `betti_user` has no role but holds the master key.

---

## 3 · Who's new? (Event ID 4720)

**Event Viewer > Security > Filter Current Log >** `4720`

One account was created: **30/11/2026 10:05:22**.

> [!todo] Fill in
> Account created: `____` · Created by (Subject): `____`

---

## 4 · Who was active last night? (Event ID 4624)

Filtered `4624` and kept logins between **30/11 18:00** and **01/12 08:00**.

| Time | Account | Logon Type | Verdict |
|---|---|---|---|
| 30/11 22:15:31 | vihari | 10 (Remote) | Check alibi |
| 01/12 02:00:03 | svc_backup | 5 (Service) | ✅ Normal |
| 01/12 03:12:47 | betti_user | 10 (Remote) | ⚠️ Suspicious |
| 01/12 08:00:12 | McSkidy | | McSkidy herself |

*vihari, 22:15, remote*

![4624 vihari](images/d01-4624-vihari.png)

*betti_user, 03:12, remote*

![4624 betti_user](images/d01-4624-betti.png)

> [!success] svc_backup is baseline
> `svc_` = service account. Logon Type 5 = run by a program. It logs in at about **02:00 every day** (28/11, 29/11, 30/11, 01/12). A fixed daily pattern is a scheduled backup job, not an intruder.

---

## 5 · Check the alibis

Suspects from steps 3 and 4 checked against the **Mail** and **Notice Board**.

*Inbox*

![Secret Santa email](images/d01-mail-secret-santa.png)

| Suspect | Evidence | Verdict |
|---|---|---|
| vihari | IT Lead. HR email 30 Nov: **Employee of the Month: Vihari** | ✅ Explained |
| buzz | Secret Santa email: *"He's new, so go easy"* → **new intern** | ✅ Explained |
| holly | Auto-reply: out of office until 2 Jan, no computer access | Not active. Any login from her would be suspicious |
| betti_user | No email, no notice, no role, no description | ❌ Unexplained |

---

## 6 · Lock them out

**Local Users and Groups > betti_user > General >** ☑ **Account is disabled > Apply**

> [!check] Solved
> Flag: `THM{b3tt1_d4ngs_l0ck3d_0ut}`
> *Betti Dangs* → the flag is a pun on her full name.

---

## 7 · Bonus: how did they get in?

The room hints that the root cause is passwords. Two clues on the desktop:

**Phishing email** (30 Nov, 07:58), flagged by McSkidy.

![Phishing email](images/d01-phishing-email.png)

| Red flag | Detail |
|---|---|
| Lookalike sender | `rewards@tbfc-holidays.example`, not `tbfc.example` |
| Different Reply-To | `noreply@tbfc-holiday-rewards.example` |
| Too good to be true | All of December off, fully paid, free holiday |
| Urgency | Claim before 23:59 tonight, first come first served |
| Credential harvest | *"Confirm your details using your usual work login"* |
| Secrecy | *"Keep this offer to yourself"* |

**Recycle Bin**: `todo.txt`, deleted from `C:\Users\buzz\Desktop` on 30/11 16:48.

![todo.txt in Recycle Bin](images/d01-recycle-bin-todo.png)

> [!quote] todo.txt
> Admin password is STILL the default. Change it after the holidays!

> [!warning] Likely attack path (hypothesis)
> The built-in `Administrator` still uses a **default password** → attacker logs in → creates or promotes `betti_user` into Administrators → logs in remotely at 03:12. The phishing email shows the town was also being targeted for work logins.
> Check: who created which account in the 4720 event, and any `Administrator` logons.

Other files in the bin (`old_party_playlist.txt`, `secret_santa_ideas.txt`) are jokes. One playlist track: *"Last Christmas (I Gave You My Password)"*.

---

## ✅ Answers

| Question | Answer |
|---|---|
| What tells hardware what to do? | operating system |
| Which group gives an account full control of a Windows machine? | Administrators |
| Which tool shows a record of events on a Windows machine? | Event Viewer |
| What Event ID shows a successful login? | 4624 |
| Who is the Employee of the Month? | Vihari |
| Who is the new intern? | Buzz |
| Flag after disabling the imposter's account | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

---

## 🧪 Extra: on my own laptop

- `4624` on my PC: 4,000+ events, mostly `SYSTEM` and service logons. Real logs need filters, e.g. Logon Type 2, 7, 10, 11 only.
- `4625` (failed logon): 26 events in 3 weeks. Brute force would be hundreds in minutes.
- No `4720` at first: no account created inside the log window. Audit policy check:

```
auditpol /get /subcategory:"User Account Management"
```

- Generated my own `4720`, then `4726` on delete:

```
net user testuser Test12345! /add
net user testuser /delete
```

---

## 💡 Lessons

> [!tip]- Click to expand
> - Logs tell you **who did what**. Context (mail, notice board, schedules) tells you **whether it makes sense**.
> - Workflow: list accounts → check admins → new accounts (4720) → off-hours logins (4624) → rule out with evidence → contain.
> - Same 4624, different risk: Type 5 (service) vs Type 10 (remote).
> - Learn the baseline first (svc_backup at 02:00 daily) so the outlier stands out.
> - Disable, don't delete: keep the evidence.
> - SID ends in RID: 500 = built-in Administrator, 501 = Guest, 1001+ = created accounts. Renaming doesn't change the SID.
> - Default passwords + phishing = the classic way in. Next: Day 2, password security.
