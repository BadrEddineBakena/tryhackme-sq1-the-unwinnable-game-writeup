---
title: "SQ1 The Unwinnable Game: Flag Map (Spoilers) | TryHackMe"
description: "Spoiler map for the TryHackMe Advent of Cyber 2026 Side Quest 1 (Cypher Creek) write-up. The five flag values are intentionally withheld."
---

# Answer key — The Unwinnable Game

!!! warning "Spoilers ahead"
    This page maps the five flags to how they are obtained. The main [walkthrough](index.md) keeps the method separate so readers can follow the story first.

!!! danger "The flag values are intentionally withheld"
    I have **not** published the five `THM{…}` values anywhere in this project. Grab them yourself inside the room — that is the whole point of the side quest. Below is only a map of *which* step yields *which* flag.

| # | Chapter | How it's obtained | Flag value |
|---:|---|---|---|
| 1 | Claim the prize | Forge a signed score from the browser console (`submitScore(...)`) to open `/vault` | `THM{… redacted …}` |
| 2 | First foothold | Command injection in `/vault` → plant an SSH key → `cat user.txt` | `THM{… redacted …}` |
| 3 | The relay left notes to itself | Enumerate `/opt/cypher-stream/` → `cat flag_enum.txt` | `THM{… redacted …}` |
| 4 | The same recipe, every time | Reproduce the deterministic operator password (`keygen.py`) → `su operator` → `cat operator.txt` | `THM{… redacted …}` |
| 5 | Who really runs the relay | Drop a script in the root-run `maintenance/` folder → read `rootFlag` | `THM{… redacted …}` |

## Lab values (also withheld)

These change on every deployment, so they are shown as placeholders throughout the walkthrough:

| Value | Shown as | Why |
|---|---|---|
| Target IP | `<TARGET-IP>` | Reassigned each deploy; it even changed mid-room after a lab restart |
| Operator password | `<OPERATOR-PASSWORD>` | Deterministic — printing it would spoil chapter 4 |

## Quick reference — vulnerability per flag

| Flag | Root cause |
|---:|---|
| 1 | Client-side authorization with a leaked HMAC secret |
| 2 | OS command injection (user input into a shell) |
| 3 | Sensitive data left in an enumerable file |
| 4 | Deterministic secret derived from known inputs |
| 5 | Privilege escalation via a writable, root-executed folder |

---

[Back to the walkthrough](index.md)
