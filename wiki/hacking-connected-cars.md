---
uid: "01a19d3c-af9b-7524-9a21-83745e2c0918"
title: "Hacking Connected Cars"
summary: "Alissa Knight, Wiley 2020. Tactics, techniques, and procedures for penetration testing, threat modelling, and risk assessment of telematics control units…"
type: entity
category: "Books"
url: "https://books.google.com/books?id=Rd7SDwAAQBAJ"
status: "published"
last_checked: "2026-11-01"
created: "2026-10-31"
updated: 2026-11-30
depth: "brief"
source_list: "awesome-automotive-security"
source_commit: "50fabd4"
list_summary: "Alissa Knight, Wiley 2020. Tactics, techniques, and procedures for penetration testing, threat modelling, and risk assessment of telematics control units and infotainment systems."
depth_note: "brief by design — book, no open primary text"
related:
  - "automotive-threat-analysis-and-risk-assessment-in-practice"
  - "automotive-threat-matrix"
  - "building-secure-cars"
  - "automating-function-level-tara-for-automotive-full-lifecycle-security"
  - "autotara"
  - "the-car-hacker-s-handbook"
  - "external-attack-surface"
  - "tara-methodology"
sources:
  - url: "https://www.wiley.com/en-us/-p-9781119491804"
    retrieved: 2026-11-01
  - url: "https://github.com/hexsecs/awesome-automotive-security"
    retrieved: 2026-11-01
facets: [can, ethernet, v2x, ivi, tara, attack, learning]
---

Alissa Knight, Wiley 2020. Tactics, techniques, and procedures for penetration testing, threat modelling, and risk assessment of telematics control units and infotainment systems.

A field manual (subtitle: *Tactics, Techniques, and Procedures*) codifying the author's decade of penetration-testing connected cars for OEMs. Part I walks the engagement lifecycle — pre-engagement and lab setup, intelligence gathering, threat modeling (STRIDE, VAST, PASTA), vulnerability analysis, exploitation (including rogue cellular base stations and hunting the TCU), and post-exploitation — aimed mainly at telematics control units and infotainment/head units. Part II covers risk management: risk-assessment frameworks (HEAVENS, EVITA), PKI in automotive/VANETs, and reporting, with downloadable scope and rules-of-engagement templates from the companion site.

For penetration testers, red teamers, and risk assessors. Caveats the author states herself: this is not a deep treatment of in-vehicle networking or CAN fundamentals (see the Car Hacker's Handbook and Voss for those), and the wireless/cellular techniques reflect the TCU landscape of 2020. 272 pages.

## Status and sources

Status: **published** — Alissa Knight, Wiley, March 2020. ISBN 978-1-119-49180-4. Publisher's page: https://www.wiley.com/en-us/-p-9781119491804 (checked 2026-11-01; see UNVERIFIED register for a fetch caveat).

## Related

- [The Car Hacker's Handbook](the-car-hacker-s-handbook.md) — the hands-on in-vehicle counterpart this book points readers to
- [Offensive Automotive Cybersecurity](offensive-automotive-cybersecurity.md) — the newer, broader offensive handbook

## Connections

- [External attack surface](concepts/external-attack-surface.md) — the book's TCU hunting and rogue cellular base-station material concerns entry through vehicle connectivity units.
- [TARA methodology](concepts/tara-methodology.md) — the artefact chain puts the book's threat modelling and risk-assessment frameworks in the context of modern automotive risk analysis.
