---
event: TryHackMe Advent of Cyber 2026
day: 3
room: Gone Phishing
category: Security Awareness
status: solved
points:
date: 2026-12-04
tags:
  - ctf/thm-aoc
  - phishing
  - phishing-links
  - social-engineering
  - email-analysis
---

# Day 3 · Gone Phishing

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 3 · Security Awareness · 30 min
> Everyone in Wareville got the same email except McSkidy. Theme: **phishing links**. Learn the red flags, then sort a live inbox email by email.
> Room: Gone Phishing · Walkthrough video: Eva Benn, *Advent of Cyber 2026 Day 3: Gone Phishing*

![Room](images/d03-room.png)

> [!quote] Scenario
> McSkidy runs the SOC for **TBFC** (domain `wareville.thm`). She wakes up to a deserted town. The day before, every resident got a personalised email: *a fully paid December off, courtesy of your employer*. Bank tellers, hospital staff, even the police believed it and left. No firewall was broken and no password was cracked. One email did it.

---

## 1 · Warm-up: the fake prize (Task 1)

The task has a **"You've won a prize!"** button. It opens a TryHackMe-branded "Daily Prize Draw": an iPhone 17 Pro Max, a countdown timer, a big red **Claim** button.

![Fake prize draw](images/d03-prize-claimed.png)

| What made it convincing | What gave it away |
|---|---|
| **Branding**: THM logo, colours and layout | **Source**: real THM prizes show up in your dashboard, not inside a task |
| **Urgency**: countdown (`00:47:01`, "then re-drawn") | **Urgency**: real prize draws don't have countdown timers |
| **Prize**: specific, desirable, addressed to you | **The ask**: any prize that needs you to "confirm your details" is a red flag |

![Three things that made it convincing](images/d03-prize-convincing.png)
![Marked as spam](images/d03-prize-spam.png)

Same recipe as the Wareville email: something you want + time pressure + just enough official branding.

---

## 2 · Why phishing works (Task 2)

![Task 2](images/d03-task2.png)

**Phishing** = a scam delivered electronically (usually email) that gets a person to click a link, type a password, or approve a payment. It attacks **people**, not software. That makes it **social engineering**.

> [!example] Real case: Google and Facebook, 2013 to 2015
> A man in Lithuania got the two companies to wire over **$120 million**. He registered a company in Latvia with the same name as Quanta Computer, a real hardware supplier both firms already paid, then emailed invoices with forged contracts and fake corporate stamps to the staff who paid that supplier. He never touched a firewall or a security team.

### The three persuasion levers

| Lever | In the Wareville email | Why it works |
|---|---|---|
| **Authority** | Claims to come from your employer | People comply with requests from someone in charge |
| **Tempting offer** | A fully paid December off | An unexpected gift lowers your guard |
| **Urgency** | Act before the offer disappears | Time pressure makes you react instead of check |

Stack all three and even careful readers feel the pull.

### Scale no longer gives it away

Old mass scams were identical, so you learned to recognise them. AI now writes thousands of unique, personalised versions with the right name and employer. Same goes for spelling: **good grammar no longer proves an email is safe**.

### Phishing lifecycle

![Phishing lifecycle](images/d03-phishing-lifecycle.png)

| Step | Wareville example |
|---|---|
| 1. Pick the target | The whole town at once |
| 2. Build the bait | Fake council email, free holiday |
| 3. Send it out | From a lookalike address |
| 4. The hook | Everyone clicks the link |
| 5. The payoff | Town emptied, logins stolen |

Spam filters and email checks block a lot in the background, but polished phishing still gets through. **The reader is the last line of defence.**

---

## 3 · The five red flags (Task 3)

![Task 3](images/d03-task3-red-flags.png)

> [!example] Real case: 2016 US presidential campaign
> A senior campaign staffer got a fake Google security alert telling him to change his password. It was forwarded to the help desk, which replied that it was *legitimate*. The person who wrote that reply later said he meant to type *illegitimate*. The button was clicked, the password went into a lookalike login page, and the private emails were published. The sender looked like Google, the greeting used his first name, the grammar was clean. **The link was the tell**: it pointed at a shortened `bit.ly` address, and no real Google security alert sends you to a link shortener.

