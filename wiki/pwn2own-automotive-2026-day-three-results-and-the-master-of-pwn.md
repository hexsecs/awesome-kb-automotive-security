---
uid: 01a19d3c-afc2-7459-8a46-c6339db38390
title: "Pwn2Own Automotive 2026: Day Three Results and the Master of Pwn"
summary: "Zero Day Initiative, Tokyo 2026. Final results of the contest, where $1,047,000 was awarded for 76 unique zero-days in infotainment systems and EV chargers."
type: entity
category: "Conference Presentations"
url: "https://www.zerodayinitiative.com/blog/2026/1/23/pwn2own-automotive-2026-day-three-results-and-the-master-of-pwn"
status: published
last_checked: 2026-11-01
created: 2026-10-31
updated: 2026-12-14
depth: brief
depth_note: "brief by design — contest results blog, no technical exploit writeups"
source_list: awesome-automotive-security
source_commit: b7b92a7
list_summary: "Zero Day Initiative, Tokyo 2026. Final results of the contest, where $1,047,000 was awarded for 76 unique zero-days in infotainment systems and EV chargers."
sources:
  - url: "https://www.zerodayinitiative.com/blog/2026/1/23/pwn2own-automotive-2026-day-three-results-and-the-master-of-pwn"
    retrieved: 2026-11-01
  - url: "https://github.com/hexsecs/awesome-automotive-security"
    retrieved: 2026-11-01
related:
  - "low-energy-to-high-energy-hacking-nearby-ev-chargers-over-bluetooth"
  - "flipper-zero"
  - "automotive-security-research"
  - "automotive-security-timeline"
  - "wir-wissen-wo-dein-auto-steht"
  - "flipper-arf"
  - "external-attack-surface"
  - "pwn2own-tokyo-2026-alpine-ilx-f511"
  - "pwn2own-tokyo-2026-grizzl-e-smart-40a"
facets: [ev-charging, ivi, attack, research]
---

Zero Day Initiative, Tokyo 2026. Final results of the contest, where $1,047,000 was awarded for 76 unique zero-days in infotainment systems and EV chargers.

This entry is the Zero Day Initiative's official final-results post for Pwn2Own Automotive 2026, held at Automotive World in Tokyo in January 2026 — filed in this section as the contest's primary public record. Across the three days, contestants were awarded $1,047,000 for 76 unique zero-day vulnerabilities against production infotainment systems (Alpine, Kenwood, and Sony head units) and EV chargers (Autel, ChargePoint, Grizzl-E, Alpitronic, Phoenix Contact, and others). The Master of Pwn title went to Fuzzware.io — Tobias Scharnowski, Felix Buchmann, and Kristian Covic — with 28 points and $215,500 in winnings. The day's most quoted result was Juurin Oy's exploit of an Alpitronic HYC50 fast charger via a TOCTOU bug, celebrated by installing a playable Doom on it.

What you get: a results blog post — an entry-by-entry scoreboard of who exploited what, with payouts and points — not technical write-ups. Under Pwn2Own rules the vulnerabilities are reported to the affected vendors through ZDI, and exploit detail appears only later, if at all, in ZDI advisories and follow-on talks. Use this page as the map of which product classes fell at the 2026 contest; pair it with ZDI's day-one and day-two results posts for the complete picture, and with the individual teams' later publications for technique.

## Status and sources

Status: **published** — Zero Day Initiative blog, January 23, 2026. Verified against the results post at [zerodayinitiative.com](https://www.zerodayinitiative.com/blog/2026/1/23/pwn2own-automotive-2026-day-three-results-and-the-master-of-pwn) (the stub's resource), 2026-11-01.

## Related

- [Low Energy to High Energy](low-energy-to-high-energy-hacking-nearby-ev-chargers-over-bluetooth.md) — what a post-Pwn2Own technical talk looks like: the 2024 charger exploits explained by their authors
- [One Modem to Brick Them All](one-modem-to-brick-them-all-exploiting-vulnerabilities-in-the-ev-charging-communication.md) — charger-communication research from the same ecosystem and period
- [The vehicle's external attack surface: remote entry and the telematics pivot](concepts/external-attack-surface.md)
