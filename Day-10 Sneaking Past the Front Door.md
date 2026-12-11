---
event: TryHackMe Advent of Cyber 2026
day: 10
room: Sneaking Past the Front Door
category: Web
status: done
points:
date: 2026-12-11
tags:
  - ctf/thm-aoc
  - web
  - sql-injection
  - authentication-bypass
  - owasp
---

# Day 10 · Sneaking Past the Front Door

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 10 · Web
> A fake "December off" giveaway emptied Wareville, and McSkidy is alone in the SOC hall. The GET Bandits have hit the **Bank of Wareville Admin Portal** with their usual opening move: an **authentication bypass** that walks through the login without a valid password. They left their own files on the dashboard behind it. McSkidy goes in after them the same way.
> Static site only: no AttackBox, no VM. Split-screen view from **View Site** at the top of Task 2.

![Room](images/d10-room.png)

### Learning objectives

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

---

## 1 · Authentication bypass

A login page guards the valuable part of an app: admin panels, customer records, payments. An **authentication bypass** is any trick that gets you through it without valid credentials.

![What is an authentication bypass](images/d10-auth-bypass.png)

| Method | Example | Seen before |
|---|---|:-:|
| Default / weak credentials | `admin` / `admin` never changed | Day 2 |
| Logic flaws | Page that never checks you logged in, or `isAdmin=false` edited on the way to the server | Day 9 (IDOR is a cousin) |
| Session / token tricks | Guessing, replaying or forging the session cookie | Day 7 (cookies) |
| **SQL injection** | Login input that rewrites the database query | **Today** |

Real examples: CVE-2022-1388 let attackers skip the login on F5 BIG-IP's management interface entirely, and the `' OR 1=1 --` trick has shown up in real breaches for over 20 years. Broken authentication has its own slot on the OWASP Top 10.

---

## 2 · How a login normally talks to the database

The app takes what you typed and drops it into a SQL query:

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```

If the database returns a row, you're in. If it returns nothing, wrong username or password.

The problem: your input sits **inside the quotes** of a query the app built by gluing strings together. If you type a quote yourself, you close the string early and everything after it is read as SQL, not as a username.

---

## 3 · Reading the payload piece by piece

Type this into the **username** field (leave the password empty):

```text
' OR 1=1 --
```

The query becomes:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

| Piece | What it does |
|---|---|
| `'` | Closes the username string early. Username is now empty: `username = ''` |
| `OR 1=1` | `1=1` is always true (a **tautology**). `anything OR true` = true, for every row |
| `--` | Starts a SQL **comment**. The database ignores the rest of the line, including `AND password = ''` |

![Intended login vs SQL injection](images/d10-sqli-diagram.png)

So instead of *"find the user whose username and password both match"*, the database now hears *"find any user where the username is empty **or** 1=1"*. Every row matches. The app sees rows come back, assumes the login worked, and takes the first row as the logged-in user.

> [!tip] The trailing space
> In MySQL, `--` only counts as a comment when a space follows it (`-- `). That's why payloads are often written `' OR 1=1 -- -` or `' OR 1=1 #`. The room's version works as written, but keep the space (or use `#`) on real MySQL targets.

---

## 4 · The portal

![Accessing the admin portal](images/d10-picking-the-lock.png)

The Bank of Wareville login has one detail its developers should never have shipped: a **Query Preview** panel that shows the SQL being built live as you type. For an attacker that's an unlocked window.

### Normal input first

I typed McSkidy's real credentials to watch where my input lands:

![Query preview with valid credentials](images/d10-query-preview.png)

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'reindeerRulez!';
```

Both values sit between single quotes, and nothing stops a quote of my own from breaking out of them. The help panel also shows the simulated `users` table, with passwords stored in **plaintext**:

![Simulated users table](images/d10-users-table.png)

| ID | Username | Password |
|:-:|---|---|
| 1 | mcskidy | reindeerRulez! |
| 2 | echo_bandit | g3tb4nd1t |
| 3 | techo_admin | wh1t3h4t2026 |
| 4 | mayor_mallow | marshmall0w |
| 5 | frosty_finance | sn0wfl4k3$ |

Logging in with valid credentials works, but gives no flag. The dashboard says so:

![Valid login, no flag](images/d10-valid-login.png)

### The bypass

Username `' OR 1=1 --`, password empty, **Log In**. The portal opens on the **admin dashboard**, flag front and centre:

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

