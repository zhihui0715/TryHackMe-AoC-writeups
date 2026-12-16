---
event: TryHackMe Advent of Cyber 2026
day: 15
room: Catching the GET Bandits
category: Blue Team
status: done
points:
date: 2026-12-16
tags:
  - ctf/thm-aoc
  - blue-team
  - wireshark
  - pcap
  - network-forensics
  - http
  - basic-auth
---

# Day 15 · Catching the GET Bandits

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 15 · "Blackout" week
> The GET Bandits have cut Wareville's power. Just before the lights went out, McSkidy's SOC saved every packet crossing the network to a file. The job: open that packet capture in Wireshark, find how the Bandits switched off the town, and follow the trail back to where they send their instructions from. No command line, only clicking, filtering and reading.
> VM: Ubuntu desktop in split screen, with `training.pcapng` and `blackout.pcapng` in the `artefacts` folder.

![Room](images/d15-room.png)

### Learning objectives

- Explain what a packet is and what a packet capture contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to the traffic that matters
- Follow a single conversation, including login credentials Wireshark decodes for us
- Spot an attacker's signature repeated across many packets

---

## 1 · Packets, IPs, protocols

Data sent between computers is split into small chunks called **packets**. Each one carries a **source IP** (who sent it), a **destination IP** (who it's for), and a bit of content. A big web page can take hundreds of packets, reassembled at the other end.

That's why a capture is useful evidence: an attacker can't send a command without it showing up as at least one packet.

![Envelope and protocols](images/d15-envelope.png)

| Protocol | Used for |
|---|---|
| **HTTP** | Loading web pages and talking to web control panels |
| **DNS** | Turning a name like `vaulthaxors.thm` into an IP address |
| **TCP** | The connection underneath that carries HTTP reliably end to end |

A **PCAP** (packet capture) is the saved recording of that traffic, in the order it arrived. Nothing summarised, nothing interpreted. The network's CCTV.

![Task 2 answers](images/d15-task2-answers.png)

---

## 2 · Wireshark basics on `training.pcapng`

Wireshark splits the screen into three panes:

- **Packet list** (top): one row per packet. Most of the work happens here.
- **Packet details** (bottom left): every layer of the selected packet, expandable.
- **Packet bytes** (bottom right): the raw hex. Safe to ignore for this room.

![Packet list columns](images/d15-packet-list.png)

| Column | Tells you |
|---|---|
| No. | Position in the capture |
| Time | Seconds since the capture started |
| Source / Destination | IP that sent it / IP it went to |
| Protocol | What it's speaking (HTTP, TCP, DNS) |
| Info | Short summary (`GET /login HTTP/1.1`, `401 UNAUTHORIZED`) |

### Filter out the noise

Type `http` in the display filter bar and press Enter. The bar turns green when the filter is valid. The training file drops from **36 packets to 6**: the TCP handshakes and ACKs are hidden, only the web requests and responses remain. Nothing is deleted, just hidden.

### Follow the stream

Right-click a request → **Follow → HTTP Stream**. Wireshark rebuilds the whole exchange as text. Red = what the client sent, blue = what the server replied.

![Follow HTTP Stream](images/d15-follow-stream.png)

```text
GET / HTTP/1.1
Host: 172.16.99.60
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36

HTTP/1.1 200 OK
Server: Werkzeug/3.1.8 Python/3.12.3
...
<title>welcome</title>
```

### Reading a login out of a header

Some logins don't use a form. They send the password in the `Authorization` header (HTTP **Basic Auth**). Filter:

```text
http.request.uri == "/login"
```

Two requests show up: frame 16 gets `401 UNAUTHORIZED`, frame 28 gets `200 OK`. Open frame 28 → **Hypertext Transfer Protocol** → **Authorization**:

```text
Authorization: Basic dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
    Credentials: townhall:gingerbread
```

![Training credentials](images/d15-training-creds.png)

That jumbled string is **Base64**, which is encoding, not encryption. No key needed. Wireshark decodes it for you, and so does a terminal:

```bash
echo dG93bmhhbGw6Z2luZ2VyYnJlYWQ= | base64 -d
# townhall:gingerbread
```

Same lesson as the Base64 IDs on Day 9: if it's over plain HTTP, anyone on the path can read it.

---

## 3 · The real case: `blackout.pcapng`

197 packets. The `http` filter leaves 32. Reading the Info and Source columns, the traffic falls into three groups:

| Who | Traffic | Verdict |
|---|---|---|
| `10.10.44.20/.21/.23` → `198.51.100.45` | `GET /` → `200 OK`, normal browser User-Agent | Ordinary residents browsing |
| `10.80.106.200` → `10.80.74.54` (Power Grid admin) | `GET /`, `GET /admin`, `POST /admin/blackout` | **The attack** |
| `10.10.44.77` → `203.0.113.66:8080` | `GET /checkin?id=1` ... `id=6`, every few seconds | **Check-ins to the Bandits' server** |

### The attack, step by step

**1. Knock on the admin page (frames 55 → 59).** Follow stream 4:

```text
GET /admin HTTP/1.1
Host: 10.80.74.54
User-Agent: GET-Bandits/1.0

HTTP/1.1 401 UNAUTHORIZED
WWW-Authenticate: Basic realm="Wareville Power Grid Admin"
Authentication required
```

![Admin 401](images/d15-blackout-401.png)

The User-Agent gives them away. A real browser sends `Mozilla/5.0 ...`. This one names itself: **`GET-Bandits/1.0`**.

**2. Log in (frames 67 → 71).** Same request, now with credentials:

```text
GET /admin HTTP/1.1
Authorization: Basic Z3JpZG9wczpibGFjazB1dA==
    Credentials: gridops:black0ut
User-Agent: GET-Bandits/1.0
```

`200 OK`. They're in.

![Blackout credentials](images/d15-blackout-creds.png)

**3. Pull the switch (frames 79 → 83).** `POST /admin/blackout` → `200 OK`. That's the request that cut Wareville's power.

### The trail back

The odd one out is `10.10.44.77`. It isn't talking to the power grid. It's an internal machine calling an outside server, `203.0.113.66` on port `8080`, over and over:

| Frame | Time (s) | Request |
|:-:|:-:|---|
| 91 | 8.11 | `GET /checkin?id=1` |
| 104 | 11.12 | `GET /checkin?id=2` |
| 116 | 15.14 | `GET /checkin?id=3` |
| 128 | 17.15 | `GET /checkin?id=4` |
| 140 | 19.17 | `GET /checkin?id=5` |
| 152 | 23.18 | `GET /checkin?id=6` |

Same `GET-Bandits/1.0` User-Agent, a counter that goes up each time, short JSON replies. Follow stream 12 (`id=6`):

```text
GET /checkin?id=6 HTTP/1.1
Host: 203.0.113.66:8080
User-Agent: GET-Bandits/1.0

HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Content-Type: application/json

{"flag":"THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}","status":"ack"}
```

![Flag](images/d15-flag.png)

`BaseHTTP/0.6 Python` is Python's built-in test web server. Nobody runs a real website on it. Paired with a machine reporting in on a loop, this looks like **beaconing**: a compromised host checking in with the attacker's command server. `203.0.113.66` is where the Bandits are operating from.

---

## ✅ Answers

| Question | Answer |
|---|---|
| What do we call a single "envelope" of data sent across a network? | `packet` |
| What piece of information acts like the "from" and "to" address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? (Four-letter term) | `PCAP` |
| Which display filter shows only web (website) traffic? | `http` |
| In the packet list, which column tells us which computer a packet was sent to? | `Destination` |
| Using Follow HTTP Stream on the training file, what single word appears in the page title? | `welcome` |
| The staff login page rejects one request and accepts the next. What credentials does the accepted request use? | `townhall:gingerbread` |
| What User-Agent is the attacker using on their requests? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials did the attacker use to log into the Wareville Power Grid admin page? | `gridops:black0ut` |
| Following the streams, what flag did you find? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - A PCAP is ground truth. Logs can be edited or missing; packets that crossed the wire are in the file.
> - Filter first, read second. `http` turned 197 packets into 32, and the attacker stood out in seconds.
> - Follow Stream turns scattered packets into one readable conversation. Start there before digging into single frames.
> - HTTP Basic Auth is Base64, not encryption. Over plain HTTP, the password is readable by anyone who captures the traffic.
> - Attackers often leave a fingerprint by accident. A custom User-Agent like `GET-Bandits/1.0` is a free filter: `http.user_agent contains "GET-Bandits"`.
>
> **SOC angle**
> - Useful filters to remember: `ip.addr == x.x.x.x`, `http.request.method == "POST"`, `http.authorization`, `http.response.code == 401`, `http.user_agent contains "..."`.
> - Signs of beaconing: one internal host, one external IP, a regular interval, small requests with a changing ID or counter, odd ports like `8080`. `Statistics → Conversations` and `Statistics → Endpoints` make these jump out on bigger captures.
> - A `401` followed by a `200` from the same source is a successful login. On a critical admin panel from an unknown IP, that's an incident, not an alert.
> - Containment for this case: block `203.0.113.66` at the firewall, isolate `10.10.44.77` for investigation, reset the `gridops` password, and move the Power Grid admin panel behind HTTPS and MFA, off any network the public side can reach.
> - Write-up for a hand-off (Day 13 style): asset `10.80.74.54` (Power Grid admin), observed `gridops` login + `POST /admin/blackout` from `10.80.106.200`, C2 check-ins from `10.10.44.77` to `203.0.113.66:8080`, next action contain both hosts.
