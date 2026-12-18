# Automotive Security (Awesome KB)

Knowledge base for automotive security, ingested from the curated awesome list hexsecs/awesome-automotive-security, which is maintained and updated daily.
Generated from page frontmatter by tools/ingest.py; do not edit by hand.

## Start here

- [Concept map](wiki/index-concept-map.md) — the concept layer by theme, with reading paths through it.
- [Glossary](wiki/index-glossary.md) — acronyms and standards, linked to the page that explains each one.
- [Needs attention](wiki/index-needs-attention.md) — 29 maintenance-queue entries.

## Categories

- [CAN Bus Analysis](wiki/index-can-bus-analysis.md) — 35 entries
- [Diagnostic Tools](wiki/index-diagnostic-tools.md) — 20 entries
- [Firmware and ECU Reverse Engineering](wiki/index-firmware-and-ecu-reverse-engineering.md) — 8 entries
- [Automotive Ethernet](wiki/index-automotive-ethernet.md) — 6 entries
- [RF and Key Fob Analysis](wiki/index-rf-and-key-fob-analysis.md) — 6 entries
- [Infotainment and IVI](wiki/index-infotainment-and-ivi.md) — 7 entries
- [V2X Security](wiki/index-v2x-security.md) — 7 entries
- [EV Charging Security](wiki/index-ev-charging-security.md) — 13 entries
- [Hardware Interfaces](wiki/index-hardware-interfaces.md) — 10 entries
- [Security Analysis](wiki/index-security-analysis.md) — 6 entries
- [Penetration Testing](wiki/index-penetration-testing.md) — 11 entries
- [Datasets](wiki/index-datasets.md) — 14 entries
- [Research Papers](wiki/index-research-papers.md) — 78 entries
- [Conference Presentations](wiki/index-conference-presentations.md) — 31 entries
- [Books](wiki/index-books.md) — 13 entries
- [Learning Resources](wiki/index-learning-resources.md) — 13 entries
- [Related Awesome Lists](wiki/index-related-awesome-lists.md) — 6 entries

## Concepts

