---
event: TryHackMe Advent of Cyber 2026
day: 5
room: Looking Up Wareville
category: OSINT
status: in-progress
points:
date: 2026-12-06
tags:
  - ctf/thm-aoc
  - osint
  - recon
  - robots-txt
  - metadata
  - exiftool
---

# Day 5 · Looking Up Wareville

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 5 · OSINT
> Every person in Wareville got a phishing email written just for them. McSkidy wants to know how the bandits learned so much without hacking anything. Theme: **Open Source Intelligence (OSINT)**. Look at the town the way an attacker would, using only public information.
> Target: the Wareville Gazette website on the VM (`http://10.48.153.62`). AttackBox needed (Firefox + terminal).

![Room](images/d05-room.png)

> [!quote] Scenario
> The phishing emails weren't generic. The baker's email named her bakery. The harbourmaster's email knew which boat he owned. McSkidy suspects nobody broke in at all: the town handed the information over, one page and one post at a time.

### Learning objectives

- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it

---

## 1 · What OSINT means

**OSINT = Open Source Intelligence.** "Open source" here has nothing to do with software. It means information that is public and free to read: a staff page, a LinkedIn profile, a company PDF.

No hacking, no passwords, no laws broken. That is why it works so well for attackers: the target never knows anyone looked. Recon like this happens before the first phishing email is sent.

---

## 2 · The front door: the Gazette site

![Front page](images/d05-front-page.png)

`http://10.48.153.62` is the Wareville Gazette, a normal small-town newspaper site. The front page story is the phishing wave itself: "Entire Town Reports Same Holiday Offer", by Jamie Frostwood, Features Editor.

Every article has a byline with a **name and job title**. That's already OSINT.

### The staff page

![Our Team page](images/d05-staff-page.png)

`/staff.html` (Our Team) lists everyone with their role and work email:

| Name | Role | Email |
|---|---|---|
| Marguerite Holloway | Editor | marguerite.holloway@gazette.thm |
| Jamie Frostwood | Features Editor | jamie.frostwood@gazette.thm |
| Priya Danniston | Harbour Correspondent | priya.danniston@gazette.thm |
| Ade Marchetti | Business Desk | ade.marchetti@gazette.thm |
| Tomas Bell | Photography | tomas.bell@gazette.thm |
| Nell Okonkwo | Subscriptions | nell.okonkwo@gazette.thm |

The email format is **`firstname.lastname@gazette.thm`**. Once you know the format, you can email anyone in the building, even people not listed here. Tools like hunter.io do this guessing at scale in real engagements.

---

## 3 · The back door: `robots.txt`

`robots.txt` sits at the root of most sites. It tells search engines like Google which pages not to index. Two things to know:

1. It is **public**. Anyone can read it.
2. "Please don't index this" is **not** "you can't go here". It is a request, not access control.

![robots.txt](images/d05-robots.png)

```text
User-agent: *
Allow: /
Disallow: /archive/
```

`/archive/` isn't linked anywhere on the site. Typing it into the address bar loads it straight away:

![Contributor Archive](images/d05-archive.png)

**Contributor Archive**: "Internal reference for the newsdesk. Byline handles are used in the copy system and on filed documents. Not linked from the public site."

It maps **usernames to real people**, with a short bio each:

| Handle | Person | Bio details |
|---|---|---|
| `mholloway` | Marguerite Holloway | Editor since 2011, lives on the harbour road |
| `jfrostwood` | Jamie Frostwood | Writer since 2019, features desk since 2023, sea swimmer, reluctant cyclist |
| `pdanniston` | Priya Danniston | Harbour and fishing fleet, joined 2022 |
| `amarchetti` | Ade Marchetti | Business and local economy, compiles circulation figures |

Second pattern: usernames are **first initial + surname**. Combined with the email format, one name gives you both the login name and the email.

The archive also has a PDF to download: `WarevilleGazetteAnnualReport2025.pdf`.

---

## 4 · The report that talks too much: metadata (`exiftool`)

Every file stores data about itself, called **metadata**. A photo can hold the camera model, date and GPS location. A Word or PDF document often holds the **account name of the person who made it**. None of it shows when you open the file.

`exiftool` reads it. Firefox saved the PDF to `~/Downloads`:

```bash
root@ip-10-48-181-203:~# cd Downloads
root@ip-10-48-181-203:~/Downloads# ls
WarevilleGazetteAnnualReport2025.pdf
root@ip-10-48-181-203:~/Downloads# exiftool WarevilleGazetteAnnualReport2025.pdf
```

