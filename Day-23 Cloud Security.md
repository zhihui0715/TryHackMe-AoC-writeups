---
event: TryHackMe Advent of Cyber 2026
day: 23
room: Cloud Security
category: Cloud Security
status: done
points:
date: 2026-12-24
tags:
  - ctf/thm-aoc
  - cloud-security
  - aws
  - iam
  - privilege-escalation
  - s3
  - lambda
  - sts-assumerole
  - enumeration
---

# Day 23 · Cloud Security

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 23 · Cloud Security
> Echo and McSkidy track Techo to the Power Plant, but the controls live in an AWS account and Techo has locked everyone out. The team's own IAM users have no permissions left. The only way in is an old temporary account McSkidy kept. The job: enumerate what that account can reach, assume a role, read a vault, and run the Lambda that unlocks the plant.
> No AttackBox, no VM. Everything happens in the AWS Console, region `us-east-1`.

![Room](images/d23-room.png)

> [!note] Room title
> I used "Cloud Security" as a placeholder. Check the exact room name at the top of the Day 23 page and rename this file and heading to match.

### Learning objectives

- Enumerate IAM users, policies and roles from the AWS Console
- Understand IAM role assumption (Switch Role / `sts:AssumeRole`) and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function

---

## 1 · The locked-out account

Login came straight from the Credentials tab: an account ID, an IAM username that is just the account number, and a password, into `us-east-1`.

In IAM → Users there are six users.

![IAM users list](images/d23-iam-users.png)

Three are plain account numbers (`000000000000`, `11111111111`, `314807448321`), plus `echo`, `mcskidy` and `techo`. The numbered ones are the team's own accounts. McSkidy says it out loud: those accounts have no policy attached and no group assigned, so they are locked out.

> **How many IAM users are there in total in this account?** → `6`

![Six users](images/d23-task2-answer.png)

The one account with anything left is the temp user you logged in as. Open it, go to the Permissions tab, and expand its attached `TempUserPolicy`.

![TempUserPolicy sts:AssumeRole](images/d23-temp-policy.png)

Two statements matter. One lets the temp user inspect a role (`iam:GetRole`, `iam:ListRolePolicies`, `iam:GetRolePolicy`), and one lets it assume that role (`sts:AssumeRole`). Both are scoped to a single role: **PowerPlantAuditRole**.

> [!tip] One real permission is enough
> A locked-out account is not always a dead end. One leftover `sts:AssumeRole` lets you become a different identity that still has real access.

---

## 2 · Inspecting the first role

Before assuming it, read what PowerPlantAuditRole can do. The temp policy's inspect permissions let you do exactly that from IAM → Roles → PowerPlantAuditRole.

Its permissions policy grants S3 read: `s3:ListAllMyBuckets` and `s3:GetBucketLocation` on everything, plus `s3:ListBucket` and `s3:GetObject` on one specific bucket.

![First role permissions and answer](images/d23-task3-answer.png)

The Trust relationships tab shows who may assume it. The trusted principal is the temp user you are logged in as, which is why the switch will work. A role has two halves: the permissions policy (what it can do) and the trust policy (who can become it). You need both to line up.

![PowerPlantAuditRole trust policy](images/d23-audit-trust.png)

> **What is the name of the first role you found?** → `PowerPlantAuditRole`

---

## 3 · Switching into the role

Switch Role is the console version of `sts:AssumeRole`. It swaps your active permissions for the role's until you switch back. Open the account menu (top right) and choose Switch Role.

![Switch Role form](images/d23-switch-right-account.png)

Fill in the account ID where the role lives, which is your own account here, and the role name `PowerPlantAuditRole`.

> [!warning] "Invalid information in one or more fields"
> Put in a different account's ID and the form just rejects it with no useful detail. The role sits in your own account, so use your own account ID. I burned a couple of tries on the wrong number before getting this.

After the switch, the console banner shows the role name and colour. You now hold its S3 permissions.

---

## 4 · Into the vault

Search for S3. There is one bucket, `wareville-powerplant-vault-<ACCOUNT_ID>`.

![Vault bucket objects](images/d23-bucket.png)

S3 stores files as objects inside buckets. If a role's permissions allow it, you can browse a bucket like a folder and read any object. Inside are a few text files. `password.txt` holds an access code, and `ops-access.txt` points at a second role.

Reading them (Download in the console, or `aws s3 cp s3://.../password.txt -` in CloudShell):

![Reading the vault files](images/d23-vault-files.png)

- `password.txt` → `TechoWasHere99`
- `ops-access.txt` → "Ops role for PowerPlant systems: **PowerPlantOpsRole**. Assume it if you actually need to touch the controls."

