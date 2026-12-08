---
event: TryHackMe Advent of Cyber 2026
day: 7
room: Web Fundamentals
category: Web
status: done
points:
date: 2026-12-08
tags:
  - ctf/thm-aoc
  - web
  - html
  - css
  - javascript
  - dns
  - http
  - phishing-analysis
---

# Day 7 · Web Fundamentals

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 7 · Web
> McSkidy is home alone in an empty Wareville. On Day 6 she used an LLM to analyse the phishing email. Today she takes apart the link inside it, `https://tbfc-holiday-2026.thm/confirm`, to learn how the site works and who is behind it.
> No AttackBox, no VM. A split-screen tool called **How Websites Really Work** shows the page three ways: **The Site**, **The Code**, **The Request**.

![Room](images/d07-room.png)

### Learning objectives

- Learn the building blocks of a web page: HTML, CSS and JavaScript
- See how the web works behind the scenes (DNS, HTTP)
- Investigate the phishing URL and get closer to the AoC mystery

---

## 1 · The bait

The email told Wareville staff they had all of December off, fully paid, and asked them to "confirm" before Friday at `https://tbfc-holiday-2026.thm/confirm`. The attackers have already taken the site down, but McSkidy saved a copy in the TBFC office.

![The bait email](images/d07-bait-email.png)

The email had two jobs: empty the town so McSkidy is alone, and get people to click the link.

---

## 2 · What the victim saw vs. what the browser reads

**The Site** tab shows the page a victim landed on: a festive "TBFC Holiday Gift Portal" form. **The Code** tab shows the HTML the browser builds it from.

![The Site and The Code](images/d07-view-site.png)

Every website is built from three languages:

| Language | Job | Example |
|---|---|---|
| **HTML** | Structure: text, buttons, images, form fields | `<h1>`, `<p>`, `<img>`, `<input>` |
| **CSS** | Style: colours, fonts, sizes, layout | `h1 { color: red; }` |
| **JavaScript** | Behaviour: animations, pop-ups, interactivity | Not needed for a simple phishing page |

A minimal HTML page wraps everything in `<html>`, with `<head>` for the title, styles and scripts, and `<body>` for what you actually see.

### Reading the phishing page's code

```html
<style>
  body   { background: #fdf6e3; font-family: Arial; }
  h1     { color: #1a4731; }
  button { background: #c9a84c; color: #1a4731; }
</style>
...
<form method="POST" action="/submit">
  <label>Full Name</label>
  <input type="text" value="Sarah" />
  <label>Department / Team</label>
  <input type="text" />
  <label>Which systems and applications do you use daily?</label>
  <textarea rows="2"></textarea>
  <label>For account verification, please enter your current system password</label>
  <input type="password" />
  <label>What security tools does your team use?</label>
  <textarea rows="2"></textarea>
  <button type="submit">Claim My Gift →</button>
</form>
```

| Line | What it tells you |
|---|---|
| `<style>` block | CSS that makes it look like a real HR portal. `#fdf6e3` is the cream background |
| `method="POST" action="/submit"` | Everything typed into the form gets **sent to the attacker's server** |
| `value="Sarah"` | Name pre-filled from the email. The page is personalised per victim |
| `type="password"` | A real HR form never asks for your system password. This field should have stopped everyone |
| Systems / security tools fields | Recon. The attackers want to know what software and defences TBFC runs |
| `type="submit"` | "Claim My Gift" fires the POST request |

**Site purpose:** collect passwords, roles, daily systems and installed security tools from every employee, to plan the main attack while McSkidy is alone.

![Task 2 answers](images/d07-task2-answers.png)

---

## 3 · How the browser finds the site: DNS

Machines only understand IP addresses. Before any page loads, the browser asks a **DNS resolver** to turn the domain name into an IP.

| Step | From → To | Message |
|:-:|---|---|
| 1 | Browser → DNS resolver | "What is the address for `tbfc-holiday-2026.thm`?" |
| 2 | DNS resolver → Browser | `10.10.87.42` |
| 3 | Browser → Web server | Connects to `https://10.10.87.42` and requests the page |