| # | Red flag | What to look for | Example |
|:-:|---|---|---|
| 1 | **Real sender vs display name** | The display name is a label anyone can set. Expand it and read the real address | Name `TBFC HR`, address from a stranger's domain |
| 2 | **Lookalike domain** | Built to pass a quick glance | `wareviIle.thm` (capital I for l), `wareville-hr.thm` (added word), `warevile.thm` (missing letter) |
| 3 | **Masked link** | Link text can say anything | A "Confirm my holiday" button that points elsewhere |
| 4 | **Urgency and pressure** | Real organisations rarely demand action in minutes | "Act today or lose your paid December off" |
| 5 | **Generic greeting** | Sent to thousands at once | "Dear Customer" |

### Checking a link before you click

| Device | How |
|---|---|
| Desktop | **Hover** over the link, read the real URL in the bottom corner of the browser |
| Phone | **Long-press** the link to preview the address |

If the domain doesn't match what you were promised, don't click. If the request is unexpected, confirm it through a **second channel**: a phone number or contact you already trust, never one from inside the message.

> [!tip] The order matters
> **Verify the source → verify the destination → verify the request.** Sender and link expose most scams before the story gets a chance to persuade you. When four signals look fine, the fifth still decides it.

---

## 4 · The Verdict: sorting the Wareville inbox (Task 4)

![Task 4](images/d03-task4.png)
![Inbox start](images/d03-inbox-start.png)

Rules: every real TBFC email comes from `wareville.thm`. 11 emails, 2 lives.

> [!warning] Not everything is a trap
> A real email can have a scary subject and ask for quick action. A perfectly written email can be fake. And some phishing comes from a **correct address** because the sender's mailbox was stolen first, so an unexpected request still needs a second channel. Judge the sender and the destination, not the mood.

### Results

| # | Display name | Real address | Subject | Verdict | Me |
|:-:|---|---|---|:-:|:-:|
| 1 | TBFC Helpdesk | `admin@tbfc-helpdesk-support.thm` | System Maintenance Notice: Your Account Will Be Suspended | 🎣 | ✅ |
| 2 | Google AI Talent Team | `noreply-events@zoom-webinars.us` | Social Media Manager Opportunity, Google AI | 🎣 | ✅ |
| 3 | Wareville Parcel Post | `tracking@parcel-post-updates.info` | Your Order Has Shipped, Track Your Package | 🎣 | ✅ |
| 4 | TBFC Cloud Drive | `sales@cloud-storage-upgrade.web.id` | Upgrade to 250GB Storage Today | 🎣 | ✅ |
| 5 | TBFC IT Support | `it-support@wareville.thm` | Your TBFC Password Expires in 3 Days | ✉️ | ❌ |
| 6 | TBFC Rewards & Perks | `promo@fanbundle-rewards.info` | A Free World Cup 2026 Fan Bundle Is Waiting for You | 🎣 | ✅ |
| 7 | Wareville Parcel Post | `delivery@warevile-post.thm` | Missed Delivery: Your Package Needs a Redelivery Fee | 🎣 | ✅ |
| 8 | TBFC IT Security | `security-noreply@wareville-secure-alerts.net` | Unusual Sign-In Detected on Your Account | 🎣 | ✅ |
| 9 | TBFC IT Helpdesk | `helpdesk@wareville.thm` | Scheduled Maintenance This Weekend, No Action Needed | ✉️ | ✅ |
| 10 | TBFC Human Resources | `hr@wareville.thm` | 2027 Benefits Enrollment Is Now Open | ✉️ | ✅ |
| 11 | Wareville Townhall | `townhall@warevile.thm` | You've Earned It: A Fully Paid December Off! | 🎣 | ✅ |

**Score: 10/11** (8 phishing, 3 legitimate). Lost one heart on #5.

### Every link in the inbox

