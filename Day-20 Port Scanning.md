---
event: TryHackMe Advent of Cyber 2026
day: 20
room: Port Scanning
category: Red Team
status: done
points:
date: 2026-12-22
tags:
  - ctf/thm-aoc
  - red-team
  - nmap
  - netcat
  - port-scanning
  - banner-grabbing
  - udp
  - port-knocking
  - reconnaissance
---

# Day 20 · Port Scanning

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 20
> Week 3, and Wareville is dark. Techo has seized the town's power grid control server and locked down access. Somewhere on that server is a control channel, a hidden port the Bandits use to keep their grip on the grid. McSkidy runs the recon: map every open door, read what each service gives away, and find the way back in.
> Two machines: the target `10.48.130.222` and the AttackBox `10.48.161.77`.

![Room](images/d20-room.png)

### Learning objectives

- Run a default and a full TCP scan with Nmap and read the results
- Tell `open`, `closed` and `filtered` ports apart
- Pull version strings and banners from services
- Scan UDP and understand why it behaves differently
- Use port knocking to open a filtered port

---

## 1 · The default TCP scan

**Port scanning** finds out which doors on a machine are open and what is listening behind each one. Nmap sends packets to each port and reads the reply:

| State | Meaning |
|---|---|
| `open` | A service answered. Someone is home |
| `closed` | The host answered, but nothing listens there (TCP reset) |
| `filtered` | No useful reply. A firewall is dropping the packets |

```bash
nmap 10.48.130.222
```

By default Nmap only scans the **1000 most common TCP ports**.

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy
```

![Default scan](images/d20-default-scan.png)

Four open ports. The `SERVICE` column is only Nmap's guess from the port number. Port 3000 is not really PPP.

---

## 2 · The full TCP scan

The other 64,535 ports are never touched by the default scan. `-p-` scans all 65,535:

```bash
nmap -p- 10.48.130.222
```

```text
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
1225/tcp filtered slinkysearch
3000/tcp open     ppp
8080/tcp open     http-proxy
```

![Full scan](images/d20-full-scan.png)

A new port shows up: **1225/tcp filtered**. It exists, but a firewall rule is hiding it. That's the control channel. (`slinkysearch` is just the name in Nmap's services file for 1225, and has nothing to do with what's running there.)

---

## 3 · The Power Grid dashboard (port 80)

Open `http://10.48.130.222` in the browser, or `curl` it.

![Dashboard](images/d20-dashboard.png)

All three sectors are offline, the grid relay node is in maintenance mode, and the control channel is restricted. Nothing useful on the visible page, so check the source (**right-click → View Page Source**):

```html
<p class="tamper">// SYSTEM SEIZED BY THE GET BANDITS // lights out, Wareville //</p>
<!-- grid relay still broadcasting on UDP 40311, kill it later -->
```

![View source](images/d20-view-source.png)

A developer comment the Bandits forgot to remove points to **UDP 40311**. Browsers never display HTML comments, but anyone can read them in the source.

---

## 4 · Version detection on 8080

`-sV` sends probes to a port and matches the replies against known software:

```bash
nmap -sV -p 8080 10.48.130.222
```

```text
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
```

![Version scan](images/d20-version-scan.png)

This scan took a few minutes on my AttackBox, so let it run. The version number matters: the next step for a pen tester is to look up CVEs for `GridManager 1.6.1`. For defenders, an outdated version tells you what to patch first.

---

## 5 · Banner grabbing on 3000

Banner grabbing skips Nmap's probes. You connect straight to the port and read whatever the service sends first.

```bash
nc 10.48.130.222 3000
```

```text
+--------------------------------------------------+
|                 Techo-Relay v3.1                 |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |
|  FLAG: THM{b4nd1t_c0mms_l3ak3d}                  |
+--------------------------------------------------+
```

![Port 3000 banner](images/d20-port3000-banner.png)

The service leaks data the moment you connect. Ctrl + C closes the connection.

---

## 6 · UDP scanning the relay beacon (40311)

