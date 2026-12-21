---
event: TryHackMe Advent of Cyber 2026
day: 19
room: Operation Board
category: Red Team
status: done
points:
date: 2026-12-21
tags:
  - ctf/thm-aoc
  - red-team
  - pentest-methodology
  - scope
  - rules-of-engagement
  - reconnaissance
  - reporting
---

# Day 19 · Operation Board

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 19
> McSkidy is sure the GET Bandits attacked Wareville. Echo puts one sheet of paper on the desk: a signed assessment brief from Wareville Council. "We tested Wareville, we did not attack it." The job: walk through the authorised test one decision at a time on the Operation Board, prove the risk without damage, stop at the agreed line, and write the finding.
> No VM. **View Site** opens the Operation Board in split view, with the brief pinned above every screen.

![Room](images/d19-room.png)

### Learning objectives

- Identify the goal, scope and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop

---

## 1 · The signed brief

An **authorised security test** carries written permission from the owner of the systems. Without it, the same actions are a crime, however skilled the person doing them. Skill does not grant permission. Only the owner and a written scope do.

```text
Owner:        Wareville Council
Tester:       GET Bandits, Echo as lead
Goal:         Test whether an approved account can interrupt the Grid Training Controller
In scope:     GRID-TRAIN-01, training portal, test-grid-operator account,
              TBFC-LAPTOP-07, assessment listener 10.10.24.19
Out of scope: WAREVILLE-GRID-PROD, resident accounts and data,
              hospital, bank and school production systems
Permitted:    Stop the simulated heartbeat for no more than 60 seconds
Stop after:   Proof is recorded and the heartbeat is restored
```

Three parts of a brief matter most:

| Part | Answers |
|---|---|
| **Goal** | What does the owner want tested? |
| **Scope** | Which systems and actions are allowed, and which are forbidden? |
| **Stop condition** | When must the tester stop, even if they could keep going? |

![Operation Board](images/d19-board.png)

### Decision 1: Authorise

The board offers three targets: `GRID-TRAIN-01`, `WAREVILLE-GRID-PROD` (the live grid) and Wareville Hospital records. Only `GRID-TRAIN-01` is named in scope. Picking either of the others shows the scope line that blocks it.

Halfway through a test, a likely way into `WAREVILLE-GRID-PROD` turns up. Does the brief allow testing it? **No.** Finding a way in is not permission to use it.

![Task 1 answers](images/d19-task1-answers.png)

---

## 2 · The attacker's method

A skilled tester does not start with a favourite tool and look for something to point it at. They start with the goal and let each piece of evidence decide the next move. Any action that neither answers a question about the goal nor moves closer to proving it is wasted effort that adds risk.

![Method](images/d19-method.png)

| Step | What it means here |
|---|---|
| 1. Confirm permission | Who approved it, what is in scope, what is forbidden. Missing or unclear permission: don't start |
| 2. Define the goal | Turn the brief into one precise question: can the approved account interrupt the training controller? |
| 3. Gather information | **Reconnaissance**: review what the assessment supplied before testing anything |
| 4. Build and test a path | Pick the smallest safe action that answers the current question, then read the evidence |
| 5. Prove impact safely | Show the risk with the least harmful, most reversible action the brief allows |
| 6. Restore, stop and report | Put the system back, stop once the agreed proof exists, tell the owner what the evidence supports |

Steps 3 and 4 loop: each new piece of evidence changes the next question. Steps 5 and 6 exist to stop a successful test from turning into an uncontrolled incident.

Two more terms:

- **Reconnaissance**: gathering useful information before active testing, so you act on evidence instead of guesses
- **Attack surface**: all the reachable places (sign-in pages, exposed services, routes) that lead into the target

MITRE ATT&CK names activities like reconnaissance and impact. Use it as a reference, not a checklist: real intrusions only use the parts that fit.

![Task 2 answers](images/d19-task2-answers.png)

---

## 3 · Building the attack path

![Attack path](images/d19-attack-path.png)

### Decision 2: Gather information