Behind it are the GET Bandits' **Operation Files**: a log of endpoints they've been hitting across Wareville, from the Town Hall records to the TBFC portals.

> [!note] Extra (not run here): picking a user
> `' OR 1=1 --` logs you in as whoever is in row 1. To choose the account, name it and comment out the password check: `techo_admin' --` gives `WHERE username = 'techo_admin' -- ' AND password = ''`. Same idea, more targeted.

---

## 5 · How the bank should have built it

The dashboard shows the vulnerable code next to the fixed version.

**Vulnerable** (string concatenation):

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

**Secure** (parameterised query):

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

With a **parameterised query** (also called a **prepared statement**), the SQL and the user input travel to the database separately. The `%s` placeholders are filled in as **data**, never as code. McSkidy's `' OR 1=1 --` becomes a very strange username that matches nobody. The database never reads it as part of the query.

| Defence | Stops SQLi? | Note |
|---|:-:|---|
| **Parameterised queries / prepared statements** | ✅ | The real fix. Every query, every input |
| Stored procedures (built safely) | ✅ | Only if they don't concatenate inside |
| Allow-list input validation | Partly | Good for things like sort columns, not a fix by itself |
| Escaping quotes | Weak | Easy to get wrong, last resort |
| Hiding the query preview | ❌ | Removes the hint, not the bug |

Source: OWASP SQL Injection Prevention Cheat Sheet (linked in the room).

---

## ✅ Answers

![Answers](images/d10-answers.png)

| Question                                                                                             | Answer                                                       |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| What type of vulnerability allows an attacker to manipulate SQL queries through user input?          | `SQL Injection`                                              |
| What is the flag displayed on the admin dashboard after successfully bypassing the login?            | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`                           |
| What type of SQL query defence treats user input as data rather than executable code?                | `Parameterised Queries` (also accepted: prepared statements) |
| In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line? | `comment` nothing                                            |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Any input that ends up inside a SQL query is a possible injection point: login forms, search boxes, URL parameters (Day 9's `?user_id=`), cookies, headers.
> - The test is a single `'`. If the page errors or behaves differently, the input probably reaches the query unescaped.
> - A login bypass needs three parts: break out of the string (`'`), make the condition true (`OR 1=1`), throw away the rest (`--`).
> - Gluing user input into SQL is the bug. Parameterised queries are the fix. Blocklisting words like `OR` is not.
> - This bank made it worse: plaintext passwords in the table and a debug panel showing the live query in production. Hash passwords (bcrypt/argon2) and never ship debug output.
> - SQLi sits under **Injection** in the OWASP Top 10. Today was the gentlest form; the same flaw can dump whole databases (UNION-based, blind, time-based). Next room: TryHackMe *SQL Injection Introduction*.
>
> **SOC angle**
> - What to look for in web/WAF logs: `'`, `OR 1=1`, `--`, `#`, `/*`, `UNION SELECT`, `SLEEP(`, often URL-encoded (`%27` for `'`, `%20OR%201%3D1`).
> - Catch: login forms use `POST`, so the payload sits in the request body. Default Apache/Nginx access logs record only the URL, so the attack can be invisible there. You need a WAF, app-level logging or database query logs.
> - Strong signal: a successful admin login with no matching normal pattern (no prior failed attempts, odd username string, new IP), or a burst of SQL errors from one IP just before a success.
> - Database side: queries with `OR 1=1` or a comment in the `WHERE` clause should never appear from the app. Alert on them.
> - Response: block the IP, check what the session accessed after login, rotate credentials (these were stored in plaintext, so treat them all as stolen), then fix the query.