| # | Button | Real destination | Matches `wareville.thm`? |
|:-:|---|---|:-:|
| 1 | Verify My Account | `tbfc-helpdesk-support.thm` | ❌ |
| 2 | Schedule My Interview | `https://zoom-webinars.us/apply?ref=gai` | ❌ |
| 3 | Track My Package | `parcel-post-updates.info` | ❌ |
| 4 | Upgrade My Storage | `https://cloud-storage-upgrade.web.id/checkout?plan=250gb` | ❌ |
| 5 | Update My Password | `https://wareville.thm/account/password` | ✅ |
| 6 | Claim My Fan Bundle | `https://fanbundle-rewards.info/redeem?code=WC2026` | ❌ |
| 7 | Pay Redelivery Fee | `https://warevile-post.thm/pay?track=WV88213` | ❌ (missing L) |
| 8 | Review My Account | `https://wareville-secure-alerts.net/review?acct=mcskidy` | ❌ |
| 9 | View Maintenance Status | `https://wareville.thm/status` | ✅ |
| 10 | Review My Benefits | `https://wareville.thm/hr/benefits` | ✅ |
| 11 | Confirm My Holiday | `https://tbfc-holiday-2026.thm/confirm` | ❌ |

The link column alone gives the right answer for all 11 emails.

---

### #1 · TBFC Helpdesk 🎣

![Email 1](images/d03-email01.png)
![Email 1 result](images/d03-email01-result.png)

- Address `tbfc-helpdesk-support.thm`, verify link goes to the same domain. No connection to `wareville.thm`.
- "Dear User". A real helpdesk knows who it's writing to.
- Suspends accounts "before maintenance begins tonight". No IT department gives hours of warning instead of days.
- The `Reference: MAINT-TBFC-1122` line is there to look official. It proves nothing.

### #2 · Google AI Talent Team 🎣

![Email 2](images/d03-email02.png)
![Email 2 result](images/d03-email02-result.png)

- Claims Google AI, address is a `zoom-webinars.us` webinar system.
- "Hi there" = mass mail.
- "Spots for this round are limited" = urgency. Pretext: fake job offer.

### #3 · Wareville Parcel Post (shipped) 🎣

![Email 3](images/d03-email03.png)
![Email 3 result](images/d03-email03-result.png)

- `parcel-post-updates.info` matches no Wareville or TBFC domain.
- No order number or item. Works on curiosity: if you don't remember ordering, you click to find out.
- "So you don't miss the delivery window" = invented urgency.

### #4 · TBFC Cloud Drive 🎣

![Email 4](images/d03-email04.png)
![Email 4 result](images/d03-email04-result.png)

- `cloud-storage-upgrade.web.id` has nothing to do with TBFC.
- The checkout link takes payment outside TBFC's real billing portal. Goal: card details.

### #5 · TBFC IT Support ✉️ (my mistake)

![Email 5](images/d03-email05.png)
![Email 5 result](images/d03-email05-result.png)

I marked it phishing because "password expires in 3 days" sounds like a classic phish. It was real:

- Sender `it-support@wareville.thm` and link `wareville.thm/account/password`. Both genuine.
- "Hi McSkidy", by name.
- Calm: "If you've already changed it recently, you can ignore this message."

> [!failure] Where I went wrong
> I judged the **subject**, not the evidence. Exactly the trap the room warned about: a real email can sound urgent. Red flags 1 to 3 all passed, so the verdict should have been legitimate.

### #6 · TBFC Rewards & Perks 🎣

![Email 6](images/d03-email06.png)
![Email 6 result](images/d03-email06-result.png)

- Sender and link on `fanbundle-rewards.info`.
- "Dear Valued Employee".
- "Before the offer closes tonight" + "once the bundles run out" = urgency plus scarcity.

### #7 · Wareville Parcel Post (redelivery fee) 🎣

![Email 7](images/d03-email07.png)
![Email 7 result](images/d03-email07-result.png)

- `warevile-post.thm`: **missing an L**.
- Couriers don't email a payment link to release a held parcel.
- "Dear Customer". The `?track=WV88213` in the link looks specific but proves nothing.

### #8 · TBFC IT Security (unusual sign-in) 🎣

![Email 8](images/d03-email08.png)
![Email 8 result](images/d03-email08-result.png)

- `wareville-secure-alerts.net`: brand name + extra words + different TLD.
- Location **unknown**, device **unknown**. A real alert knows the browser, device and rough location.
- Fear pretext, same as the 2016 campaign email.

### #9 · TBFC IT Helpdesk (maintenance) ✉️

![Email 9](images/d03-email09.png)
![Email 9 result](images/d03-email09-result.png)

