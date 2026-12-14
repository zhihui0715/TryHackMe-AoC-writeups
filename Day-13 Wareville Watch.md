---
event: TryHackMe Advent of Cyber 2026
day: 13
room: Wareville Watch
category: Blue Team
status: done
points:
date: 2026-12-14
tags:
  - ctf/thm-aoc
  - blue-team
  - soc
  - siem
  - alert-triage
---

# Day 13 · Wareville Watch

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 13 · Week 3: Blue Team Foundation
> The lights go out across Wareville. McSkidy's **Security Operations Centre (SOC)** stays online on its backup generator. The bank, hospital and school stop reporting, and the **Grid Training Centre** shows a single alert. The job: work the alert in the **Wareville Watch** SIEM console, decide what it is, and write a clean hand-off for the next analyst.
> No VM. Everything runs in the in-browser Wareville Watch site (View Site).

![Room](images/d13-room.png)

### Learning objectives

- Explain what a Security Operations Centre (SOC) does
- Describe how a SIEM collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

---

## 1 · Reading a normal event

![Wareville Watch](images/d13-wareville-watch.png)

The first record in Wareville Watch is a baseline. You learn what normal looks like before hunting for what isn't.

```text
Time:        08:02
Source:      SCHOOL-LAPTOP-03
Destination: school.wareville.local
Action:      Allowed
```

| Field | Meaning |
|---|---|
| **Source** | Where the activity started (the school laptop) |
| **Destination** | Where it was going (the school website) |
| **Action** | Decision made by whatever sat in the path, here a firewall. `Allowed` passed its rules, `Blocked` would have stopped it |

In plain words: at 08:02, `SCHOOL-LAPTOP-03` connected to the school website and the firewall let it through.

![Task 1 answers](images/d13-task1-answers.png)

---

## 2 · How a SIEM works

![SIEM diagram](images/d13-siem-diagram.png)

Every device in Wareville keeps records. A laptop notes who signed in, a server notes which files were opened, network kit notes which connections were made.

| Term | Meaning |
|---|---|
| **Event** | One thing that happened: a login, a file opened, a connection |
| **Log** | A stored record of one or more events |
| **Host source** | Logs from the device itself: laptops, workstations, servers (`SCHOOL-LAPTOP-03` sign-in, `BANK-SERVER-01` file access) |
| **Network source** | Logs from kit that watches traffic between devices: firewalls, proxies, DNS servers (`TOWN-DNS-01` lookups) |

Host logs tell you what happened **on** a machine. Network logs tell you what travelled **between** machines. A good SOC watches both.

Hundreds of devices, far too many logs to read by hand. That's the job of a **SIEM** (Security Information and Event Management):

1. **Log collection (ingestion)**: a small agent or forwarder on each device sends its logs to the SIEM, which stores them in one common format.
2. **Correlation + detection rules**: the SIEM runs rules across all of it. A rule describes activity worth a person's attention: a sensitive system accessed, repeated failed sign-ins, a device reaching somewhere it shouldn't.
3. **Alert**: when a rule matches, the SIEM raises an alert for an analyst.

Wareville Watch collected **2,481 records** that morning.

![Task 2 answers](images/d13-task2-answers.png)

---

## 3 · From events to alerts

The order matters:

```text
Event  --(detection rule)-->  Alert  --(analyst judgement)-->  Incident or closed case
Thousands a day               A handful reach the queue        Only what is proven
```

| Term | Meaning |
|---|---|
| **Alert** | A rule flagged some activity for a person to check. A **question**, not a verdict |
| **Incident** | A security problem that has been **confirmed** and needs handling |

First alert in the queue:

![Alert queue](images/d13-alert-queue.png)

```text
Time:        08:05
Source:      MCSKIDY-SOC
Destination: HOUSE-GENERATOR
Alert:       Generator controller accessed
```

The title sounds alarming. McSkidy checks the context before reacting:

```text
Daily generator status check: 08:05
```

Time, source and destination all match the planned check. The event is real and the rule was right to flag it, but the context shows **expected activity**. She closes it and records why.

> [!tip] Closing is a result
> Closing an alert with a stated reason is a finished piece of work, not a failure to find something. The next shift needs to see *why* it was closed.

![Task 3 answers](images/d13-task3-answers.png)

---

## 4 · Investigating the blackout

![Blackout alert](images/d13-blackout-alert.png)

The alert that arrived as the town lost power:

