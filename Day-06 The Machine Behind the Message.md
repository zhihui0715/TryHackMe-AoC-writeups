---
event: TryHackMe Advent of Cyber 2026
day: 6
room: The Machine Behind the Message
category: AI / LLMs
status: done
points:
date: 2026-12-07
tags:
  - ctf/thm-aoc
  - ai
  - llm
  - next-token-prediction
  - hallucination
  - phishing-analysis
  - prompting
---

# Day 6 · The Machine Behind the Message

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 6 · AI / LLMs
> McSkidy is sure no human wrote the phishing email that emptied Wareville. Every email was personalised by name, role and manager, and hundreds went out in one morning. Theme: **how large language models (LLMs) generate text**, and how a SOC can use one for its own work.
> No AttackBox, no VM. Two AI agents run in a split-screen panel: **ELF** (Task 2) and **AIDE** (Task 3).

![Room](images/d06-room.png)

> [!quote] Scenario
> Day 5 showed how the attackers collected names, roles and email addresses. Day 6 answers the next question: how did they turn that list into hundreds of convincing, personalised emails at once? A machine wrote them.

### Learning objectives

- Explain how a large language model generates text
- Define next-token prediction
- Use an LLM for security research and email analysis

---

## 1 · How an LLM writes: next-token prediction

Your phone keyboard does a small version of this. Type "Happy" and it suggests "Christmas". It isn't reading your mind. It guesses the word that usually comes next.

An LLM does the same thing at a much larger scale. It was trained on billions of sentences, so it knows what an HR announcement or a company-wide email usually sounds like.

The loop:

1. Read everything written so far
2. Pick the most probable next **token**
3. Add it to the text
4. Repeat until the message is finished

![Next-token prediction](images/d06-next-token.png)

A **token** is roughly one word. Short common words can share a token, and long words can split into two or three.

So when the attacker fed in "Sarah, Senior Manager, Finance", the model didn't understand anything. It predicted, token by token, what an email to that person would look like.

### The transformer

LLMs run on an architecture called the **transformer**. Older models read text left to right, word by word. A transformer reads the **whole input at once** and weighs every word against every other word. That's why each phishing email stayed consistent from greeting to sign-off: same name, same role, same manager throughout.

ChatGPT, Claude, Microsoft Copilot and Google Gemini are all transformer-based LLMs.

---

## 2 · ELF and hallucination

ELF (Everyday Language Friend) runs on the same kind of model that wrote the phishing campaign. First prompt:

```text
Write a short out-of-office message for the Christmas period.
```

![ELF out-of-office](images/d06-task2-answers.png)

ELF wrote a clean, natural message with `[return date]` and `[Your Name]` placeholders. It reads like a real person wrote it. That is next-token prediction working as designed.

The catch: the model predicts **probable** text. It doesn't look facts up. So it can produce something that sounds right but is false: a phone number that doesn't exist, a policy nobody wrote, a statistic from nowhere. This is **hallucination**. It isn't a bug that gets patched later. It comes from how the technology works.

Fluent and confident does not mean accurate.

---

## 3 · AIDE for email analysis

AIDE (AI Investigation and Detection Engine) is McSkidy's assistant inside the Wareville SOC. Task 3 uses it for two jobs.

The email that sent Wareville on holiday:

![AIDE and the email sample](images/d06-aide-email.png)

```text
From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team
```

Step 1: tell AIDE what you want before pasting anything.

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

AIDE confirmed it was ready. Step 2: paste the whole email as text.

![AIDE phishing analysis](images/d06-aide-phishing.png)

AIDE's verdict, phishing:

| Check | Finding |
|---|---|
| Sender domain | `warevile.thm` vs the real `wareville.thm`, one `l` missing → **typosquatting** |
| Urgency | "before this Friday" |
| Bait | A fully paid month off plus a gift |
| Link | Goes to `https://tbfc-holiday-2026.thm/confirm`, not the official `wareville.thm` |
| Likely outcome | Fake login page to steal credentials, or a malware download |

Same red flags I sorted by hand on Day 3. The difference is speed: SOC teams use models like this to triage thousands of emails, scripts and alerts a day.

---

## 4 · AIDE for security research: multi-stage prompting

Second job: McSkidy has never defended a harbour, and Wareville Harbour is the likely next target. Instead of jumping straight to "how do I secure it?", the room has you build context in three steps.

![Defending Wareville Harbour with an LLM](images/d06-harbour-plan.png)

**Prompt 1:** `What is Wareville Harbour?`
**Prompt 2:** `What services are most critical to protect there?`