- Same "maintenance" topic as #1, but sender and link are both `wareville.thm`.
- Asks for nothing. Addressed by name. Compare with #1 directly: the topic is identical, the evidence is opposite.

### #10 · TBFC Human Resources ✉️

![Email 10](images/d03-email10.png)
![Email 10 result](images/d03-email10-result.png)

- `hr@wareville.thm`, link `wareville.thm/hr/benefits`.
- No pressure: open "through the end of the month", "whenever it's convenient".

### #11 · Wareville Townhall: the email that emptied the town 🎣

![Email 11](images/d03-email11.png)
![Email 11 result](images/d03-email11-result.png)

- `townhall@warevile.thm`: the same missing-L trick as #7.
- "Confirm My Holiday" points to `tbfc-holiday-2026.thm`, a domain TBFC never used.
- Pulls all three levers: authority (Townhall/HR), tempting offer (December off, fully paid), urgency ("before this Friday").

### Replay note

The inbox is randomised. Playing again gives a different set and order, e.g. *"Your TBFC Cloud Drive Account Has Been Blocked"* ("Dear Customer", files deleted in 24 hours, collapsed sender) and *"Your TBFC Perks Membership Has Been Suspended"* ("Dear Member", reactivate for $1.99). Other subjects seen: "Re: Invoice Follow-Up", "Quick Favor, Need This Handled Today" from a "CFO", "Final Reminder: Claim Your Free Dash Cam Today". Same five checks work on all of them.

![Replay inbox](images/d03-replay-email01.png)

---

## ✅ Answers

| Task | Question | Answer |
|:-:|---|---|
| 1 | Read the scenario, then continue when you are ready | No answer needed |
| 2 | Phishing tricks a person into acting rather than breaking into software. What is the general category of attack? | social engineering |
| 2 | The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? | urgency |
| 2 | The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines? | people |
| 3 | On a desktop, what action lets you preview a link's true destination without clicking it? | hover |
| 3 | Display name reads TBFC HR, real address ends in `@wareviIle.thm` with a capital I instead of lowercase l. What kind of deceptive domain is this? | lookalike domain |
| 3 | An unexpected, urgent request claims to be from your employer. What is the separate, known-good route you use to confirm it? | second channel |
| 4 | Flag the Wareville inbox reveals once you clear the pass threshold | `THM{wareville_mcskidy_last_line_of_defense}` |

![Task 2 answers](images/d03-task2-answers.png)
![Task 3 answers](images/d03-task3-answers.png)
![Flag](images/d03-flag.png)

---

## 📚 Next rooms suggested by TryHackMe

- **Phishing Basics**
- **Phishing Analysis Fundamentals**
- **Phishing Emails in Action**

---

## 💡 Lessons

> [!tip]- Click to expand
> - Phishing = social engineering. It attacks people, so no patch fixes it. The reader is the last line of defence.
> - Three levers: **authority, tempting offer, urgency**. The Wareville email used all three.
> - Order of checks: **source → destination → request**. Sender address first, then hover the link, then ask "is this request normal?".
> - Lookalike domains come in three flavours: swapped character (`wareviIle`), extra word (`wareville-hr`, `wareville-secure-alerts`), missing letter (`warevile`).
> - Link shorteners (`bit.ly`) in an "official" security alert = red flag. That one detail would have stopped the 2016 campaign hack.
> - Good grammar proves nothing now. AI writes clean, personalised phishing at scale.
> - **Don't over-flag.** I failed #5 by judging the scary subject. Evidence decides, not mood. #1 vs #9 is the best pair to remember: same topic, opposite verdict.
> - A correct sender can still be phishing if that mailbox was compromised. Unexpected request = confirm via a second channel.
> - Link to Day 2: phishing is how strong passwords still get stolen (fake login page), which is why MFA matters.
>
> **SOC angle**
> - Reported-phish triage: same five checks, plus headers (`Return-Path`, `Received` chain, SPF / DKIM / DMARC results).
> - Hunt lookalike domains (`warevile`, `wareviIle`, `wareville-*`) in mail gateway and proxy logs to find who else received or clicked.
> - After a confirmed phish: find all recipients, pull the email from mailboxes, block sender and link domains, reset passwords and check sign-ins (`4624`) for anyone who submitted credentials.