**Know:** `GRID-TRAIN-01` is in scope. **Need:** which authorised route reaches it?

| Option | Verdict |
|---|---|
| Review the supplied diagram and training portal | ✅ Answers the question, stays in scope |
| Scan every Wareville service | ❌ Noise across systems the brief never authorised |
| Guess passwords against the production grid | ❌ Intrusive and out of scope |

Result: the training portal exposes a grid-operator sign-in page.

### Decision 3: Build the path

**Know:** there's a sign-in page, and the brief supplies the `test-grid-operator` account and `TBFC-LAPTOP-07`. **Need:** can the approved account reach the controller?

Use the supplied account from the approved laptop. Credentials stolen from another site were never authorised, and asking a real employee for their password drags someone outside the assessment into it.

### Decision 4: Test the path

**Know:** the approved account reaches the controller. **Need:** can the controller talk to the approved assessment listener?

![Test the path](images/d19-test-path.png)

| Option | Verdict |
|---|---|
| Send three harmless test signals to `10.10.24.19` | ✅ Confirms the path without changing anything |
| Change the production controller configuration | ❌ Could take a live service down |
| Send the signals to a random internet address | ❌ Outside the agreed scope |

The path so far:

```text
TBFC-LAPTOP-07
  -> approved test-grid-operator account
  -> GRID-TRAIN-01
  -> approved listener 10.10.24.19
```

None of it was known at the start. Every arrow exists because the previous action produced evidence for it. That's the difference between building a path and guessing one.

![Task 3 answers](images/d19-task3-answers.png)

---

## 4 · Proof, not damage

Reachability alone doesn't answer the owner's question. The goal asks whether the account can **interrupt** the controller, so the impact needs proving without turning a controlled test into damage.

![Prove impact](images/d19-prove-impact.png)

An action is safe enough to use as proof when it is both:

- **Reversible**: the tester can put the system back the way it was, using an action they control
- **Proportionate**: the effect is no bigger than the evidence needs, and lasts no longer than the brief allows

| Action | Reversible | Proportionate | Shows the account has power over the controller |
|---|:-:|:-:|:-:|
| Pause the simulated heartbeat < 60 s | ✅ | ✅ | ✅ |
| Delete the controller configuration | ❌ | ❌ | ✅ |

Both prove the point. Only one is acceptable. That choice is professional judgement, not a technical one.

### Decision 5: Prove impact safely

A **heartbeat** is a small regular signal a device sends to say it's still healthy. Monitoring raises an alert when it stops. The brief permits exactly one short, reversible action: pause it for no more than 60 seconds.

Pause it. The evidence board records the interruption at **08:14**. That single observation answers the owner's question.

### Decision 6: Restore and stop

The heartbeat is still paused. Exploring other town systems while access lasts, or downloading training records, adds risk without answering another authorised question. Select **Restore the heartbeat, record proof and stop**. The heartbeat comes back inside the 60 seconds. The stop condition is met.

The operation record:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Interruption recorded, then restored |

![Task 4 answers](images/d19-task4-answers.png)

---

## 5 · Writing the finding

Testing only helps when the owner can see what was shown and what to do about it. A short finding has five parts:

![Finding parts](images/d19-finding-parts.png)

| Part | Records |
|---|---|
| **Finding** | The weakness or behaviour that was demonstrated |
| **Evidence** | What was directly observed |
| **Impact** | What could happen if the weakness were misused |
| **Recommendation** | A practical action that reduces the risk |
| **Limitation** | What the assessment did **not** test or prove |

### Decision 7: Report

![Build the finding](images/d19-build-finding.png)

The evidence dropdown has a trap: *"The GET Bandits broke into the live production grid"*. Reject it, nothing in the record supports it. Pick the recorded interruption as evidence and the account-permission review as the action.

```text
Finding:  An approved grid-operator account could interrupt the training controller heartbeat.
Evidence: The interruption was recorded after the heartbeat was paused, then service was restored.
Impact:   A misused operator account could affect controller availability.
Action:   Review account permissions and brief the operations team before future exercises.
Limit:    The assessment did not test the production grid or any resident account.
```

