---
uid: 01a19d3c-af37-76e0-a748-fac1b2c7c96d
title: "Awesome CANb IDs"
summary: "CAN bus ID reference and documentation."
type: entity
category: "Related Awesome Lists"
url: "https://github.com/iDoka/awesome-automotive-can-id"
status: active
last_checked: 2026-11-01
created: 2026-10-31
updated: 2026-11-30
depth: brief
depth_note: "brief by design — community CAN ID reference index"
source_list: awesome-automotive-security
source_commit: b7b92a7
list_summary: "CAN bus ID reference and documentation."
sources:
  - url: "https://github.com/iDoka/awesome-automotive-can-id"
    retrieved: 2026-11-01
  - url: "https://github.com/hexsecs/awesome-automotive-security"
    retrieved: 2026-11-01
related:
  - "awesome-canbus"
  - "awesome-connected-things-sec"
  - "awesome-embedded-security"
  - "awesome-ev-charging"
  - "awesome-vehicle-security"
  - "vatican-vetted-authenticated-can-bus"
  - "can-injection"
facets: [can, diagnostics, firmware, ids, learning]
---

CAN bus ID reference and documentation.

A community-collected database of CAN IDs and payload meanings, organised by brand and model — Acura through Volvo, plus common/OBD material — maintained by iDoka. This is the page to check before reverse engineering a car's traffic from scratch: if someone has already decoded your model's frames, they are probably noted here, and the list is CC0, so what you find is free to reuse.

Caveats: it is crowd-sourced and it shows — coverage is deep for popular models and thin elsewhere, entries arrive from many contributors with no central verification, and a listed payload meaning is a lead to confirm on your own bench, not ground truth.

## Status and sources

Status: **active** — last push 2026-08-12; not archived; 1,017 stars; CC0-1.0. Source: https://github.com/iDoka/awesome-automotive-can-id — checked 2026-11-01.

## Related

- [Awesome CANbus](awesome-canbus.md) — the same maintainer's companion list of CAN tools and hardware
- [CAN injection](concepts/can-injection.md) — what decoded IDs and payloads make possible
