---
event: TryHackMe Advent of Cyber 2026
day: 17
room: Digital Forensics
category: Blue Team
status: done
points:
date: 2026-12-18
tags:
  - ctf/thm-aoc
  - blue-team
  - digital-forensics
  - magic-bytes
  - hexedit
  - exiftool
  - binwalk
  - steganography
---

# Day 17 · Digital Forensics

> [!info] Challenge
> **TryHackMe Advent of Cyber 2026** · Day 17
> The GET Bandits cut Wareville's power. McSkidy recovered one file they left on a power grid machine, `grid_dump`, but it won't open. The job: repair the file, read what it remembers about itself (when and where it was made), and pull out anything hidden inside it.
> VM in split screen, no AttackBox. Everything runs from the terminal on the VM Desktop.

![Room](images/d17-room.png)

### Learning objectives

- Understand how a computer really identifies a file, and why a file can look "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Find and extract data hidden inside a file

---

## 1 · Bringing the evidence back to life (magic bytes)

A file name and extension (`.jpg`) are only labels. Tools like `file` decide what a file is by reading its first few bytes, the **magic bytes** (file signature).

![Magic bytes table](images/d17-magic-table.png)

| File type | Magic bytes (hex) | Readable marker |
|---|---|---|
| JPEG image | `FF D8 FF` | `JFIF` / `Exif` |
| PNG image | `89 50 4E 47` | `PNG` |
| PDF document | `25 50 44 46` | `%PDF` |
| ZIP archive | `50 4B 03 04` | `PK` |

Damage those first bytes and every program refuses to open the file, even though the real data is still intact. Two ways to work out what it really is:

1. **Part of the signature survived:** match the surviving bytes to the table.
2. **The whole signature was wiped:** use the readable text on the right side of `xxd` (`JFIF`, `%PDF`) and restore the **full** signature.

### Identify the evidence

```bash
cd Desktop
file grid_dump
xxd grid_dump | head -2
```

```text
grid_dump: data
00000000: 0000 00e0 0010 4a46 4946 0001 0100 0000  ......JFIF......
00000010: 0000 0000 ffe1 0136 4578 6966 0000 4d4d  .......6Exif..MM
```

![file and xxd](images/d17-file-xxd.png)

`data` = "I don't know what this is". The first three bytes are `00 00 00`, so the whole signature is gone. The right side still says `JFIF` and `Exif`, which means JPEG, so the start must be `FF D8 FF`.

(The 4th byte `E0` survived. `FF D8 FF E0` is the classic JFIF JPEG header, so the fix lines up.)

### Repair with hexedit

```bash
hexedit grid_dump
```

The cursor starts on byte 0. Type `FF`, `D8`, `FF` over the first three `00`s, then **Ctrl + X** and **Y** to save.

![hexedit](images/d17-hexedit.png)

```text
grid_dump: JPEG image data, JFIF standard 1.01, ... Exif Standard: [TIFF image data, big-endian, direntries=6, ... GPS-Data], baseline, precision 8, 1200x924, components 3
```

![Repaired](images/d17-file-repaired.png)

Opening the image shows a power plant with **OPERATION-BLACKOUT** written in red at the bottom. The bandits labelled their own evidence.

![Task 2 answers](images/d17-task2-answers.png)