![exiftool output](images/d05-exiftool.png)

| Field | Value |
|---|---|
| File Size | 2.4 kB |
| PDF Version | 1.3 |
| **Author** | **`jfrostwood`** |
| Create Date | 2025:11:14 09:42:17+00:00 |
| Creator / Producer | Microsoft Word |
| Subject | Circulation and readership review |
| Title | The Wareville Gazette - Annual Report 2025 |
| Page Count | 1 |

The `Author` field isn't a person's name. It's the **username** the writer logs in with. Word copies it into the file automatically.

Side findings an attacker would also note:
- They use **Microsoft Word**, so a malicious `.docx` lure would look normal to them.
- `File Modification Date` shows 2026-12-06: that's when I downloaded it, not when it was written. `Create Date` is the real one.

---

## 5 · One name, everywhere

People pick one handle and reuse it for years: social media, forums, games, work systems. Find the username once, search for it everywhere, and you collect the same person's accounts one after another. **Sherlock** and **WhatsMyName** automate this by checking one name against hundreds of sites.

Here the search is short. `Ctrl+F` for `jfrostwood` on the archive page:

![jfrostwood on the archive](images/d05-archive-jfrostwood.png)

`jfrostwood` = **Jamie Frostwood**.

### Putting the profile together

![Four things anyone can look up](images/d05-profile-diagram.png)

| Source | What it gave |
|---|---|
| Front page byline | Name + job: Jamie Frostwood, Features Editor |
| Staff page | Email: jamie.frostwood@gazette.thm |
| `robots.txt` → `/archive/` | Hidden page with handles and bios |
| PDF metadata | Username `jfrostwood` |
| Archive bio | Joined 2019, features desk 2023, covers council, harbour redevelopment and winter markets, sea swimmer, reluctant cyclist |

That's everything needed for a convincing phishing email. Example of what an attacker could write: *"Hi Jamie, following your harbour redevelopment piece, the council has updated the winter market plans. Shared doc attached."* Real topic, real name, correct email. Nothing was hacked to get any of it.

---

## ✅ Answers

![Answers](images/d05-answers.png)

| Task | Question | Answer |
|:-:|---|---|
| 2 | What is the name of the file that tells search engines which pages to skip? | `robots.txt` |
| 2 | Which username is stored in the report's metadata? | `jfrostwood` |
| 2 | Which member of Gazette staff does that username belong to? | `Jamie Frostwood` |
| 3 | What the Town Gave Away | _not done yet_ |

---

## 🔎 Command and tool cheat sheet

| Command / tool | Purpose |
|---|---|
| `http://<site>/robots.txt` | Read the paths the owner doesn't want indexed |
| `exiftool <file>` | Read a file's metadata (author, dates, software, GPS) |
| `exiftool -Author <file>` | Show only one field |
| `exiftool -all= <file>` | Strip all metadata before publishing (defence) |
| `Ctrl+F` in Firefox | Find text on a page |
| Sherlock / WhatsMyName | Check one username across hundreds of sites |

Extras not used in the room: `curl http://<site>/robots.txt` reads it from the terminal; `exiftool *.pdf` checks a whole folder at once; `/sitemap.xml` is the other file worth checking on any site.

---

## 💡 Lessons

> [!tip]- Click to expand
> - OSINT is the attacker's first step. Public pages answered every question here with zero hacking.
> - A **staff page** gives names, roles and the email format. One known format = every email address in the company.
> - `robots.txt` is a **map of what the owner wants hidden**, readable by anyone. Never rely on it to protect a page; use authentication.
> - "Not linked" is not "hidden". If the URL works, anyone who guesses or finds it gets in.
> - **File metadata** leaks usernames, software and dates. Check `Author` with `exiftool` on every document you find.
> - Usernames get reused. One handle links a work account to a real person.
>
> **SOC angle**
> - This maps to MITRE ATT&CK **Reconnaissance (TA0043)**: Search Victim-Owned Websites (T1594) and Gather Victim Identity Information (T1589). Recon like this leaves almost no trace in your logs, apart from web server hits on `/robots.txt` and `/archive/`.
> - When a whole organisation gets **personalised** phishing, assume recon came first. Ask "what did we publish?", not only "who clicked?".
> - Defences for the Gazette report: put `/archive/` behind a login, strip metadata from published files (`exiftool -all=` or Word's Inspect Document), keep bios less personal, use a shared desk address (features@) on the public page, and train staff that targeted emails will quote real details.
> - Check your own employer the same way: staff page, `robots.txt`, PDFs on the site. Five minutes shows what an attacker sees.