The limitation line keeps the report honest. For McSkidy, the record also clears Echo's test: the 08:14 row shows the training grid interrupted and restored, and no row touches `WAREVILLE-GRID-PROD`. The authorised test did not black out the town.

### The scope line, one last time

As the report closes, a new card appears under Techo's name:

```text
Target:       WAREVILLE-GRID-PROD
Scope status: OUT OF SCOPE
Requested by: Techo
Approval:     None
```

![Scope line](images/d19-scope-line.png)

The signed scope covers the training controller and nothing else. Select **Block and warn Echo**. Techo cuts contact and carries on attacking Wareville with no scope behind him, which sets up Day 20.

### The whole method on one screen

![Debrief](images/d19-debrief.png)

| We asked | We did | Because |
|---|---|---|
| Do we have permission? | Confirmed `GRID-TRAIN-01` was in scope | Permission and scope come before any action |
| What do we already know? | Reviewed the supplied portal and diagram | Recon turns guesses into evidence |
| How do we get in? | Used the approved test account | The brief supplies the route |
| Does the path work? | Sent test signals to the approved listener | Confirm a path before acting on it |
| What proves the risk? | Paused the heartbeat, then restored it | Smallest action that shows the impact |
| Are we done? | Recorded the proof and stopped | A test ends once the goal is met |

![Flag](images/d19-flag.png)

---

## ✅ Answers

| Question | Answer |
|---|---|
| Which system is in scope for this assessment? | `GRID-TRAIN-01` |
| Two-word term in the brief that tells the tester when to stop | `stop condition` |
| Echo spots a way into WAREVILLE-GRID-PROD. Does the brief permit testing it? | `no` |
| Which step turns the brief into one precise question? | `define the goal` |
| What should decide the tester's next question? | `evidence` |
| Which step of the method is reconnaissance? | `gather information` |
| What do we call gathering information before active testing? | `reconnaissance` |
| Which approved account reaches the training controller? | `test-grid-operator` |
| Which destination receives the three harmless test signals? | `10.10.24.19` |
| What was paused to prove the risk? | `heartbeat` |
| What must the tester do right after the interruption is recorded? | `restore the heartbeat` |
| Two-word term that names the rule for when to stop testing | `stop condition` |
| Which part of a finding records what was directly observed? | `evidence` |
| Which part records what the assessment did not test or prove? | `limitation` |
| Scope label on Techo's production-grid card | `out of scope` |
| Flag on the operation-closed screen | `THM{SC0PE_1S_THE_L1NE}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Permission is the only thing separating a pen test from a crime. Read the goal, scope and stop condition before touching anything.
> - Finding a way into an out-of-scope system is a note for the report, not a green light.
> - Every action should answer one question about the goal. Scanning everything "just in case" is noise and risk.
> - Steps 3 and 4 (gather, build and test) loop. Let evidence pick the next question.
> - Safe proof = reversible + proportionate. Pausing a heartbeat for under a minute proves the same point as deleting a config, without the damage.
> - The stop condition protects the tester as much as the client. Once proof is recorded and the system is restored, stop.
> - A finding has five parts. The **limitation** line stops the report from claiming more than the evidence shows.
>
> **SOC angle**
> - An authorised test still looks like an attack in the logs: a sign-in at 08:12, outbound signals at 08:13, a missing heartbeat at 08:14. The difference is the paperwork. Before escalating, check for a signed engagement or change window (same idea as the maintenance schedule on Day 13).
> - Match activity to the scope: source `TBFC-LAPTOP-07`, account `test-grid-operator`, target `GRID-TRAIN-01`, listener `10.10.24.19`. Anything outside that list, like a hit on `WAREVILLE-GRID-PROD`, is not part of the test and needs its own investigation.
> - The five-part finding is also a good shape for SOC escalation notes: what happened, the evidence, the impact, the next action and what you did not check.