> [!warning] Small mistake
> I first ran `hexedit suspect_file` (the example's file name), which gave `hexedit: suspect_file: Not a file.` The evidence is called `grid_dump`.

---

## 2 · What the file remembers (EXIF metadata)

Cameras and phones write **metadata** (data about data) into every photo, in a standard called **EXIF**: capture time, device, and often GPS location. Attackers forget it's there. Day 5 used the same tool on documents.

![Metadata intro](images/d17-metadata-intro.png)

Running `exiftool grid_dump` prints a long list, so ask only for the fields that matter:

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

```text
Date/Time Original              : 2026:12:15 03:47:22
GPS Position                    : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W
```

![exiftool](images/d17-exiftool.png)

Map sites don't accept degrees/minutes/seconds, so ask for decimals:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

```text
GPS Position                    : 51.507400 N, 0.127800 W
```

![Decimal](images/d17-exiftool-decimal.png)

Write it as `latitude, longitude` and put a **minus** on West or South values: `51.507400, -0.127800`. Google Maps drops the pin at **Trafalgar Square, London**.

![Map](images/d17-map.png)

![Task 3 answers](images/d17-task3-answers.png)

---

## 3 · The bandits' hidden stash (strings, binwalk, unzip)

Every file is just a stream of bytes, so a note or a whole second file can be tucked inside a photo.

### strings: readable text in raw bytes

```bash
strings grid_dump
```

Mostly junk, but near the end:

```text
orders.txt
...
orders.txt
GETBandits note: vault key is bl4ck0ut
```

Two clues: a password (`bl4ck0ut`), and a file name (`orders.txt`) inside a photo. A normal photo never contains another file's name.

### binwalk: find files buried inside

```bash
binwalk grid_dump
```

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
30            0x1E            TIFF image data, big-endian, offset of first image directory: 8
600587        0x92A0B         Zip archive data, encrypted at least v2.0 to extract, compressed size: 86, uncompressed size: 75, name: orders.txt
600837        0x92B05         End of Zip archive, footer length: 22
```

![binwalk](images/d17-binwalk.png)

| Line | Meaning |
|---|---|
| JPEG at 0 | The photo itself |
| TIFF at 0x1E | The photo's own EXIF metadata. Normal, not hidden |
| **Zip at 600587** | A ZIP archive glued on after the image, **encrypted**, holding `orders.txt` |
| End of Zip | Where the hidden archive stops |

The hidden file type is **ZIP**, not TXT. `orders.txt` is only what's inside it.

(I mistyped the command twice as `inwalk` and `ginwalk` first. Ubuntu suggests the right package name, which helps.)

### unzip: open the archive with the key

`unzip` reads a ZIP from its end, so it works straight on the image. It's encrypted, so pass the password from `strings`:

```bash
unzip -P bl4ck0ut grid_dump
cat orders.txt
```

```text
warning [grid_dump]:  600587 extra bytes at beginning or within zipfile
  (attempting to process anyway)
  inflating: orders.txt

GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```

The "extra bytes" warning is the image data sitting in front of the archive. Expected.

![Task 4 answers](images/d17-task4-answers.png)

---

## ✅ Answers

| Question | Answer |
|---|---|
| What does `file` report the evidence as before repair? | `data` |
| What type of file is the evidence? | `JPEG` |
| Full magic byte signature restored | `FF D8 FF` |
| What did the bandits name this operation? | `OPERATION-BLACKOUT` |
| Original date and time the `grid_dump` photo was taken | `2026:12:15 03:47:22` |
| Which city do the GPS coordinates point to? | `London` |
| Password hidden inside the file | `bl4ck0ut` |
| File type hidden inside the image (binwalk) | `ZIP` |
| IP address of the GET Bandits' control server | `10.10.13.37` |
| What must be disabled to restore the power? | `grid lockout` |

---

## 💡 Lessons

> [!tip]- Click to expand
> - Never trust a file name or extension. `file` and `xxd | head` tell you what it really is.
> - If the whole signature is wiped, the readable marker on the right of `xxd` (`JFIF`, `%PDF`, `PK`) still gives the type away. Restore the full signature, not just one byte.
> - Order that worked: `file` → `xxd` → `hexedit` fix → `exiftool` → `strings` → `binwalk` → `unzip`.
> - `exiftool -c "%.6f"` gives map-ready decimals. Add the minus for W and S yourself, or the pin lands on the wrong side of the world.
> - In `binwalk` output, TIFF right after a JPEG is normal EXIF. Anything after the image ends (ZIP, another JPEG, an ELF) is the real find.
> - A locked archive means the password is usually close by. Here it was in plain text in the same file.
>
> **SOC angle**
> - IOCs from this file: C2 `10.10.13.37`, operation name `OPERATION-BLACKOUT`, archive password `bl4ck0ut`, file name `orders.txt`. Next step would be searching firewall and proxy logs for any host talking to `10.10.13.37` (Day 15 style beaconing).
> - Hashing evidence before and after changes (`sha256sum grid_dump`) keeps the chain of custody clean. In a real case you'd repair a copy, never the original.
> - Data hidden after the end of an image is a common way to sneak files past filters, because most viewers stop reading at the image's end marker (`FF D9`). Mail and web gateways that scan for appended archives catch it.
> - Photo metadata leaks location and time. Strip EXIF before posting images publicly (`exiftool -all= photo.jpg`).