The full flow:

1. Open `https://tbfc-holiday-2026.thm/confirm`
2. Resolve `tbfc-holiday-2026.thm` to `10.10.87.42`
3. Connect to that IP
4. Take the path from the URL: `/confirm`
5. Request the page over HTTP
6. The server responds with the HTML, CSS and JavaScript

![Request flow](images/d07-request-flow.png)

**HTTPS** is the same HTTP protocol, encrypted. Nobody in between can read the traffic. Note what that does **not** mean: the padlock says the connection is private, not that the site is honest. This phishing page used HTTPS too.

---

## 4 · The conversation: HTTP request and response

![HTTP request and response](images/d07-http-request-response.png)

**Request (browser → server)**

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
Accept: text/html
```

**Response (server → browser)**

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1842
Set-Cookie: session=abc123; HttpOnly

<!DOCTYPE html>
<html>
<head><title>TBFC Holiday...
```

| Header | Meaning |
|---|---|
| `GET /confirm` | Method + path: "give me the confirm page" |
| `Host` | Which domain you asked for (one IP can host many sites) |
| `User-Agent` | Identifies the browser and OS |
| `Accept` | Formats the browser will take |
| `200 OK` | Status code: request succeeded |
| `Content-Type` / `Content-Length` | Body is HTML, 1842 bytes |
| `Set-Cookie` | Server stores a session record in the browser. `HttpOnly` blocks JavaScript from reading it |

### Methods and status codes

| Method | Used when |
|---|---|
| `GET` | Opening a page |
| `POST` | Logging in, submitting a form, posting a comment |
| `DELETE` | Deleting a comment, a user, etc. |

| Code | Meaning |
|:-:|---|
| 200 | OK |
| 404 | Not Found |

Victims sent a `GET` when they opened the link and a `POST` when they clicked "Claim My Gift".

---

## 5 · Meet the GET Bandits

Task 3 names the likely culprits: the **GET Bandits**, a duo of green **Echo** and red **Techno**, known for web application attacks. They are probably behind the email, the website and the whole operation. McSkidy has even chatted with Echo before. Their end goal is still unknown.

---

## ✅ Answers

![Task 3 answers](images/d07-task3-answers.png)

| Task | Question | Answer |
|:-:|---|---|
| 2 | What language defines the structure of web pages and uses tags like `<p>`? | `HTML` |
| 2 | In the demo site (The Code), what is the hex value of the page's background? | `#fdf6e3` |
| 2 | What language can be used for web page animation and interactivity? | `JavaScript` |
| 3 | What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `10.10.87.42` |
| 3 | What User-Agent header did the browser provide? | `Mozilla/5.0` |
| 3 | What status code did the web server return? | `200` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - HTML is structure, CSS is style, JavaScript is behaviour. A phishing page only needs the first two.
> - Read the source, not the screen. The form's `action` attribute tells you exactly where the data goes.
> - A `type="password"` field on an "HR gift" page is a giveaway. No legitimate HR form asks for your password.
> - DNS turns a name into an IP. The domain can look friendly, the IP behind it is what you block.
> - HTTPS means encrypted, not trustworthy.
> - Every page load is a request and a response. Method, path, headers and status code describe the whole exchange.
>
> **SOC angle**
> - IOCs from today: domain `tbfc-holiday-2026.thm`, IP `10.10.87.42`, path `/confirm`, form endpoint `/submit`. Block the domain and IP, then search proxy and DNS logs for anyone who resolved or visited them.
> - Any `POST` to `/submit` on that host means a user typed something in. Treat those users' passwords as compromised and reset them.
> - Status codes matter in log analysis: a run of 401/403/404 followed by a 200 can mean brute force or directory scanning that finally hit.
> - User-Agent strings help spot automated tools (`curl`, `python-requests`, scanners), but they are trivial to fake. Use them as a clue, never as proof.