UDP has no handshake. When you send to a TCP port, you always get a SYN-ACK or a reset back. With UDP:

| Reply | Nmap reports |
|---|---|
| A UDP response | `open` |
| ICMP "port unreachable" | `closed` |
| Nothing at all | `open\|filtered` (can't tell) |

That's why UDP scans are slow and unreliable, and why the default scan skips UDP entirely. Scan the one port the comment named:

```bash
nmap -sU -p 40311 10.48.130.222
```

The Grid Relay Beacon on UDP 40311 broadcasts the **port-knock sequence**: `24, 12, 2026` (Christmas Eve 2026).

---

## 7 · Port knocking

**Port knocking** hides a port behind a firewall rule. A daemon watches for connection attempts to a set of closed ports in a set order. When it sees the right sequence from one IP, it opens the hidden port for that IP only.

```bash
nmap -Pn -n -p 24 10.48.130.222 && nmap -Pn -n -p 12 10.48.130.222 && nmap -Pn -n -p 2026 10.48.130.222
```

| Part | Why |
|---|---|
| `&&` | Runs each scan strictly after the previous one, so the knocks arrive in order |
| `-Pn` | Skips host discovery (no ping first) |
| `-n` | Skips DNS resolution |

`-Pn` and `-n` make each scan finish almost instantly. The daemon expects the full sequence within a short window, so a slow DNS lookup can make the knock time out.

![Knock](images/d20-knock.png)

All three ports report `closed`. That's expected: the knock is the attempt itself, not a reply.

---

## 8 · Through the door (1225)

```bash
nmap -p 1225 10.48.130.222
```

```text
PORT     STATE SERVICE
1225/tcp open  slinkysearch
```

`filtered` became `open`. Connect:

```bash
nc 10.48.130.222 1225
```

```text
|   *** TECHO'S RELAY UNLOCKED - ACCESS OK ***     |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |
|   FLAG: THM{f0und_th3_w4y_1n}                    |
|                                                  |
|   Next stop: take back the grid.                 |
|         -- keep going, McSkidy                   |
```

![Port 1225](images/d20-port1225.png)

> [!warning] Copying the flag
> My first paste grabbed part of the `FLAG:` label and came out as `FLA{G:THM_{f0_und_th}`. Select only from `THM` to `}`, or type it. `f0und` uses a zero, `th3` a three, `w4y` a four, `1n` a one.

![Final answers](images/d20-final-answers.png)

---

## ✅ Answers

| Question | Answer |
|---|---|
| How many TCP ports were open on the initial nmap scan? | `4` |
| What version string does the service on port 8080 report? | `1.6.1` |
| What flag does the Techo-relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
| What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | `24,12,2026` |
| Which TCP port opens after a successful knock? | `1225` |
| What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - The default scan covers only 1000 TCP ports. Run `-p-` before deciding a box has nothing else, because services hide on unusual ports.
> - `filtered` doesn't mean empty. Something is there behind a firewall, and it's often the most interesting port.
> - Nmap's `SERVICE` column is a guess from the port number. Use `-sV` or banner grabbing to learn what's really running.
> - Always read the page source. HTML comments are invisible in the browser and readable by everyone.
> - UDP has no handshake, so silence gives `open|filtered`. Scan specific UDP ports you have a reason to check.
> - Port knocking is obscurity, not security. Anyone who sees the sequence (in a broadcast, a log or a sniffed capture) gets in.
>
> **SOC angle**
> - A full `-p-` scan from one IP shows up as tens of thousands of connection attempts in seconds, most ending in a reset. Firewall and IDS logs flag this as a port scan.
> - Three quick connections to ports 24, 12 and 2026, then a new connection to 1225 from the same IP, is a knock pattern. If the knock daemon logs who opened the port, check that IP everywhere else.
> - Services that print secrets in their banner (port 3000) leak to anyone who connects. Banners should show as little as possible.
> - An outdated version string (`GridManager/1.6.1`) goes straight into vulnerability management: check CVEs and patch.
> - The leftover HTML comment is a code review and deployment problem. Strip comments from production pages.