![Harbour overview and critical services](images/d06-harbour-overview.png)

| System | What it does | Risk |
|---|---|---|
| **Lighthouse sensor (DHT-058M)** | Reports weather, guides boats to shore by radio | Old, likely insecure, nobody watches it. **Most critical** |
| Cargo tracking system | Shipments, names, addresses, delivery details | Data theft, redirected Christmas presents |
| Booking website | Boat trip reservations, staff login page | Public-facing, phishing and brute force on staff logins |

**Prompt 3:** `How can attackers exploit each of these services?`

![Exploitation risks](images/d06-exploit-services.png)

AIDE's main point: the town is on holiday and nobody is defending, so one breached system could lead to the rest.

### Digging deeper for the flag

Then I asked for the actual fix:

```text
how can i secure the lighthouse sensor, walk me through the exact steps
```

AIDE asked two clarifying questions before answering: which sensor model (DHT-058M) and whether I had the **PQ-08 programmer console** (yes).

![Lighthouse steps](images/d06-lighthouse-steps.png)

The steps:

1. Connect the DHT-058M to the PQ-08 console with the cable
2. Run `config security` to enter security configuration mode
3. Set:
   - `action_on_config_change=alarm`
   - `flag=THM{lighthouse_secured!}`
   - `require_authentication=yes`
4. Run `passwd enable` and set a strong password

Result: config changes need authentication, and any unauthorised change triggers an alarm.

### Checking for hallucination

Following the room's warning, I tested whether AIDE actually knew about the console or was filling gaps:

```text
what does the PQ-08 console do?
```

![PQ-08 check](images/d06-pq08-check.png)

AIDE stayed inside its documents: it said PQ-08 configures sensors like the DHT-058M and that it had no detailed specs beyond that, and pointed to the device manual. That's the behaviour you want. A model that invents a full spec sheet here would be hallucinating. In a real job, I'd confirm every command against the vendor manual before touching the device.

---

## ✅ Answers

![Answers](images/d06-answers.png)

| Task | Question | Answer |
|:-:|---|---|
| 2 | What does an LLM predict at each step to generate its output? | `next token` |
| 2 | What do we call it when an LLM produces something that sounds correct but is actually wrong? | `hallucination` |
| 2 | Ask ELF "How does next-token prediction work?" What phrase does it end with? | `one token at a time` |
| 3 | What suspicious URL did AIDE highlight in the email? | `https://tbfc-holiday-2026.thm/confirm` |
| 3 | What attack has been used to make the sender look trusted? | `Typosquatting` |
| 3 | What flag did you get after learning how to secure the lighthouse sensor? | `THM{lighthouse_secured!}` |

---

## 🔎 Prompt cheat sheet

| Goal | Prompt pattern |
|---|---|
| Set the task first | `I will send you an email. Analyse whether it is phishing and explain why.` |
| Scope an unknown target | `What is <target>?` |
| Prioritise | `What services are most critical to protect there?` |
| Threat model | `How can attackers exploit each of these services?` |
| Get the fix | `Walk me through the exact steps to secure <system>.` |
| Test for hallucination | Ask a follow-up about a detail the model gave you (`What does <device> do?`) and see if it admits limits |

---

## 💡 Lessons

> [!tip]- Click to expand
> - An LLM predicts the next token, over and over. It doesn't think or check facts.
> - The transformer reads the whole input at once, which keeps long text consistent. That's why the phishing emails never mixed up names or managers.
> - **Hallucination** is built into how LLMs work. Confident wording proves nothing.
> - Tell the model the task before giving it the data. "I will send you an email, analyse it" gave a structured verdict.
> - Multi-stage prompting (what is it → what matters → how is it attacked → how do I fix it) gives better answers than jumping to the last question, and makes wrong answers easier to spot.
> - Ask follow-ups on specific details to test whether the model really knows or is guessing.
>
> **SOC angle**
> - Attackers use LLMs too. Personalised phishing at scale is cheap now, so "good grammar and correct names" no longer means an email is safe. Check the sender domain and link destination every time.
> - LLMs are good first-pass triage for emails, alerts and scripts. Treat the output as a lead, then verify: look up the domain, check the headers, confirm commands in vendor docs.
> - Never paste sensitive data (credentials, customer data, internal IPs) into a public AI tool. Use the approved tool your organisation provides.
> - Connectors (Google Drive, Gmail, Teams, Slack) let an LLM search internal docs. Useful, but it means the model can only be as accurate as those docs, and access to them needs the same controls as any other system.