> **What is the access code you found inside the vault?** → `TechoWasHere99`
> **What is the name of the second role, the one found in the vault file?** → `PowerPlantOpsRole`

![Vault answers](images/d23-task4-answers.png)

This is a role chain. The temp user can only assume PowerPlantAuditRole; that role can only read the vault; the vault hands over the password and the name of PowerPlantOpsRole, which is the role that can actually touch the controls. Each hop gives you exactly what you need to reach the next.

---

## 5 · Becoming Ops

Switch role again, this time into `PowerPlantOpsRole`, using the name from the vault file. Look at its policy the same way you looked at the first one.

![PowerPlantOpsAccess permissions](images/d23-ops-permissions.png)

`PowerPlantOpsAccess` grants `lambda:ListFunctions` everywhere, plus `lambda:GetFunction`, `lambda:GetFunctionConfiguration` and `lambda:InvokeFunction` on one lab function. So this role can read and run a Lambda, and the Lambda is what drives the plant controls.

---

## 6 · Running the control function

Search for Lambda and open the `PowerPlantUnlock` function. The code reads a `password` from the event and checks it against an `EXPECTED_PASSWORD` value configured on the function. If they match, every component unlocks.

![PowerPlantUnlock function](images/d23-lambda-code.png)

On the Test tab, create a test event. First invoke it with an empty event, clearing the values between the curly brackets so the body is just `{}`:

![Access denied on empty event](images/d23-access-denied.png)

```
"status": "ACCESS DENIED",
"message": "Invalid or missing access code. PowerPlant systems remain locked."
```

Every component shows `[ ] ... LOCKED`. This is the "before" result, and it confirms the function is really gated on the password.

Now the real test event, using the code from the vault:

```json
{
  "password": "TechoWasHere99"
}
```

Save, then Invoke:

![Access granted and flag](images/d23-flag.png)

```
"status": "ACCESS GRANTED",
"components": [
  "[X] Reactor Core - UNLOCKED",
  "[X] Cooling System - UNLOCKED",
  "[X] Turbine Control - UNLOCKED",
  "[X] Main Gate - UNLOCKED",
  "[X] Security Doors - UNLOCKED"
],
"flag": "THM{th3_f1n4l_sh0wd0wn}"
```

Reactor Core, Cooling System, Turbine Control, Main Gate and Security Doors all unlock, and the function returns the flag. The plant is back.

> **What is the flag returned once the Power Plant is unlocked?** → `THM{th3_f1n4l_sh0wd0wn}`

---

## ✅ Answers

| Task | Question | Answer |
|---|---|---|
| 2 | How many IAM users are there in total in this account? | `6` |
| 3 | What is the name of the first role you found? | `PowerPlantAuditRole` |
| 4 | What is the access code you found inside the vault? | `TechoWasHere99` |
| 4 | What is the name of the second role, the one found in the vault file? | `PowerPlantOpsRole` |
| 5 | What is the flag returned once the Power Plant is unlocked? | `THM{th3_f1n4l_sh0wd0wn}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Cloud attacks start with enumeration. Before touching anything, the attacker reads users, policies and roles to see what the current identity can reach.
> - "Locked out" is not the same as "no access." One leftover `sts:AssumeRole` on a dead-looking temp account was the whole way in.
> - Role chaining: temp user → audit role (read) → ops role (act). Each role is narrow on its own, but strung together they reach the controls. Attackers love a chain of small, reasonable-looking grants.
> - Secrets in S3 are a classic misconfiguration. A plaintext `password.txt` that any read role can pull belongs in Secrets Manager or SSM Parameter Store with tight, separate access, not sitting in a bucket.
> - Switch Role needs the account where the role actually lives. Wrong account ID just gives "Invalid information in one or more fields."
> - A role has two gates: its permissions policy (what it can do) and its trust policy (who can assume it). A privilege path only exists when both line up for you.
>
> **SOC angle**
> - CloudTrail is the record of all of this. The `AssumeRole`, `GetObject` and `InvokeFunction` calls each leave an event with the identity, time and source.
> - Alert on `sts:AssumeRole` into privileged roles from unusual principals, especially old or "temp" users that should be dormant.
> - Alert on `s3:GetObject` against a sensitive bucket (a secrets or "vault" bucket) from a role that does not normally read it.
> - Alert on `lambda:InvokeFunction` on a control or production function outside its normal automation, and on a chain of AssumeRole calls in quick succession (user → role A → role B).
> - Least privilege is the fix: the audit role should not be able to read the ops password, and the ops role should not be assumable off a chain that starts at a leftover temp user.