- [Bootloader stages and bootstrap entry](wiki/concepts/bootloader-stages.md) — ECUs boot through layers owned by different parties; the corpus's breaks concentrate at the stage transitions and the weakest stage, not the application.
- [The calibration plane (XCP/A2L)](wiki/concepts/calibration-plane.md) — Beside diagnostics sits a second access plane into production ECUs: XCP's direct memory access and the A2L maps that name everything it can touch.
- [CAN availability and denial of service](wiki/concepts/can-availability.md) — Availability attacks remove or suppress the bus's genuine traffic, below the layer message authentication defends: flooding, bus-off, dominance, silencing.
- [CAN injection](wiki/concepts/can-injection.md) — Attacker taps exposed CAN wiring and impersonates a trusted ECU: classic CAN frames carry no sender authentication, so fake 'key valid' messages are believed.
- [CAN message authentication: the retrofit design space](wiki/concepts/can-message-authentication.md) — Two complete academic designs and the standardised answer, compared on freshness, key scope, frame cost, and evidence — plus the two limits they all share.
- [The EV–EVSE charging trust chain (ISO 15118 / DIN 70121)](wiki/concepts/charging-trust-chain.md) — The vehicle–charger link's trust is a chain — association, transport, contract authorisation — whose links fail independently and are measured failing.
- [DBC as the CAN semantic layer](wiki/concepts/dbc-semantic-layer.md) — A DBC file is the shared contract that turns CAN IDs and bytes into named signals — but it is a human claim about layout, not ground truth.
- [Protocol-aware diagnostic fuzzing](wiki/concepts/diagnostic-fuzzing.md) — Fuzzing reaches the deep diagnostic states only when generation is grammar- and state-aware: sessions and SecurityAccess are the fuzzer's real problem.
- [Diagnostic-service abuse](wiki/concepts/diagnostic-service-abuse.md) — The diagnostic service set is the highest-privilege surface on the vehicle network: what it actuates, how its gates fail, and the one case where they held.
- [DoIP moves diagnostics onto the network](wiki/concepts/doip.md) — DoIP replaces the physical OBD port with a routable endpoint; discovery and routing activation become the new trust boundary.
- [The vehicle's external attack surface: remote entry and the telematics pivot](wiki/concepts/external-attack-surface.md) — Compromise repeatedly begins at a boundary interface and pivots through the unit crossing it: connectivity units are most exposed and most privileged.
- [Firmware acquisition: the read-side channels](wiki/concepts/firmware-acquisition.md) — Before analysis comes acquisition: the channels the corpus documents for getting an ECU's image out — by bus, by bootstrap, by bench, by log, by package.
- [In-vehicle intrusion detection and ECU fingerprinting](wiki/concepts/in-vehicle-intrusion-detection.md) — The bus's defence literature, organised by observable signal: timing, clock skew, voltage, learned models — and split by detecting an anomaly vs attributing it.
- [ISO-TP: the stateful transport under diagnostics](wiki/concepts/iso-tp.md) — ISO 15765-2 reassembles multi-frame diagnostic payloads on CAN; its flow-control state machine is an attacker-controllable resource.
- [IVI runtime privilege and service exposure](wiki/concepts/ivi-runtime-privilege.md) — The head unit's failures that are not on the update path: declared-but-unenforced permissions, unchecked service callers, and designed-in debug surfaces.
- [IVI update-path trust](wiki/concepts/ivi-update-trust.md) — How head-unit update trust anchors fail across six IVI platforms: absent checks, a public test key, a fleet-wide key, CRC-only integrity, patchable verifiers.
- [J1939 transport security](wiki/concepts/j1939.md) — Heavy-vehicle J1939 has its own request and transport semantics; TP.CM/TP.DT state is attackable in ways generic CAN IDS misses.
- [Key-fob relay attacks](wiki/concepts/key-fob-relay-attacks.md) — Two attackers relay a genuine key's radio exchange, so the car sees a valid key 'nearby' — encryption doesn't help, because nothing was forged, only forwarded.
- [LIN as the trusted subordinate bus](wiki/concepts/lin-bus.md) — LIN sits behind gateways on door modules and sensors, so it is treated as trusted — yet its wiring is often the most reachable.
- [Misbehavior detection in V2X](wiki/concepts/misbehavior-detection.md) — Why V2X needs a layer beyond signatures: detecting false content from validly credentialed stations, reporting it, and the authority that decides.
- [OCPP and charging attacks](wiki/concepts/ocpp-charging-attacks.md) — OCPP links chargers to cloud backends; weak transport security, shared identities and duplicate connections enable hijack, fraud and outage attacks.
- [Physical-channel sensor attacks](wiki/concepts/physical-channel-sensor-attacks.md) — Attacks that manufacture the measurement itself — in acoustics, optics, RF, and heat — where no digital interface is touched and the output is faithfully wrong.
- [Rolling-code failure classes](wiki/concepts/rolling-code-failure-classes.md) — Rolling codes move trust from the code's secrecy to the receiver's counter state; the failure classes attack that state: windows, resync, harvesting, blocking.
- [Secure firmware updates (Uptane)](wiki/concepts/secure-firmware-updates.md) — How Uptane secures vehicle software updates: two repositories, per-vehicle signed instructions, and compromise resilience when servers or keys fall.
- [Shared, default, and global secrets: the break-once pattern](wiki/concepts/shared-and-default-secrets.md) — The decisive failure is rarely cipher strength — it is one secret shared by a fleet or a type, or a default nobody changed. Break one, break all.
- [Simulation and test doubles for vehicle networks](wiki/concepts/simulation-and-test-doubles.md) — The corpus's simulation layer, rung by rung — virtual bus, replay, declarative doubles, physical miniatures — and what each rung cannot tell you.
- [SOME/IP and SOME/IP-SD](wiki/concepts/someip.md) — AUTOSAR's service-oriented middleware over IP: how services are offered, found and invoked — and why discovery is the trust root of every SOME/IP conversation.
- [TARA methodology: the ISO/SAE 21434 artefact chain](wiki/concepts/tara-methodology.md) — How an automotive TARA is actually assembled: the ISO/SAE 21434 artefact chain, the layers the KB's tools occupy, and where automation helps and lies.
- [UDS seed/key (SecurityAccess)](wiki/concepts/uds-seed-key.md) — UDS SecurityAccess (0x27) gates privileged diagnostics behind a seed/key exchange; weak seeds, reused secrets and simple algorithms defeat it.
- [V2X credential management](wiki/concepts/v2x-credential-management.md) — How vehicles get pseudonymous credentials: split-knowledge issuance in the ETSI CCMS and US SCMS, so linking a ticket to an identity takes a quorum.

## Facets

Cross-cutting topics — browse a theme across every list section.

- [Attack techniques](wiki/index-facet-attack.md) — 145 pages (entities and concepts). Exploits, fuzzing, injection, spoofing and bypasses.
- [Tools & libraries](wiki/index-facet-tools.md) — 143 pages (entities and concepts). Software, toolkits and libraries you can run.
- [CAN](wiki/index-facet-can.md) — 119 pages (entities and concepts). Controller Area Network, CAN FD, CAN XL and SocketCAN.
- [Research](wiki/index-facet-research.md) — 91 pages (entities and concepts). Papers, surveys and conference presentations.
- [Firmware & updates](wiki/index-facet-firmware.md) — 68 pages (entities and concepts). Firmware acquisition, bootloaders, flashing and OTA updates.
- [Diagnostics](wiki/index-facet-diagnostics.md) — 57 pages (entities and concepts). UDS, OBD, KWP, SecurityAccess and diagnostic services.
- [Standards & specs](wiki/index-facet-standards.md) — 48 pages (entities and concepts). ISO, SAE, AUTOSAR, UNECE and published specifications.
- [Authentication & keys](wiki/index-facet-authentication.md) — 38 pages (entities and concepts). Message authentication, SecOC, key management and shared secrets.
- [EV charging](wiki/index-facet-ev-charging.md) — 33 pages (entities and concepts). EVSE, ISO 15118, OCPP, V2G, CCS and PLC.
- [Simulation](wiki/index-facet-simulation.md) — 29 pages (entities and concepts). Virtual buses, replay, SIL/HIL and physical miniatures.
- [Learning](wiki/index-facet-learning.md) — 28 pages (entities and concepts). Books, guides, courses and meta-lists.
- [RF & keys](wiki/index-facet-rf-keys.md) — 27 pages (entities and concepts). Key fobs, RKE/PKE, rolling codes, TPMS and radio tooling.
- [Sensors & perception](wiki/index-facet-sensors.md) — 27 pages (entities and concepts). LiDAR, camera, radar, GNSS and physical-channel attacks.
- [Automotive Ethernet](wiki/index-facet-ethernet.md) — 24 pages (entities and concepts). 100/1000BASE-T1, MACsec and in-vehicle IP networking.
- [Intrusion detection](wiki/index-facet-ids.md) — 23 pages (entities and concepts). IDS, ECU fingerprinting and anomaly attribution.
- [TARA](wiki/index-facet-tara.md) — 22 pages (entities and concepts). Threat analysis and risk assessment, ISO/SAE 21434.
- [IVI](wiki/index-facet-ivi.md) — 18 pages (entities and concepts). Infotainment and head-unit runtime and update trust.
- [Defense & architecture](wiki/index-facet-defense.md) — 16 pages (entities and concepts). Mitigations, secure design, segmentation and standards compliance.
- [V2X](wiki/index-facet-v2x.md) — 16 pages (entities and concepts). Vehicle-to-everything, pseudonym credentials and misbehaviour reporting.
- [DoIP](wiki/index-facet-doip.md) — 14 pages (entities and concepts). Diagnostics over IP and its discovery/routing boundary.
- [Datasets](wiki/index-facet-datasets.md) — 12 pages (entities and concepts). Captures, benchmarks and labelled datasets.
- [Hardware](wiki/index-facet-hardware.md) — 11 pages (entities and concepts). Debug ports, boards, adapters and bench interfaces.
- [LIN](wiki/index-facet-lin.md) — 10 pages (entities and concepts). The subordinate LIN bus behind gateways.
- [XCP / A2L](wiki/index-facet-xcp.md) — 10 pages (entities and concepts). Measurement and calibration, XCP and A2L description files.
- [SOME/IP](wiki/index-facet-someip.md) — 9 pages (entities and concepts). AUTOSAR service-oriented middleware and service discovery.
- [ISO-TP](wiki/index-facet-iso-tp.md) — 8 pages (entities and concepts). ISO 15765-2 transport, segmentation and flow control.
- [J1939](wiki/index-facet-j1939.md) — 8 pages (entities and concepts). Heavy-vehicle J1939 request and transport semantics.