```text
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

A **heartbeat** is a small, regular message telling the monitoring system a device is still online. A missing heartbeat explains why the alert fired. It doesn't explain what happened to the controller.

Known context:

- Approved destinations for the grid controller: `updates.wareville.local`, `soc.wareville.local`
- Known maintenance: generator check at 08:05. **No grid maintenance listed.**

Timeline, earliest to latest:

![Blackout timeline](images/d13-blackout-timeline.png)

| Time | Source | Destination | Result | Read |
|---|---|---|---|---|
| 08:11 | `GRID-TRAIN-01` | `updates.wareville.local` | Allowed | On the approved list. Routine |
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in | Context. Tells you where to look, proves nothing |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed (three connections) | Bare IP, **not** on the approved list |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Controller stopped sending its heartbeat | One minute after the unapproved connections |

Why each row counts or doesn't:

- **08:12 test account.** A test account is for admin checks and rehearsals, usually around planned maintenance. There's none planned. Still, the row doesn't show an unapproved action, and it doesn't tell you who sat at that laptop. Treat it as a lead pointer, not evidence.
- **08:13 bare IP.** A name stands for an address, but nothing in the timeline ties `10.10.24.19` to either approved name. So it's an unapproved destination.
- **The sequence.** Unapproved destination three times, then a lost heartbeat one minute later. That pairing is what needs attention.

Pinned evidence: **Unapproved destination** (08:13) and **Controller stopped reporting** (08:14).

### McSkidy's decision

| Option | Why not / why |
|---|---|
| Close the alert | Throws away a real lead |
| Declare a confirmed attack | Claims more than the records prove. We see unusual activity, not who caused it or why |
| **Escalate for investigation** | Passes the lead on without a verdict. The measured call |

![Task 4 answers](images/d13-task4-answers.png)

---

## 5 · From lead to hand-off

![Lead vs incident](images/d13-lead-vs-incident.png)

Shifts change and cases move between analysts. The last thing McSkidy does is write a **hand-off**, so the next person carries on without repeating her work.

A good hand-off keeps two things apart:

| What we **observed** (a lead) | What is **not proven** yet (would make it an incident) |
|---|---|
| An unapproved destination was contacted | Who or what made the connection |
| The connection was made three times | How they reached the controller |
| The heartbeat stopped straight afterwards | What travelled across the connection |
| The timing is recorded and can be checked | Whether anything else was affected |

Naming an attacker you can't prove sends the next analyst chasing the wrong lead. That's harder to undo than saying nothing.

The note:

![Hand-off](images/d13-handoff.png)

| Field | Value |
|---|---|
| Affected asset | `GRID-TRAIN-01` |
| Useful observation | It contacted an unapproved destination three times before its heartbeat stopped |
| Next action | Escalate for further investigation |

```text
ESCALATION NOTE · CASE W-1315
GRID-TRAIN-01 contacted an unapproved destination three times before its
heartbeat stopped. Escalate the alert for further investigation.
```

It doesn't claim this caused the wider blackout, and it doesn't name who did it. Both are outside what the evidence shows.

![Case closed](images/d13-flag.png)

The summary: **2,481** records collected → **4** events on the controller timeline → **2** pieces of evidence that mattered → **1** alert escalated.

---

## ✅ Answers

| Question | Answer |
|---|---|
| Which device started the normal connection? | `SCHOOL-LAPTOP-03` |
| Where was the connection going? | `school.wareville.local` |
| What is the platform that collects logs from across the network and applies detection rules to them? | `SIEM` |
| Logs that come from a device itself, such as a laptop or server, are which kind of log source? | `host` |
| What does a SIEM apply to the collected logs to decide what needs a person's attention? | `detection rules` |
| What do we call a stored record of one or more events? | `log` |
| Before any detection rule matches it, what do we call the single generator controller access at 08:05? | `event` |
| Which context showed that the generator alert was expected? | `maintenance schedule` |
| Does an alert alone confirm that an incident has happened? | `No` |
| Which destination was not approved for `GRID-TRAIN-01`? | `10.10.24.19` |
| What happened immediately after the repeated connections? | `The controller heartbeat stopped` |
| What should McSkidy do with the alert? | `Escalate for investigation` |
| At this point, is the grid activity a confirmed incident, or still a lead to investigate? | `lead` |
| Should the hand-off name who caused the activity? | `No` |
| Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen? | `THM{EV1DENCE_B4_CL41MS}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Event → log → alert → incident. A rule turns an event into an alert. Only an analyst, with evidence, turns an alert into an incident.
> - An alert is a question. Read it, then go find the context that answers it: maintenance schedules, approved destination lists, asset owners.
> - Learn normal first. The 08:02 school record made the 08:13 bare-IP connection easy to spot.
> - Always read source → destination, then compare the destination against what's allowed for that asset.
> - Three outcomes for an alert: close (with a reason), escalate (lead, not proven), declare incident (proven). Pick the one the evidence supports, no more.
> - The flag says it: evidence before claims.
>
> **SOC angle**
> - This is the L1 analyst loop: triage the queue, close the false positives with a reason, escalate the real leads with a clean note.
> - Most alerts in a real SOC are benign. The generator alert is the common case. Alert fatigue comes from closing them without documenting why.
> - A hand-off template that works: **asset**, **what was observed** (facts with timestamps), **what is not known**, **next action**. No guesses about attackers.
> - Next steps for the L2 on this case: network logs for `10.10.24.19` (what is it, what else talked to it), host logs on `GRID-TRAIN-01`, and who used the test account on `TBFC-LAPTOP-07` at 08:12.
> - Real parallel: grid and ICS attacks like the 2015 Ukraine power outage were first seen as operators losing visibility of devices. A lost heartbeat after odd outbound traffic is worth escalating.
