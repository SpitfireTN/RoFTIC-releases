# RoFTIC

An AmigaOS TIC and nodelist processor for FTN systems.

**[Download the latest release](../../releases/latest)** — or get it from
Aminet as `comm/fido/RoFTICv3_2c.lha`.

A mailer fetches your mail and files. RoFTIC handles what arrives alongside
them: the `.tic` file-echo announcements, and nodelist distribution.

- Parses TIC files and routes the announced file into a file area, chosen
  by an `AREA` → directory table in the config.
- Detects nodelists, extracts archived ones, verifies them, and installs
  them into your nodelist directory.
- Runs TrapList once, and only when a nodelist actually changed.

Written in C for AmigaOS/m68k. v3.2C is a behavioural port of the earlier
ARexx `roftic.rexx` v3.2, and is far faster on the housekeeping steps
because directory and file work happens in-process rather than forking an
AmigaDOS shell for every operation.

## Scope

RoFTIC is **not tied to any one BBS package**. It copies files into
directories your config names, and never touches a BBS database — after a
run you rescan your file areas exactly as you would otherwise.

It was developed against, and runs daily on, C-Net/5 Amiga Pro, and the
documentation is written from that angle. Every path is a config keyword,
so pointing it at another layout means editing `roftic.cfg` — but no other
BBS has been tested, so treat it as a starting point rather than a drop-in.

## Documentation

You can read these here without downloading:

- [readme.txt](docs/readme.txt) — install and get going
- [manual.txt](docs/manual.txt) — full reference
- [roftic-example.cfg](docs/roftic-example.cfg) — starting configuration

## A companion

[AmiBinkD](https://github.com/SpitfireTN/AmiBinkD) is a native AmigaOS port
of binkd — no ixemul or ixnet, builds for plain 68000 — by the same author.
It moves the mail; RoFTIC files what arrives. Neither requires the other.

## Source

This repository carries the released archive and its documentation. The
source is kept in a separate private repository.

---

Gary "Spitfire" McCulloch — Reign of Fire BBS — https://www.rofbbs.com
