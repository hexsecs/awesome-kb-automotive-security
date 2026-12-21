# Log

Append-only activity log for this KB (OpenShelf convention).

## [2026-10-31] init | KB created, bulk ingest of the source list

Created the KB and ingested hexsecs/awesome-automotive-security@b7b92a7:
228 entity stubs plus generated indexes, under a home-grown pilot spec.

## [2026-10-31] ingest | Retrofit to OpenShelf v0.1

Converged the pilot onto the OpenShelf standard (hexsecs/openkb): kb.yaml
manifest, wiki/ layout, OpenShelf page frontmatter (summary ≤160, verbatim
list text in body + list_summary), generated index.md + per-category
sub-indexes, AGENTS.md maintainer schema. Removed the parallel inventions
(sources.yaml, index.json, llms.txt, SPEC.md-as-format) — the format lives
in OpenShelf; local rules live in AGENTS.md. Verified with openshelf lint.

## [2026-10-31] deepen | CAN Bus Analysis depth slice + four concept pages

Deepened all 28 CAN Bus Analysis entity pages from stub to full (what it
is / how it works / where it fits / limits, `related` links, primary
sources checked 2026-10-31). Status calls from that check: CANalyse and
Kayak are `archived` (their repositories are archived); CANter stays
`unknown` (paper proof-of-concept, no released artefact). Added four
concept pages under `wiki/concepts/`: CAN injection, UDS seed/key
(SecurityAccess), key-fob relay attacks, and OCPP/charging attacks —
defensive, architecture-level synthesis cross-linked to the entity and
paper pages. Ingester updated to preserve unmanaged frontmatter and full
bodies across syncs and to list concept pages in the L1 index; verified
idempotent (0 created / 0 updated / 0 tombstoned) and `openshelf lint
--strict` clean. Landed by PR per the depth rule in AGENTS.md.

## [2026-10-31] deepen | Diagnostic Tools depth slice (issue #2)

Deepened all 19 Diagnostic Tools entity pages from stub to full (what
it is / how it works / where it fits / limits, `related` links, primary
sources checked 2026-10-31). Status calls from that check: most tools
are active; ford-ecu-bruteforcer, pq-flasher, uds-server, and udsim are
`maintenance` (dated or sparse recent activity); conescan and
uds-firmware-extraction stay `unknown` — conescan's README is empty and
its docs unreachable, so its page records source-tree evidence only and
says so, and uds-firmware-extraction has two commits from its creation
day. Gallia's research-only damage warning, Atlas's brick warning, and
pq-flasher's steering warnings are quoted on their pages. Landed by PR
per the depth rule in AGENTS.md.

## [2026-11-01] ingest | Sync to list 61ba124 + ingester identity fix

The list's 2026-10-31 merges (EVerest URL move, two VehicleSec 2026
papers) exposed two ingester flaws: identity was URL-only, so the EVerest
move tombstoned the page and created a duplicate, and every page was
rewritten whenever the source commit changed (last_checked re-stamped
without any verification). The ingester now matches by slug when a URL
moves, rewrites only pages whose own entry data changed, never moves
last_checked, and keeps tombstoned pages listed in their sub-index so
they stay reachable. This sync: 2 created (the VehicleSec papers),
1 updated (everest URL, in place), 0 tombstoned; re-run is 0/0/0.
## [2026-11-01] deepen | EV Charging Security depth slice (issue #3)

Deepened all 11 EV Charging Security pages from stub to full, with
what-it-is / how-it-works / where-it-fits / limits sections and primary
sources checked 2026-11-01. Documentation links are pinned to the checked
upstream commits. Added reciprocal sibling links, links back to the OCPP
charging-attacks concept, and reciprocal related metadata on the existing
OCPPStorm paper stub (its research depth remains for issue #12).

Status calls: 10 active (unarchived with observed 2026 default-branch
updates); OpenV2G maintenance (unarchived, latest checked commit is the
2025-11-12 import of 0.9.6, whose README records incremental fixes).
Maintenance is an editorial classification, not an upstream retirement
claim. No checked repository is archived. Each page records its evidence.

Limits retained explicitly: AcCCS's conflicting DIN-only versus newer
ISO/TLS/Plug & Charge instructions; dsV2Gshark's preliminary -20 support
and test-secret requirement; EmuOCPP's missing 1.6 transactions and stale
setup paths; OpenV2G's version-specific decoder fixes; WWCP's opt-in trust
roots, absent revocation checks and parent-checkout dependency; EVerest's
EvseV2G deprecation and configuration-dependent TLS/protocol behaviour.
No physical charging or security tools were executed.

Validation: full-tree ingest against the canon snapshot 61ba124 is
idempotent (0 created / 0 updated / 0 tombstoned); OpenShelf lint --strict
is clean; related links and pinned source endpoints were checked. The
shell proxy was unavailable, so repository and primary-source reads used
the GitHub connection; lint used the unmodified OpenShelf implementation
retrieved from hexsecs/openkb. One PR for this depth slice, per AGENTS.md.

## [2026-11-01] deepen | RF and Key Fob Analysis depth slice (issue #4)

Deepened all 6 RF and Key Fob Analysis pages from stub to full, with
what-it-is / how-it-works / where-it-fits / limits sections and primary
sources checked 2026-11-01. Added reciprocal sibling links and links to
the key-fob relay concept page from every page, keeping relay distinct
from cloning and from replay throughout, as the concept page does.

Status calls: Flipper Zero active (firmware 1.5.1, 2026-10-15; push
2026-10-30); Flipper-ARF active (dev builds only, latest push
2026-10-30); Proxmark3 active (Iceman fork canonical — the old
repository's README declares itself unmaintained; release v4.23346,
push 2026-10-30); rtl_433 active (release 25.12; commit 2026-10-27);
KAT maintenance (eight releases to v1.3.0 on 2026-06-24, no commits
since); URH archived (repository archived by its owner 2026-03-29;
final release v2.10.0). Each page records its evidence.

Corrections and limits retained explicitly: KAT's list summary
overstates its hardware support — Flipper Zero is an import/export file
format for KAT, not capture/transmit hardware, and its demodulator is
AM/OOK only (no FM/2FSK); KAT's licence is BSD-3-Clause with a
no-military/no-government rider. Proxmark3's primary sources document
Hitag and EM4x70 (ID48/Megamos) chip support but do not themselves use
the word immobilizer, and document no relay function. Flipper Zero
official firmware decodes dynamic (rolling-code) protocols but disables
saving them. URH's linked user guide (v1.1, for v2.0) predates its
final release. No RF hardware was executed.

## [2026-11-01] deepen | Firmware and ECU Reverse Engineering depth slice (issue #5)

Deepened all 7 Firmware and ECU Reverse Engineering pages from stub to
full, with what-it-is / how-it-works / where-it-fits / limits sections
and primary sources checked 2026-11-01. Added reciprocal sibling links,
plus links to the UDS seed/key concept from pyXCP and Simos18_SBOOT.

Status calls: pyA2L active (release v0.15.2, 2026-10-21) and pyXCP
active (release v0.26.3, 2026-10-23), both by the same author;
ghidra_v850 maintenance (packaged releases ended at v0.0.9 in 2023,
occasional P-code fixes since, latest commit 2025-04-27); ghidra-tc1797
unknown (two commits, 2020 snapshot); medc17-checksum-tool unknown
(single commit, 2025-08-12, no licence file); Simos18_SBOOT unknown
(finished research artefact, content-complete 2021-07-16);
TC1791_CAN_BSL unknown (single commit, 2020-12-06).

Corrections and limits retained explicitly: the medc17 list summary
claims RSA signature regeneration; the README states the opposite (the
private keys are not public) and the page follows the README. The
TC1791_CAN_BSL list summary's "arbitrary flash and RAM read/write"
end-state is the SBOOT workflow's outcome, not a claim in that
repository's README; the SBOOT README also names its companion
"TC1767_CAN_BSL" where the listed repository is TC1791_CAN_BSL — both
flagged in-page as unverified from primary sources. pyXCP documents no
dedicated flash-programming routine (flashing rests on generic memory
programming), and pyA2L upstream describes A2L import into a database
rather than parsing per se.

Uptane assessment (per issue #5): a concept page on secure firmware
updates IS warranted — Uptane has an entity page and a paper page in
different sections, and this slice adds the failure side of the same
problem (signed-boot chain failure in Simos18_SBOOT, the signature
boundary in medc17-checksum-tool). Filed as its own issue rather than
growing this one, per the issue's instruction. No ECU was connected and
no firmware was processed.

## [2026-11-01] deepen | Hardware Interfaces depth slice (issue #6)

Deepened all 8 Hardware Interfaces pages from stub to full, with
what-it-is / how-it-works / where-it-fits / limits sections and primary
sources checked 2026-11-01. Added reciprocal sibling links across the
section.

Status calls: panda active (commits to 2026-10-30) and RAMN active
(release v2.3, 2026-07-31); candleLight_fw maintenance (latest release
2021, occasional fixes since); SuperCAN maintenance (release v1.2.3,
last push 2025-01-14); CFUC maintenance (irregular commits to
2026-05-17, no releases or licence file in the firmware repo); CANtact
maintenance on a split record — the listed cantact-app repository was
archived by its owner 2025-04-06 with development moved to a successor
Rust application, and cantact-fw is unarchived but quiet since
2024-05-24; CAN-DAQ unknown (repository created 2025-05, latest commit
2025-05-25, no releases; design fixed by a HardwareX paper); OWASP
Automotive EMB 60 unknown (incubator stage, project page last updated
2022-03-12, founding repository quiet since 2022-08, never marked
archived).

Corrections and limits retained explicitly: CFUC's SocketCAN story is
gs_usb kernel driver on Linux plus a socketcand-style bridge daemon for
its Python path, not a native SocketCAN driver of its own; SuperCAN's
firmware does not support CANtact/candleLight-class hardware despite an
older same-name Windows driver for that hardware; EMB 60's SBC and CAN
board MCU are not pinned in its primary sources (the page says so
rather than repeating the summary's certainty); CAN-DAQ is classic CAN
only (ESP32-S3 TWAI) with no documented frame transmission. No hardware
was built, flashed, or run.

## [2026-11-01] correct | Slice 5/6 correction pass (15 pages)

The full primary-source research notes for the Firmware/ECU RE slice
(issue #5) and the Hardware Interfaces slice (issue #6) arrived after
PRs #17 and #19 had merged; the pages had been written from partial
notes. This pass rewrites the 15 affected pages from the full notes.
Slice #4 (RF and Key Fob) full notes match what landed — no changes.

Status changes: medc17-checksum-tool unknown -> active (repo created
2025-11-20, commits through 2026-08-27, MIT); TC1791_CAN_BSL unknown
-> maintenance (intermittently active, pushed 2026-08-02 after a
2022-2026 gap); candleLight_fw maintenance -> active (pushed
2026-10-02, commits through Sep 2026); CANtact maintenance -> unknown
(neither repo is archived — the earlier "archived 2025-04-06" claim was
wrong; original app/fw dormant since 2016/2017 HEAD commits, living
continuation in linklayer/cantact + candleLight_fw + CANtact Book);
SuperCAN maintenance -> active (commit 2026-10-27, release v1.0.28).

Major factual corrections: ghidra-tc1797 is a pspec + ldefs add-on to
Ghidra's built-in TriCore support (not a SLEIGH spec, no licence,
created 2024-04-20); ghidra_v850 is MIT, source-only distribution, no
releases ever, language defs v0.1; medc17 README does carry the
"Bleichenbacher signatures" bullet (mechanism undocumented) and the
tool also corrects CVN; pya2l's PyPI package is pya2ldb at 1.0.355,
licence record conflicts (GPL-2.0 metadata vs LGPL v3+ badge); pyxcp is
LGPL-3.0 at v0.28.0 and its README does document programming building
blocks; Simos18_SBOOT's CRC flaw pays off in boot-password recovery
(not a direct flash-read primitive), last commit 2022-03-18, and the
TC1767 naming wrinkle was wrong; CAN-DAQ is CC-BY-4.0, USB-UART wired
(no WiFi), transmits, MCP2561, HardwareX e00743 (2026); candleLight
licences are MIT/BSD/SLA0044, only release v2.0, F103 impossible,
G0B1/G431 unsupported; CFUC hardware+firmware share one repo under
LGPL-3.0 with two exclusive firmware flavours (CDC + cfuc plugin, or
the gs_usb budgetcan port); EMB 60's documented board is an
ATSAME70N21B design with 2x MCP2562FD and a documented secure
bootloader, but no source repository exists; panda's safety policies
live in opendbc, default mode is silent, no releases ever (the 0.0.10
header claim dropped as uncorroborated); RAMN ECUs are STM32L5 with
A=gateway/B=chassis/C=powertrain/D=body roles, releases v1.0.x (no
"Marlow"), terminated bus must not connect to a real car; SuperCAN's
Linux SocketCAN is a separate DKMS driver, its python-can plugin is
Windows-only. No hardware was built, flashed, or run.

## [2026-11-01] deepen | Secure firmware updates concept page (issue #18)

New concept page wiki/concepts/secure-firmware-updates.md synthesising
how automobiles are supposed to receive software securely, built around
Uptane: the Standard's threat model (either-repository compromise,
rollback, freeze, mix-and-match, partial bundle installation), the
Director/Image two-repository design with TUF roles, per-ECU signed
vehicle version manifests, full vs partial verification with the
no-verification-no-OTA floor, and the paper's compromise ladder
(reported as the design team's own analysis).

Corrections to the framing the issue inherited: IEEE-ISTO 6100.1.0.0
is the 2019 v1.0.0 edition only; the current Standard is v2.1.0
(2023) under the Linux Foundation's Joint Development Foundation.
Deployment record stated thin, as the project's own Adoptions page
leaves it: AGL/aktualizr, HERE OTA Connect, Airbiquity OTAmatic,
Foundries.io (partial), Torizon — no automaker, model, or production
deployment named, and none claimed here. The UNECE R156 relationship
is recorded as an engineering fit for the delivery-protection layer
only; no source states Uptane is required or endorsed under R156.

Reciprocal related links: uptane and the Uptane paper page
(frontmatter), Simos18_SBOOT, TC1791_CAN_BSL, and
medc17-checksum-tool (frontmatter + Related sections). Primary
sources only, retrieved 2026-11-01.

## [2026-11-01] deepen | Penetration Testing depth slice (issue #7)

All 11 Penetration Testing pages to full: AutoFuze,
automotive-security-research, CANHack, Car Toolkit, DongleScope,
NullSec CarFuzz, PiCCANTE, pwnobd, SecOC Key Extractor, tesla-opener,
TruckDevil. Written from full primary-source research notes gathered
before any page was drafted, with every status call re-verified
firsthand against the GitHub API at write time.

Status calls (checked 2026-11-01): PiCCANTE active (latest commit
2026-01-26, releases incl. v0.0.1 and rolling dev-latest); TruckDevil
active (latest commit 2026-09-05); AutoFuze maintenance (2024-01-18);
CANHack maintenance (2024-04-01); NullSec CarFuzz maintenance (created
2026-01-25, six commits, latest 2026-04-04); pwnobd maintenance
(latest commit 2025-09-23, release 0.1.0 of 2024-08-28); SecOC Key
Extractor maintenance (latest commit 2025-03-04); automotive-security-
research unknown (commits end 2019-05-26); Car Toolkit unknown (all
25 commits in a two-day burst ending 2023-10-30); DongleScope unknown
(NOT archived — archived flag verified false despite the 2020-07-27
last commit; finished USENIX Security 2020 artefact); tesla-opener
unknown (latest commit 2023-03-14).

Precision points kept in-page rather than smoothed over: AutoFuze's
SPI support is aspirational in its own README matrix; CarFuzz's README
and USAGE.md document two different CLIs and its deeper claims rest on
a three-file codebase; DongleScope's fuzzing-test danger warning is
quoted from its README; the SecOC extractor's confirmed vehicle scope
is only the two models its README lists.

## [2026-11-01] deepen | Automotive Ethernet depth slice (issue #8)

All 6 Automotive Ethernet pages to full: eth-ws-someip, ICS CAP,
ProtoCrawler, Scapy, someip-protocol-fuzzer, vsomeip. Written from
full primary-source research notes gathered before any page was
drafted, with every status call re-verified firsthand at write time
(GitHub API for the four repositories; the vendor download index
re-read for ICS CAP; CyTAL site liveness re-checked for ProtoCrawler).

Status calls (checked 2026-11-01): Scapy active (release v2.8.0,
2026-10-02; head commit on the check date); vsomeip active (five
releases in six months, latest 3.7.6 on 2026-09-17); ICS CAP active
(vendor download index, latest 26.2.1 dated 2026-05-08); ProtoCrawler
active (vendor site live, posts dated May 2026); eth-ws-someip
maintenance (releases ended 2019, but a dissector fix landed on master
2025-06-22 after a ~5.5-year gap); someip-protocol-fuzzer unknown (no
commit, release or tag since 2022-04-20; finished proof-of-concept).

Precision points kept in-page: Scapy's list-claimed FlexRay support is
not corroborated as a dedicated automotive layer (only an IEEE 1722
AVTP encapsulation header), so the page states the narrower fact;
ProtoCrawler's SOME/IP/DoIP/UDS/AVB coverage rests on the vendor's
vertical blog post and is absent from its formal supported-protocols
library page, and the page says so; icscap standalone is capture +
Lua only, with SOME/IP analysis and fuzzing credited to the
icscap + Vehicle Spy pairing as the vendor's own split draws it;
eth-ws-someip's AUTOSAR generation wording differs between the repo
description (4.2) and README (CP & AP, Foundation 1.5.0) and both are
preserved; vsomeip's "reference implementation" and production-ECU
framings are the list's wording, not upstream's, and the page flags
that. The slice's concept-page assessment: SOME/IP is warranted as a
concept page (touched by 5 of 6 section entries plus AutoFuze, with
shared SD/method/event vocabulary no page defines) — filed as its own
issue per the slice instructions rather than built here.

## [2026-11-01] deepen | Infotainment and IVI depth slice (issue #9)

All 6 Infotainment and IVI pages to full: byd-dolphin-hacking,
Chimaera, gen5fw, ic1101, MMI3G-Toolkit, Q50 Reverse Engineering.
Written from full primary-source research notes gathered before any
page was drafted, with every status call re-verified firsthand
against the GitHub API at write time (Chimaera is a journal paper;
its bibliographic facts were verified against Springer + Crossref).

Status calls (checked 2026-11-01): MMI3G-Toolkit active (360 commits
since 2026-04-14, latest 2026-09-24, three releases); byd-dolphin-
hacking active (174 commits since 2026-05-07, latest 2026-10-07);
Q50 Reverse Engineering active (created 2026-09-15, latest commit
2026-10-24); ic1101 maintenance (2023 burst, near-quiet stretch, then
a 22-commit burst Jan-Jun 2026, latest 2026-06-13); gen5fw
maintenance (latest 2025-01-08, maintainer merging community PRs);
Chimaera unknown (finished peer-reviewed publication, May 2024, no
public code repository).

Precision points kept in-page: Chimaera's tools are described in its
paper, not downloadable, and the page says so; gen5fw's fleet-wide
hardcoded AES key/IV and CRC32-only manifest are stated as the
finding; ic1101's trusted key is the public AOSP test key; the MMI
FSC bypass is a 2-byte patch to the user's own unit binary, not key
recovery; Q50's EPK signature/verification boundary is explicitly
unmapped in its source and stays unmapped on the page; BYD's
CVE-2025-24132 identification is attributed to the repo. Concept
assessment from this slice: all six entries defeat or probe an IVI
update/package trust anchor by a different mechanism — filed as its
own concept-page issue rather than built here.

## [2026-11-01] deepen | V2X Security depth slice (issue #10)

All 6 V2X Security pages to full: Artery, F2MD, V2Verifier, VaN3Twin,
Vanetza, Veins. Written from full primary-source research notes
gathered before any page was drafted, with every status call
re-verified firsthand against the GitHub API at write time.

Status calls (checked 2026-11-01): Vanetza active (head commit dated
the check day itself; v26.09 2026-09-08); Veins active (veins-5.4
2026-10-29); VaN3Twin active (head 2026-10-06); Artery active (latest
2026-07-30, no releases ever); F2MD maintenance (substantive code
ends Sept 2022, README-only after); V2Verifier maintenance (v3.0.1
2023-08-15, commits end 2024-11-04).

Precision points kept in-page: F2MD and Artery have no code
dependency in either direction; V2Verifier's C-V2X support is removed
in the current line and its master is mid-redesign per its own
README, so the list description is historical there; VaN3Twin's
security is signing-only with encryption unimplemented and no
TS 103 097 conformance claim; Vanetza's 1609.2 ASN.1 presence is not
a 1609.2 implementation, and its self-declared gaps (no CRL checks,
no enrolment) are stated; Veins core verifiably has no 1609.2/103 097
security implementation. Concept assessment: misbehavior detection
and the V2X PKI/trust model both recur undefined — filed as their own
concept-page issues rather than built here.

## [2026-11-01] deepen | Security Analysis depth slice (issue #11)

All 6 Security Analysis pages to full: Automotive Threat Matrix,
Automotive Threat Modeling Template, AutoTARA, AVCDL, Security
AutoDesigner, Uptane (entity). Written from full primary-source
research notes gathered before any page was drafted, with every
status call re-verified firsthand at write time.

Status calls (checked 2026-11-01): Automotive Threat Matrix active
(live site, Feb 2025 white paper, Vultara maintenance); AutoTARA
active (commits 2026-10-24, alpha release Aug 2026) — both halves
stated: it is a self-described research prototype; Security
AutoDesigner active (commercial, vendor site current into 2026);
AVCDL maintenance (4.18.6, 2024-05-07, core declared complete);
Uptane maintenance (Standard v2.1.0 current, no release since
Jun 2023, implementation upkeep continues); NCC threat-modeling
template unknown (finished artefact, unchanged since v1.2,
Sept 2017).

Precision points kept in-page: AVCDL's TUV SUD assessments cover
ISO/SAE 21434 and UN R155 only — 24089/R156 were still in progress
at last repo state and are not upgraded; ATM's technique count is
not stated by Auto-ISAC and the third-party ~80 figure is not
imported; AutoTARA's two-TARAs distinction (MITRE TARA vs ISO 21434
TARA) is kept explicit; Security AutoDesigner's thin public
documentation is stated as the finding, with all quantitative claims
attributed to the vendor; the Uptane entity page carries the
artefact record (governance, versions, implementations — including
the archived pre-1.0 reference implementation named as a trap, and
the Scala services' automated-update pushes characterised as such)
and points to the secure-firmware-updates concept page for the
design rather than duplicating it.

## [2026-11-01] concept | SOME/IP and SOME/IP-SD concept page (issue #23)

New concept page wiki/concepts/someip.md at full depth, written from
two primary-source research lanes: protocol mechanics from the
AUTOSAR PRS texts (FO 1.5.0 bundled in eth-ws-someip, cross-checked
against R20-11 and R23-11 editions; E2E cited to R20-11) and
service discovery + security surface from the SD PRS, vsomeip's
configuration documentation and the SecOC SWS (R24-11).

Centrepieces kept precise: the SD specification's single security
requirement (PRS_SOMEIPSD_00656, a subnet-topology check on
advertised addresses) is quoted in full; the attack consequences
(rogue Offer with specified overwriting of preconfigured endpoints,
forged Stop Offer deleting subscriptions on both sides, Nack reasons
containing no authorisation decision) are each read off specified
mechanics; E2E is fenced as a safety CRC mechanism with no
authentication; the SecOC boundary is stated exactly (whole
SomeIpTp message as a PDU, nothing SOME/IP-native, nothing for SD);
vsomeip's opt-in security is local-IPC only and off by default.
Version traps recorded on the page: TP_RESPONSE/TP_ERROR are
0xA0/0xA1 (the FO 1.5.0 table's 0x23/0x24 contradicts its own flag
rule); ACK message types appear in no PRS table checked and are
flagged as implementation extensions; 30490 is SD's port, not
SOME/IP's. Related links reciprocated on all seven entity pages.

## [2026-11-01] concept | IVI update-path trust concept page (issue #25)

New concept page wiki/concepts/ivi-update-trust.md at full depth,
written from two research lanes over the KB's own verified pages:
(A) the six IVI platforms' trust anchors, (B) the wider KB evidence
and the defensive contrast. The taxonomy has seven classes — no
check at the gate; the trusted key is public; one key for the whole
fleet; integrity without authenticity; the check is patchable in
the trusted binary; the trusted binary leaks its own key; and the
open case, verification boundary unmapped (Q50). Precision kept:
BYD's package signature check is not claimed bypassed (its failure
is caller authorisation + a disengaged bootloader); MMI's two
anchors (FSC RSA patch, format CRC32) are kept distinct; gen5fw's
build.prop-derived zip password is recorded as adjacent, not a
class; Chimaera's CVEs are listed unitemised, as the paper leaves
them. The ECU-side evidence (Simos18 SBOOT/ASW, VW_Flash) is folded
in as reinforcement with the layering axis (present-and-holding /
present-but-patchable / absent-or-public), and the delivery split
is stated as the survey found it: removable media on the IVI side,
the diagnostic bus on the ECU side. Uptane is a pointer paragraph
only — the design detail stays on secure-firmware-updates — with
the deployment-reality caveat attached. Related links reciprocated
on the six IVI pages plus simos18-sboot and vw-flash; the page body
sits inside the OpenShelf L2 budget.

## [2026-11-01] deepen | Concept page: misbehavior detection in V2X (#27) + F2MD page correction pass

New concept page `wiki/concepts/misbehavior-detection.md`: the three-layer split (message security / plausibility detection / reporting-and-authority) with the insider argument sourced to TS 103 759's own definition (misbehavior = false content *using valid certificates*, faulty stations included) and TR 103 460 ("PKI based security would not be able to prevent such data semantic level attacks"); the framing correction that TS 103 759 standardizes the *reporting* service while detection mechanisms live in the TR 103 460 study; F2MD as the chain's one full implementation; the authority in both credential systems (ETSI MDM with its MA-unlinkability rule; US SCMS with split Linkage Authorities); and the source-named open problems (structural false positives, the privacy/revocation tension, store-and-forward latency, pseudonymity starving count-based detection). Research notes: kb-work/joyride-27-misbehavior-notes-{a,b}.md. The same pass corrected `wiki/f2md.md` against the F2MD code and the anchoring paper's full text (HAL hal-02527873): paper title/citation fixed (TVT 69(6), 6631–6643, DOI 10.1109/TVT.2020.2984878); the "two generations / binary ETSI-format report" claim replaced (reports are JSON on the authority path; V1/V2 are parallel chain configurations; the four forms follow the VNC 2018 three-container protocol); the "pluggable ideal detector" authority replaced with the shipped count-threshold rule the paper itself calls "a simple non intelligent method", reaction levels 0–4, no resolution broadcast; "pseudonymous certificates" replaced (no PKI in the artefact; synthetic-integer pseudonyms under six change policies; PKI is paper future work); attack naming aligned to the paper's 9 faulty behaviours + 6 attacks (19 local code types + MA Stress). `related` reciprocated on f2md, vanetza, v2verifier, artery, veins, van3twin.

## [2026-11-01] deepen | Concept page: V2X credential management (#28)

New concept page `wiki/concepts/v2x-credential-management.md`: the shared design problem of both V2X credential systems (authenticatable yet unlinkable; revocable yet private; the authorities themselves inside the threat model — the SCMS design's "at least two of its components need to collude" rule) and the split-knowledge answer both converged on. ETSI side from TS 102 941 V2.1.1 read firsthand: enrolment credential vs nameless Authorization Ticket (EU Certificate Policy numbers — ≤1 week validity, ≤60 parallel as a Sybil bound — flagged as Release 1 policy values, two TBD in the document itself; the ETSI TSs set no lifetimes), the EA/AA knowledge split ("separation of duties", cl. 5), the authorization protocol's blinding mechanics (keyTag HMAC + EC signature sealed to the EA; "the EA is not able to draw conclusions on the keys requested"), the two CTLs (TLM/ECTL for Root CAs vs RCA lists for its own authorities), and the three-tier revocation asymmetry (tickets never revoked — passive eviction by non-reissuance; ECs on the EA's never-published internal blacklist; published CRLs for CA certificates only). US side from Brecht et al. (IEEE T-ITS 2018, DOI verified): RA/PCA knowledge split with shuffled requests, butterfly key expansion and the PCA's blinding step, linkage values (lv = plv1 ⊕ plv2) making CRL revocation forward-only with backward privacy preserved, design parameters (1 week / ≥20 simultaneous / 1–3 years) labelled as design values against today's IEEE 1609.2.1-2022 operation. Closing section: across the KB's V2X entries the machinery exists only as an assumption (Vanetza fabricates but never enrols or requests; V2Verifier verifies only; VaN3Twin models containers without authorities; F2MD abstracts the PKI away entirely). Research notes: kb-work/joyride-28-pki-notes-{a,b}.md. `related` reciprocated on vanetza, v2verifier, van3twin, f2md and the misbehavior-detection concept page.

## [2026-11-01] deepen | #12 batch 1: seven landmark papers to full (2004–2011)

Wolf 2004 (bus systems), Raya & Hubaux 2007 (VANET security), Papadimitratos et al. 2008 (SeVeCom), Koscher et al. 2010, Rouf et al. 2010 (TPMS), Checkoway et al. 2011, Francillon et al. 2011 (PKES relay) taken from stub to full depth from the papers' full texts. All status unknown (finished publications). DOIs recorded where they exist (Raya & Hubaux, SeVeCom, Koscher — Crossref-verified); the USENIX/NDSS papers carry none and say so on the page. Anonymized vehicles and sensor systems are never named. Related links reciprocated on the can-injection, v2x-credential-management, misbehavior-detection, and uds-seed-key concept pages and on vanetza.

## [2026-11-01] deepen | #12 batch 2: immobilizer crypto + Miller & Valasek (2012–2015)

Four papers to full depth from their full texts: Hitag2 (Verdult, Garcia & Balasch, USENIX Security 2012 — an earlier draft attribution transposing the third authors of the two Radboud papers was caught in research and corrected against the title pages), Megamos Crypto (Verdult, Garcia & Ege, USENIX Security 2015; the injunction history is carried in a separately attributed passage resting on court reporting, not the paper), Miller & Valasek 2013 (named vehicles, released tools, the download-path execution result) and Miller & Valasek 2015 (the cellular-to-CAN Jeep chain; recall documented from the paper's own disclosure timeline). All status unknown; both white papers are identified as non-peer-reviewed, no DOIs anywhere in the batch. Related reciprocated on the can-injection concept page; the IVI update-trust link from the 2015 paper is one-directional by design, with the scoping stated on the page.

## [2026-11-01] deepen | #12 batch 3: six 2016 papers to full (CAN cluster + RKE + Uptane design)

Six papers to full depth from their full texts: Cho & Shin CIDS (USENIX Security 2016 — clock-skew ECU fingerprinting; no DOI, USENIX practice), Cho & Shin bus-off (ACM CCS 2016, DOI 10.1145/2976749.2978302 — error handling as a protocol-layer DoS that operates below checksums/MACs and content IDSs), vatiCAN (Nürnberger & Rossow, CHES 2016, DOI 10.1007/978-3-662-53140-2_6 — second-frame HMAC retrofit; its AUTOSAR comparison is carried as the paper's 2016 characterization, not present fact), Lock It and Still Lose It (Garcia, Oswald, Kasper & Pavlidès, USENIX Security 2016 — author list verified against the title page; the research brief's "Schmitt & Wollinger" attribution was wrong and is not used; VW global keys + the Hitag2 RKE correlation attack, a cloning break, not relay), LeiA (Radu & Garcia, ESORICS 2016, DOI 10.1007/978-3-319-45741-3_15 — per-ID keys, design-and-proof only, no implementation or measurements in the paper), and the Uptane design paper (Kuppusamy et al., escar Europe 2016 — kept consistent with the Uptane entity page and the secure-firmware-updates concept: the paper's "release" role is the standard's Snapshot, IEEE-ISTO 6100.1.0.0 belongs to the 2019 v1.0.0 edition only, and DOI 10.1109/MVT.2017.2778751 is a different 2018 publication and is not attached). All status unknown. Related links reciprocated on the Hitag2 and Megamos pages, the Uptane entity page, and the CAN injection concept page. Research notes: kb-work/joyride-12-batch3-notes-{a,b}.md.

## [2026-11-01] maintain | Populate `created` across all pages + ingester support

Every page in the KB now carries `created` (OpenShelf SPEC §4.2 — the date the page first entered the KB, set once, never changes). Backfilled from each file's first commit in this repo: 232 pages at 2026-10-31 (the bulk ingest and the first depth slices) and 7 at 2026-11-01 (five concept pages — secure firmware updates, SOME/IP, IVI update-path trust, misbehavior detection, V2X credential management — plus the two VehicleSec 2026 papers added by that day's list sync). All 239 pages covered: 230 entity pages and 9 concept pages. The ingester now manages the field: stamped from the source commit date when a stub is first created, preserved verbatim on every later rewrite (it joined `MANAGED_KEYS` and the generated frontmatter, between `last_checked` and `updated`). AGENTS.md records the rule for hand-written concept pages (author sets `created` at authoring) and the depth enum is updated to the SPEC §4.5 ladder (stub | brief | full | deep).

## [2026-11-01] deepen | #12 batch 4: six papers to full (2017–2018 — IDS, sensor attacks, CAN auth, diagnostics)

Six papers to full depth from their full texts, all DOIs Crossref-verified firsthand by the page author as well as in research: VIDEN (Cho & Shin, ACM CCS 2017, DOI 10.1145/3133956.3134001 — voltage-profile attacker identification that closes CIDS's aperiodic-injection gap; detail rests on the arXiv extended version, flagged on the page), WALNUT (Trippel et al., IEEE EuroS&P 2017, DOI 10.1109/EuroSP.2017.42 — acoustic injection against MEMS accelerometers, 15/20 models biasing-vulnerable, 13/20 control-vulnerable; the paper's own MIS2DH/MIS2DSH spelling discrepancy noted on the page), VulCAN (Van Bulck, Mühlberg & Piessens, ACSAC 2017, DOI 10.1145/3134600.3134623 — vatiCAN + LeiA implemented on Sancus under a fully-compromised-ECU adversary model; its Appendix A replay attack on vatiCAN's nonce renewal — 99% reuse after 36,000 renewals at k=15, ~30 minutes of traffic — stated at the paper's own strength and cross-linked from the vatiCAN page; the ~3% congestion figure is vatiCAN's, cited not measured, and the page says so), Illusion and Dazzle (Shin et al., CHES 2017, DOI 10.1007/978-3-319-66787-4_22 — VLP-16 only experimentally; saturation sector-blindness and closer-than-spoofer relay dots), GIDS (Seo, Song & Kim, PST 2018, DOI 10.1109/PST.2018.8514157 — figures are the arXiv preprint's, the proceedings text being shorter and not openly readable, flagged on the page; the conclusion's "100% average accuracy" claim is not repeated — the paper's tables govern), and Beneath the Bonnet (Van den Herrewegen & Garcia, ESORICS 2018, DOI 10.1007/978-3-319-99073-6_15 — the paper is NOT anonymized: Ford, Volvo, Fiat, Volkswagen/Audi named as the paper names them; three ciphers across four manufacturers; the uds-seed-key concept page's frontmatter now links it, closing the reciprocity gap research flagged). All status unknown. Related reciprocated on the CIDS, vatiCAN, and LeiA pages and on the can-injection and uds-seed-key concept pages. Research notes: kb-work/joyride-12-batch4-notes-{a,b}.md.

## [2026-11-01] deepen | Deep pilot: Koscher 2010 to depth deep + concept evaluation

The KB's first `deep` page (OpenShelf SPEC §4.5, ≤6,000 tokens, on-demand tier): Koscher et al. 2010 expanded from the paper's full text re-read end-to-end — experiment design in full (two-car differential protocol, the three settings, "at speed" defined as wheels at 40 MPH, the runway/chase-car protocol and its yank-cord safety measure), the Table I ECU map and the two-bridge architecture, CARSHARK's three forced capabilities, the DeviceControl fuzzing mechanics (CPID enumeration → random arguments → bit correlation), per-ECU results with the tables' qualifier patterns (BCM: all 15 effects at speed, none key-gated; ECM: all six key-gated, plus the ungated Table V kill and the forged airbag-deployed bit; EBCM: the stuck brake that survived battery removal, and the jack-stand-vs-runway unlock nuance), the composites (105-line radar-verified speedometer, Lights Out, self-destruct), the five-item standards-deviation cluster carried as its own section, and subnet bridging (1,184 B / 291 instructions, runway-verified self-wipe). Vehicle remains anonymized, payloads remain withheld — the paper's own line, kept.

The pilot also ran the owner's concept-evaluation directive (deep pages evaluate for new concepts for addition or update; eight candidates evaluated against the full corpus — notes kb-work/joyride-deep-koscher-concepts-b.md). Outcomes: two UPDATEs landed in this same PR — uds-seed-key gains "The measured baseline" (Koscher's brute-force arithmetic the concept prescribed against but never cited, the telematics hardcoded seed, the PAM constant 11 22 33, ford-ecu-bruteforcer as field evidence), and can-injection gains an "Access paths" section (its theft-model framing was narrower than the KB's own evidence: diagnostic-port attachment, compromised/bridged ECU, and CANflict's unmodified-MCU crafting now scoped, with which mitigations bind which path). Four ADDs filed as discrete issues: #42 diagnostic-service abuse (85/100), #43 CAN availability and denial of service (80/100), #44 in-vehicle intrusion detection and ECU fingerprinting (85/100; its VIDEN+GIDS build gate cleared by PR #41), #45 CAN message authentication — the retrofit design space (75/100; VulCAN build gate likewise cleared). Three DECLINEs with reasons recorded in the evaluation: gateway bridging/subnet pivoting (synthesis already lives in the entity pages; revisit triggers named), standards deviation (one paper's findings — carried as a section of the deep page instead), attack persistence/anti-forensics (a single corpus instance).

**Ingester fix in the same PR:** the rewrite path preserved bodies only for `depth: full` — a `deep` (or `brief`) page whose list entry changed would have had its authored body replaced by the stub body on the next ingest. The condition is now "any authored depth keeps its body; stubs are regenerated." Verified by a forced-rewrite test on a scratch copy: the deep page's entry was made stale, ingest rewrote it (1 updated), and the deep body and `depth: deep` survived intact.

## [2026-11-01] deepen | #12 batch 5: five survey-cluster papers to full (one deferred)

Five of the six survey-cluster papers to full depth from their full texts: Studnia et al. 2013 (DSN-W, DOI 10.1109/DSNW.2013.6615528, Crossref-verified — the field's 2013 map: six attack goals including owner-as-attacker electronic tuning, CAN's five missing properties, and the three-family countermeasure classification of cryptography / anomaly detection / software integrity that the KB's later pages keep instantiating; read from the HAL author manuscript), Miller & Valasek's remote attack surfaces survey (Black Hat USA 2014, 94 pp., no DOI — Crossref-checked; the three-stage anatomy, surface as explicit proxy, 6 of 14 (42%) of 2014 vehicles with no separation between a cyber-physical ECU and a remote-surface ECU, segmentation rarely a security boundary, and the detection-first defence the CAN-IDS pages later build on; its relationship to Checkoway 2011 stated as the survey itself presents it), Foster et al. 2015 (USENIX WOOT, no DOI — the aftermarket C4E dongle: unauthenticated debug console, the fleet-wide shared root SSH key recovered from a NAND dump, ~1,500–3,000 Internet-visible devices, and the unsigned, server-unauthenticated, attacker-chosen-server SMS update chain as the core break; the vendor's production claims printed unresolved against the team's evidence), Petit et al. 2015 (Black Hat Europe, no DOI — MobilEye C2-270 blinding, 650 nm laser most effective and non-recovering, ibeo LUX 3 relay and spoofing with the paper's own 20 m/40 m closer-than-attacker floors stated at the paper's strength), and the pseudonym-schemes survey (Petit, Schaub, Feiri & Kargl, IEEE COMST 2015, DOI 10.1109/COMST.2014.2345420, Crossref-verified — the five-phase pseudonym lifecycle, the four scheme categories with the §IX verdict, TS 102 941's preliminary state, and the CAMP design the credential-management concept page's SCMS descends from). All status unknown. Related reciprocated on the Checkoway, Raya & Hubaux, and SeVeCom pages and on the v2x-credential-management, misbehavior-detection, and can-injection concept pages; Foster's page links the can-injection concept (its payload is arbitrary CAN from an attached device) and deliberately not ivi-update-trust (a dongle is not an IVI unit, whatever the update-chain resemblance). Research notes: kb-work/joyride-12-batch5-notes-{a,b}.md.

**Deferred, on the record:** the sixth cluster paper, Petit & Shladover's *Potential Cyberattacks on Automated Vehicles* (IEEE T-ITS 2015, DOI 10.1109/TITS.2014.2342271, Crossref-verified), stays at stub depth. Its full text is paywalled at IEEE and no open copy exists (checked: Berkeley ITS page carries abstract + citation only; Semantic Scholar and OpenAlex mark it closed; Unpaywall/CORE/BASE/OpenAIRE hold no full text). A full page is not written from an abstract plus secondary reproductions — the research lane's attributed draft is preserved in the batch-5 lane B notes for the day the text is obtained. This landing clears two concept build gates: #59 (physical-channel sensor attacks — Petit et al. sensor experiments now full) and #58 (pseudonym change strategies update — the survey now full).

## [2026-11-01] deepen | #12 batch 6: the 2019 cluster to full

Four 2019 papers to full depth from their full texts. **CANvas** (Kulandaivel, Goyal, Agrawal & Sekar, USENIX Security 2019, pp. 389–405, no DOI — Crossref-verified): the nmap for the vehicle, and its first result is a correction to this KB's CIDS page — the published clock-skew estimators are period-dependent and fail as a mapping primitive; CANvas tracks pairwise relative offsets at the hyper-period instead (30 min of traffic, 0% false positives, 59 Prius IDs → 9 transmitters), and rebuilds the bus-off attack below the CAN controller as a dependable isolation step because the message-level formula's 0.025 ms jitter assumption fails against ≥0.15 ms measured on real cars. Two findings: a previously unknown ninth ECU in the authors' own Prius (an aftermarket plug-in battery conversion), and zero controller-level receive filtering on either ground-truthed car — reception, the precondition for injection's follow-on attacks, measured as universal. The paper contradicts itself on the Fiesta year (2013 vs '15); flagged on the page, not resolved. **Losing the Car Keys** (Baker & Martinovic, USENIX Security 2019, pp. 407–424, no DOI — Crossref-verified): CCS's single-ended PLC wiring (an IEC 61851 backwards-compatibility consequence) makes the cable an antenna and the OFDM waveform radiates as a replica — 54 sessions, 14 UK sites, six charger manufacturers, all leaking; CRC32-valid recovery 91.8% from the adjacent parking bay; plaintext SLAC delivered the NMK in 31 sessions; zero TLS in any observed session; EV ID + MAC in 41/54; AutoCharge's MAC-only billing as the theft path; the non-existent-PKI lesson and the ECDH-in-SLAC countermeasure. Scope kept explicit against the OCPP concept: this is the vehicle↔charger link only. **Fast, Furious and Insecure** (Wouters et al., TCHES 2019(3), pp. 66–85): the Pektron PKES in the Tesla Model S runs DST40, not the expected DST80 — the cipher broken in 2005, fourteen years on, protecting entry and start with one per-fob key; undocumented SPI commands recovered by busy-line fuzzing; unblown JTAG fuse; no mutual authentication, no security partitioning, unauthenticated RKE action byte; the practical clone = two elicited pairs + a 5.4 TB TMTO table, key in <2 s, ~$600 backpack platform, demonstrated on two Model S with consent. Scope beyond Tesla (McLaren/Karma/Triumph) carried strictly as the authors' unverified inference. The paper's DOI (10.13154/tches.v2019.i3.66-85) is printed in the paper and registered with DataCite but has no Crossref record — the page prints it with that caveat stated, an exception to the Crossref-first habit recorded here deliberately: the identifier is real and verified through its own registry. **Adversarial Sensor Attack on LiDAR-based Perception** (Cao et al., ACM CCS 2019, pp. 2267–2281, DOI 10.1145/3319535.3339815, Crossref-verified): the perception layer — first the clean negative (an improved spoofing rig, ~60 reliable points, and no blind configuration produced a single perceived obstacle in Apollo), then Adv-LiDAR (capability modelled as spatial transformations of a real trace; loss built from the post-processing's objectness×positiveness) reaching ~75% at the measured 60-point capability, all fakes classified as vehicles, plus the Apollo 3.0 Sim-control case studies; the paper's internal 30%-vs-18.9% inconsistency is not reproduced (the §8.1 figures are used). Reciprocation: Lock It, Hitag2, and Megamos pages and the WALNUT page gain the new slugs; can-injection gains CANvas; ocpp-charging-attacks gains Losing the Car Keys. Research notes: kb-work/joyride-12-batch6-notes-{a,b}.md.

## [2026-11-01] deepen | #12 batch 7: CAN error-handling + IDS cluster to full — first pages at status: published

Six papers to full depth from their full texts, and the first pages written under the new OpenShelf status convention (SPEC §9.2, openkb PR #30): finished publications carry `status: published`, not `unknown`. **Serag et al. 2021** (USENIX Security, no DOI — the group's AutoSec demo DOI belongs to a different work and is not attached): CANOX's three further error-handling vulnerabilities — passive error regeneration (14 recessive bits needed, 11 available), Single Frame Bus Off (TEC 0→256 in ≈5 ms vs the original's ≈36× slower 19 rounds; clutter stopped early sets TEC arbitrarily in 135–255), deterministic-recovery Persistent Bus Off, and error-state outspokenness mapping (aperiodic messages included); STS on an anonymized 2011 car, suppression EBCM 97.5 / BCM 91.4 / TCM 85 / ECM 83 (the paper's §6.2 prose swaps TCM/ECM against its own tables — the page follows the tables and the discrepancy is recorded in the research notes). **CANflict** (de Faveri Tron et al., CCS 2022, DOI 10.1145/3548606.3560618, Crossref-verified): peripheral pin conflicts as a software route to data-link-layer crafting from an unmodified MCU — SPI/UART full frames at 1 Mbit/s on all three platforms; the §5.4 targeted bus-off (×32 → TEC >255) with no periodicity assumption; positioned exactly as the can-injection concept's fourth access path and as an enabler, not an error-handling vulnerability. **Rogers & Rasmussen 2022** (arXiv preprint, no DOI): the stealth bus-off — interrupted error frames (+8 each) drive a victim to bus-off inside one message (≈600 µs) before any error frame completes; 38% flip accuracy → >99% success; blind synchronization to 100%; the EREF fix. Flagged on the page as analysis, not demonstration. **ROAD guide** (Verma et al., PLOS ONE 2024, DOI 10.1371/journal.pone.0296879, Crossref-verified; read from arXiv v3): the five-family taxonomy and timing-transparent/opaque axis; per-dataset verdicts on all six pre-ROAD datasets (OTIDS's mislabelled "impersonation," Car Hacking's stand-by gaps and parked-car train/test mismatch, SynCAN synthetic-only, TU/e hand-edited timestamps, Infector byte-level limits); ROAD itself — 33 dynamometer-verified attack captures, flam delivery, the zero-injection Accelerator Attack, 13 simulated masquerades (labelled simulated, as the guide insists), and its own stated drawbacks including no physical-layer data. **DUET** (Bhatia et al., NDSS 2021, DOI 10.14722/ndss.2021.23013, Crossref-verified): two colluding ECUs corrupt the voltage measurement itself (superposition → bimodal samples, classifier-independent), poison retraining one PREP bit at a time, then impersonate — 100% aggregate against Viden, 76%/message against Scission with ~1,000 messages to alarm; both of the paper's qualifications carried wherever the "every published VIDS" claim appears (VoltageIDS/SIMPLE/EASI argued, not measured; SIMPLE un-evadable if it never retrains); RAID defence (2^-18, success → 0%). **Lazeski et al. 2026** (VehicleSec '26 WIP, no DOI): decision-tree audit of five datasets — DoS/spoofing rules are single constants (Challenge F1 = 0.000 on its own changed patterns), fuzzing trees split on absolute timestamps, replay F1 54.7–76.4%, OTIDS file-level labelling, Car Hacking's 11 fuzzing-only benign IDs; "the bottleneck is dataset realism, not model choice," with the paper's own limitations (DT proxy, per-frame/binary scope) kept at full strength. The lane-B notes also record the detector-class assumption ledger for concept #44 and the datasets feed for the mining pass's deferred datasets concept (its revisit trigger — this guide reaching full — is now met; the concept itself remains a human/editorial call, not filed here). Reciprocation on the bus-off, CIDS, GIDS, and CANflict tool pages. Research notes: kb-work/joyride-12-batch7-notes-{a,b}.md.

## [2026-11-01] maintain | status: published adopted for the Research Papers category

Owner's call (2026-11-01): `status: unknown` on finished publications reads as "unverified/dubious" — the wrong signal. OpenShelf gained `published` for finished works (hexsecs/openkb PR #30, SPEC §9.2 + schema); this change adopts it here. (1) `tools/ingest.py`: new stubs in the Research Papers category are created with `status: published`; all other categories keep the `unknown` default. Existing pages are untouched by the change (ingest preserves `status` on rewrites, as before). (2) Backfill: all 59 Research Papers pages still carrying `status: unknown` now carry `published` — frontmatter on every page, plus the authored "Status: **unknown**" line in the Status-and-sources section of the 32 already-deepened pages, so frontmatter and body agree. (Batch 7's six pages were written directly at `published`.) (3) AGENTS.md records the rule. No content, depth, or link changes. Gates: ingest 0/0/0 twice after the backfill (the backfilled value survives ingest, confirming the preservation path), lint --strict clean.

## [2026-11-01] deepen | #12 batch 8: sensor/AV spoofing cluster to full

Six papers to full depth. **Dirty Road** (Sato et al., USENIX Security 2021, no DOI): DRP patches bend real lane detection on OpenPilot — ≥97.5% scenario success in ≤0.903 s against the 2.5 s reaction budget; 10/10 real-Camry collisions via trace injection (AEB never fired); the paper's own gap carried — no physical patch ever steered a real car. **Too Good to Be Safe** (Jing et al., USENIX Security 2021, no DOI): the mirror image — fake lanes *created* black-box on a paper-named Tesla Model S (HW 2.5, SW 2018.6.1) via a reverse-engineered GPU-memory oracle into Autopilot's `vision` binary; narrow-but-long stickers (1–5 cm) followed into oncoming traffic at a crossroads (5.1 m in 0.918 s); Tesla confirmed, declined to fix. **Invisible for both Camera and LiDAR** (Cao et al., IEEE S&P 2021, DOI 10.1109/SP40001.2021.00076, Crossref-verified): MSF-ADV — shape is the one property both modalities read; ≥91% evasion across all four Apollo/Autoware fusion combinations, printed cube detected in 1/108 frames, 100% LGSVL collision; the sequel that retires Cao 2019's "fusion, discussed not evaluated" defence, with rule-based-late-fusion-only scope markers. **Does Physical Adversarial Example Really Matter** (Wang et al., ICCV 2023, DOI 10.1109/ICCV51070.2023.00407, Crossref-verified): the system-level reality check — strongest published STOP-sign attacks produce **zero** system-level violations in a closed-loop pipeline (weakest inside the braking envelope, so the tracker never loses the sign); two design limitations (EoT's uniform sampling vs the pinhole 1/s² distribution; no plant/system model) and the SysAdv fix lifting violations 0% → 100% in several cells. The paper refutes the literature's *evaluation practice*, not the threat — the page says so in both halves. **Trajectory Prediction Attack** (Lou et al., USENIX Security 2024, no DOI): the first physical-world attack on trajectory prediction, launched indirectly — two placed cardboards flip a parked car's perceived heading (~π), so the predictor forecasts it into the victim's path; 63% prediction-space collision rate on nuScenes, 4–5/5 physical testbed trials ending in emergency braking; "collision rate" is flagged as a prediction-space metric in the dataset experiments. **On the Realism of LiDAR Spoofing** (Sato et al., NDSS 2025, DOI 10.14722/ndss.2025.230628, Crossref-verified): the line's sceptical audit — its survey table grades all predecessors stationary/≤5 km/h/≤10 m, none against an AD stack; the MVS rig (IR detection of the LiDAR's own 905 nm emission, servo auto-aim, ~$2.3k) + A-HFR (weak synchronization defeats pulse fingerprinting: 100% AT128, 96% XT32) succeed at 60 km/h from 110 m, with the first end-to-end spoofing of a stack-driven vehicle (Autoware crash + ghost-wall stop) — and the paper's self-stated gap: the stack runs were 5/15 km/h, night, closed course. Research-lane note: the task brief glossed Too Good to Be Safe as a LiDAR follow-up; it is a camera-channel lane attack, and the page follows the paper. The lane-B notes also record the mining-pass feed: the deferred "AV perception attacks" concept's revisit trigger (Cao 2019 full + one system-level paper full) is now **met** (Wang 2023, with Lou 2024 as a second system-level leg) — the build/wait call stays editorial, and the concept must remain downstream of the filed physical-channel concept (#59). Reciprocation on the Cao 2019 and Illusion and Dazzle pages. Research notes: kb-work/joyride-12-batch8-notes-{a,b}.md.

## [2026-11-01] deepen | #12 batch 9: EV/charging cluster to full

Six papers to full depth. **Plug-N-Pwned** (Wen, Chen & Lin, USENIX Security 2020, no DOI): DongleScope tested all 77 wireless OBD-II dongles on Amazon US (Feb 2019) on a real car — five vulnerability classes, every dongle exposing at least two; 84% with neither connection- nor application-layer authentication; 52/77 relaying undefined control frames; results stated as a lower bound. **Brokenwire** (Köhler, Baker, Strohmeier & Martinovic, NDSS 2023, DOI 10.14722/ndss.2023.23251, Crossref-verified): preamble-only CSMA/CA starvation of HomePlug Green PHY — 10 mW disrupts at 10 m while 20 W of broadband noise does nothing; 8 anonymized vehicles × 20 chargers, success in every combination, 47 m at <700 mW; the active/availability mirror of Losing the Car Keys' passive attack on the same wiring; CVE-2022-0878. **OCPPStorm** (Coppoletta et al., VehicleSec 2024, DOI 10.14722/vehiclesec.2024.23069, Crossref-verified): black-box stateful OCPP fuzzing of SteVe and OCPP.Core — correct-response rates ~22–58%, wrong-error rates to 75%, and every confirmed vulnerability from the state-machine fuzzer (server-crashing BootNotification, negative transactions, unauthorized termination). The paper's CVE count is internally inconsistent (abstract "5 confirmed + 7 under review" vs §IV "6 + 6"); the page follows the abstract figure, which matches the stub and the OCPP concept page, and flags the discrepancy. **Current Affairs** (Szakály, Köhler & Martinovic, USENIX Security 2025, no DOI): the first charger-side census — a portable EV emulator against 325 chargers / 26 manufacturers / 4 countries; only 12% offer TLS, 6% standards-compliant, zero mutual TLS, zero ISO 15118-20; development certs, key-log leaks, 32-bit NMKs at anonymized makers; the design flaw that charger certificates are unverifiable as to *which* station they belong to, with GPS-bound certs and leaf OCSP stapling proposed. **Charge It to My Neighbor** (Löw et al., VehicleSec 2026, no DOI): the PnC signature covers the challenge alone — no station identity — so three relayed application-layer messages bill a victim for the attacker's charge; positioned precisely against EVExchange (network-layer, co-located, both charging) and Baker & Martinovic (passive, MAC-only, no cryptography): encryption does not repair a missing *binding*. Context-binding fix proposed (EVSE-ID bytes inside the 16-byte challenge, backwards-compatible); manufacturers acknowledged the CharIN disclosure, saw no urgency. **Race to Charge** (Lee & Lee, VehicleSec 2026 short, no DOI): a manual threading audit of everest-core 2025.12.1 — 11 CVE-assigned flaws in three patterns (inconsistent locking 8/11 incl. an ASan-confirmed heap-use-after-free; non-atomic transitions; missing state validation — a delayed authorization response resurrecting `authorized` after RemoteStop, reproduced on a Raspberry Pi at 30/50/70 ms with the paper's own caveat that the trigger needs the MQTT/API plane, not CSMS alone). Both lanes' #54 feeds agree: the trust-chain concept now has a measured deployment baseline (the first hop mostly absent), its strongest structural claim (station identity unverifiable by design) confirmed from both directions, the encryption≠binding distinction, and a new endpoint layer (authorization finality as an implementation invariant). Lane A also flags that Plug-N-Pwned's landing meets the mining pass's separate declined "OBD-II dongle bridge" candidate's revisit trigger (load-bearing paper at full) — a parent-level call, recorded here and in the batch report, not filed. Reciprocation on the Losing the Car Keys, OCPP concept, and can-injection pages. Research notes: kb-work/joyride-12-batch9-notes-{a,b}.md.

## [2026-11-01] deepen | #12 batch 10: SoK/systematization cluster to full

Six papers to full depth. **Kicking CAN** (Serag et al.; read from arXiv:2510.02960v5, the NDSS 2027 proceedings version — the stub's "2025" is the arXiv v1 date): 150 papers systematized; three attacker archetypes; only two root causes unique to the CAN family (R4 error handling, R6 bit sampling) and no defence-gap cause unique to CAN; availability is the most exposed element bus-wide; replacing CAN does not fix it (CAN FD inherits everything; even an ideal bus leaves 6/14 attacks standing). Its printed DOI (10.14722/ndss.2027.230993) has **no Crossref record yet** — re-verified firsthand for this batch (HTTP 404); the page reports it as printed-in-paper, explicitly not Crossref-verified. **Stealing Cars** (Bianchi et al., VehicleSec 2025, no DOI): 35+ attacks, 13 defences, five classes; the bleakest finding is A3 — **none of the thirteen published defences is deployed in a real system** (an inference from public information, carried as such). One divergence is flagged on the page, not harmonized: the SoK calls Wouters et al.'s Model S break "DST80", while the KB's own Fast, Furious and Insecure page (from the TCHES full text) records DST40 — the page follows the primary paper. Its §5.3 supplies #55's family with a primary-sourced taxonomy (RollJam / RollingPwn / RollBack counter-state mechanics; Garcia's counter-window attack; the designed-in tolerance window as attack surface), and its landing formally meets the mining pass's immobilizer-crypto DECLINE revisit trigger — the lane's recommendation, recorded here: re-decide; if it converts to an ADD, scope it to the cross-cipher *technique* taxonomy and sequence it after #55 and #61. **SecV** (Kayondo et al., NDSS 2026, DOI 10.14722/ndss.2026.240106 Crossref-verified): TEE+HSM runtime provenance for EVN→IVN control traffic — "Uptane secures delivery; SecV secures provenance of live control traffic" — 6.5% geomean overhead on S32G3 hardware; the Ethernet path is a *proposed* redesign, not measured, and the page says so. **Zhang sensor SoK** (arXiv:2509.11120, no DOI — verified absent): SEPG error-propagation graphs over 121 papers; only 4/59 detection/localization attacks evaluated under fusion; 12 overlooked vectors, PoCs dataset-level only. Its §VII "38 categories" vs Table IV's 34 inconsistency is preserved on the page. **Khan Next Frontier** (EuroS&P 2026, pp. 281–300, DOI 10.1109/EuroSP68448.2026.00028 Crossref-verified — the stub undersold it as arXiv-only): 48 studies; input-level 41/48, fusion-stage 6/48, ~75% no/narrow defence; its PoC (phantom pedestrian 0.74 vs 0.43) is a simulation of sensor *outputs* and the page carries the paper's own physical-limitations list so the figure cannot be quoted beside physical results. With both SoKs full, the deferred AV-perception concept's systematizing base is complete (lane B's mapping: layer model from Zhang, prevalence counts from Khan; the concept stays downstream of #59). **DefenseWeaver / Automating Function-Level TARA** (Yang et al., NDSS 2026, DOI 10.14722/ndss.2026.231408 verified two ways): LLM function-level TARA — OpenXSAM++ atoms, three agents, LoRA-for-generation/RAG-for-scoring split with a stated failure case; 11 pen-test-confirmed paths in four anonymized projects. Its feed revises #56's scope at build time: add the vehicle-vs-function granularity axis (the BCM A/B pair) and make automation a three-pole spectrum. Reciprocation on the autotara, avcdl, CANOX, CANvas, key-fob-relay, and IVI-update-trust pages. Research notes: kb-work/joyride-12-batch10-notes-{a,b}.md.

## [2026-11-01] deepen | #12 batch 11: keyless-entry + localization clusters to full

Four papers to full depth. **My Other Car Is Your Car** (Wouters, Gierlichs & Preneel, TCHES 2021(4), DOI 10.46586/tches.v2021.i4.149-172 Crossref-verified): the Model X break — the cryptography (EAL5+ Secure Element) is never attacked; the CC2541 asked the SE to verify the fob firmware signature and **ignored the SE's error status words**, so arbitrary firmware ran, the APDU blocklist was patched out, and unlock tokens were spent at will; the pairing protocol's second flaw is structural (provisioning certificates are never sent to the car, so provisioning is skippable — a simulated-SE fob pairs to any car). Classed on the page as *enrolment abuse*, a third outcome beside relay and cloning. Tesla's 2020.48 fix works by honouring the check that existed all along; the pairing and wake-up flaws were not fixed in that update. The stub's "firmware downgrade" wording is imprecise vs the paper's unauthenticated-update mechanism — summary preserved verbatim per house rule, body follows the paper. **RollBack** (Csikor et al., Black Hat USA 2022 / ACM TCPS 2024, DOI 10.1145/3627827 Crossref-verified; page follows the arXiv text, journal version paywalled): the resync state machine exactly as documented (single window <16; double window storing counter l, resync only on l+1; blocked beyond), the variant space (#SIGNALS 2/3/5, strict/loose, 5 s/8 s/unbounded), the full Table 2 record including the negatives (TI-based Toyotas uniformly immune; two NXP systems immune — a receiver-implementation property, not a rolling-code universal), ~100-day-old signals validated, instruction-agnostic with re-locking, and the KeeLoq learning-process root-cause hypothesis carried **with the paper's own five objections** — NXP PSIRT confirmed receiver-side vulnerability, mechanism unproven. This removes #55's caveat: its resync-abuse member now rests on the primary paper, not tool pages and secondary accounts. **Drift with Devil** (Shen et al., USENIX Security 2020, no DOI): MSF localization under GPS spoofing — the baseline is genuinely reassuring (71% of upper-bound windows under 50 cm) until the **take-over effect**: in unconfident periods the state migrates until truthful LiDAR measurements are the rejected outliers and spoofed GPS is the only source; FusionRipper ≥97% off-road at a 2-minute window; offline profiling recovers mid-80s at half a day's cost. **All Your GPS** (Zeng et al., USENIX Security 2018, no DOI): stealth via route-shape matching — a ghost location whose route reproduces the victim's turn pattern, so every instruction is physically executable; wrong-way routes for 599/600 trips; 38/40 study participants fooled through all rounds, the two detectors catching exactly the inconsistencies the paper's §8 names as the promising defence channel (vision cross-checks). The paper's intro (1,547 routes/trip) vs §6.2 (335/3,507) discrepancy is flagged, §6.2 used. Lane B's #59 feed qualifies the concept's "defences are physical" framing: GNSS has no conditioning-chain fix (the flaw is the unauthenticated civilian signal design), and Shen shows the deployed estimator-level defence *becoming* the attack mechanism — the feed proposes a third axis for the build (where the defence sits: conditioning chain / estimator / human operator). Reciprocation on the Stealing Cars, Zhang SoK, and key-fob-relay pages. Research notes: kb-work/joyride-12-batch11-notes-{a,b}.md.

## [2026-11-01] deepen | #12 batch 12 (FINAL): RP², CANHUNTER, brake ECU, thermal perception to full

Four papers to full depth — **#12 is complete for every writable paper: 64 of 65 at full or deep; only Petit & Shladover (paywalled, IEEE) remains at stub by deferral.** **RP²** (Eykholt et al., CVPR 2018, DOI 10.1109/CVPR.2018.00175 Crossref-verified; read from the arXiv v5 author version — its title differs, "Models" vs the published "Visual Classification", recorded on the page): the founding physical adversarial example — expectation-over-transformations optimization, graffiti stickers hiding "in the human psyche", 100% stationary / 84.8% drive-by. Its page carries the downstream verdict as a labelled later measurement: Wang et al. 2023 reproduced it at 71.2% component ASR (strongest of three) and found **zero** system-level violations — the two pages are framed as a pair. **The Heat Is On** (Bhupathiraju et al., NDSS 2026, DOI 10.14722/ndss.2026.230330 Crossref-verified): three vulnerabilities in the thermal image-formation pipeline — equalization degeneracy (genuine pedestrians fade), calibration poisoning (artifacts that *grow after the attacker leaves* — the corpus's first stateful, delayed physical-channel effect), and structure-preserving lens ghosts — all evaluated under RGB-thermal fusion, with three pre-model defences. Its #59 feed spans both of the concept's modes and adds *image-formation processing* as a conditioning stage; natural triggering (sunlight, exhausts) makes its security and reliability claims coincide. **CANHUNTER** (Wen et al., NDSS 2020, DOI 10.14722/ndss.2020.24231 Crossref-verified): 182,619 commands with semantics for 360+ models recovered from companion apps alone — backward slicing + Frida forced execution — and the ecosystem asymmetry (dongle apps construct commands in the clear; IVI apps send interpreted strings). Its feed: the signal/DBC-RE DECLINE stands (CANHUNTER recovers whole commands, not signal structure); what it ripens instead is an unfiled neighbouring candidate (command-knowledge acquisition/exposure), currently below the multi-page bar. The draft follows the proceedings PDF's 236 apps, not the web abstract's 253. **Reversing a Brake ECU Firmware Update** (Gardiner, VehicleSec '26, pp. 389–408, **no DOI**; detail from the author's expanded Black Hat USA 2026 whitepaper "Reversing a Recall" v0.1 — the proceedings PDF itself was not separately read, flagged in the research notes): the Bendix EC80 recall patch was pure *deletion* of J1587 PID processing on J2497, silently fixing a bench-verified stack-overflow RCE, a hardcoded access code, and two theoretical write-where primitives, all validated in-motion on two trucks — delivery worked, *transparency* failed (no CVEs, no advisory; ≈310k of ≈450k units updated). The page withholds all payload bytes, trigger strings, and the access code, per KB practice. Its #48 feed adds the paired-acquisition discipline (both patch sides, different channels, different coverage), a negative-capability gate (no upload service, *proved* by reconstructing seed/key in closed form), and BDM as a named channel with its precondition explicit (read-out protection supported but not enabled). Reciprocation: Wang page. Research notes: kb-work/joyride-12-batch12-notes-{a,b}.md.

## [2026-11-01] deepen | #13: all 51 pointer pages to brief depth

Books (12), Datasets (12), Conference Presentations (14), Learning Resources (7), and Related Awesome Lists (6) moved from stub to `brief` — the shortest authored tier: one orientation block (who it is for, what you actually get, caveats), status verified against a primary source, outbound link checked, no how-it-works section. AGENTS.md now carries the brief definition from this issue. Notable verification catches: the "What is Automotive MACsec?" stub's link actually resolves to Technica Engineering's sequel video "What is Automotive MKA?" — the page says so openly rather than repeating the list title. Statuses were evidence-based, not defaulted: datasets split between `published` (finished archival releases — Zenodo records, HCRL deposits, ROAD under CC BY), `active` (Cross-Vehicle Generalisation Benchmark), `maintenance` (CAN-MIRGU), and `archived` (SynCAN — ETAS has formally archived the repo); learning/list pages likewise split across active/maintenance/published, with two held at `unknown` where liveness could not be evidenced (Automotive-Networking-Security, OpenGarages — both sites live, neither publishes dates or a maintainer). The Wiley book pages were corroborated via catalogue records after wiley.com refused the fetcher (403) — noted on the pages' sources. Three DEF CON 33 talks' decks returned 403 to the fetcher; those pages rest on the official schedule descriptions and companion material, flagged in the research notes. Ingest preserves brief bodies like full ones (verified: 0/0/0 twice). Research notes: kb-work/joyride-13-{books,datasets,talks,learn}-notes.md. With #12 and #13 both landed, every page in the KB is now authored at its honest depth except the one deferred paper (Petit & Shladover, paywalled).

## [2026-11-01] concept | #42: diagnostic-service abuse

New concept page synthesizing the KB's full paper pages: the diagnostic service set as the vehicle network's highest-privilege surface, organised into four failure modes — ungated services (the Prius's unrestricted active tests; the Escape's sessionless engine-kill RoutineControl; Koscher's BCM, where none of fifteen DeviceControl effects required the key), unenforced state/session rules (disable-communications accepted while moving, against the standard's own rule), the service as execution path (the PAM's magic-header download called as code; Beneath the Bonnet's secondary-bootloader pattern; Simos18's undocumented routine as boot-stage confusion), and diagnostics as silencing (the Jeep's parking-assist module muted before impersonation) — with Miller & Valasek 2015's low-speed gating carried as the counter-case where enforcement worked. Koscher's DeviceControl is kept as the proprietary service its paper names it, not re-labelled a UDS service ID. Seed/key weakness stays on the uds-seed-key page, cross-linked not duplicated. Related reciprocated on the seven evidence pages.

## [2026-11-01] concept | #43: CAN availability and denial of service

New concept page: the removal half of the bus attack surface, organised by mechanism — priority-arbitration flooding (the ID-0000 flood; Wolf 2004 named the asymmetry in the first survey generation), fault-confinement abuse (the bus-off attack and its error-frame-interruption successor; CANOX's systematisation; CANflict's peripheral route), physical-layer dominance (Koscher), and suppression of the genuine sender (diagnostic silencing; SOME/IP's forged Stop Offer as the Ethernet parallel). The shared structural claim is stated plainly: message authentication verifies received frames and cannot answer attacks that ensure no genuine frame is received — the Kicking CAN SoK's grading of availability as the bus's most exposed element is the corpus-level support. Answers in the corpus are detection (CANter; the Jeep's incidental conflict detection) and segmentation, not prevention. Impersonation stays on can-injection; the theft-injector flooding case is cross-linked, not duplicated. Related reciprocated on nine evidence pages.

## [2026-11-01] concept | #44: in-vehicle intrusion detection and ECU fingerprinting

New concept page collecting the bus's defence literature, previously scattered as mitigations inside attack pages. Organised by observable signal — timing/frequency (Miller & Valasek's 2013 primitive; CANter), transmitter clock skew (CIDS's canonical attribution result; CANvas's dual use; the period-dependence limit from Kicking CAN), analogue voltage signatures (VIDEN; DUET's demonstrated evasion carried with its qualifications), and learned traffic models (GIDS, with the claim-vs-table discrepancy its page flags; the ROAD guide's five-family taxonomy and dataset audit; the real-world applicability study) — and split throughout by the detect/attribute line: fingerprinting is attribution technology, most detectors only detect, and the response options all need the attribution. The V2X contrast is drawn explicitly (misbehavior detection has an authority with a revocation act; a bus detector has nobody to revoke its own brake controller). Per the issue's done state, can-injection's IDS mitigation bullet is shortened to a pointer here. Related reciprocated on ten pages.

## [2026-11-01] concept | #45: CAN message authentication — the retrofit design space

New concept page comparing the corpus's two complete academic CAN authentication designs and the standardised answer on the axes their papers expose: freshness (vatiCAN's trusted nonce-distributor service vs LeiA's in-identifier epoch/counter vs SecOC's managed freshness value), key scope (per-ID group keys vs pairwise per-ID keys vs OEM-provisioned HSM keys), frame cost (a second frame per message vs identifier/payload bits vs truncated MAC bytes), failure semantics (alarm-and-error-state vs configurable drop-or-flag vs drop), and evidence type (measured prototype vs UC-model proof with no implementation — LeiA's page states that plainly — vs a deployed standard whose public record is specification text). The two shared limits are stated as the page's close: authentication does not address availability attacks (cross-linked to the can-availability concept, whose "filed companion" wording now links here), and a fully compromised legitimate sender defeats every symmetric design — the gap VulCAN's authentication-plus-isolation design addresses, with its attestation-server half design-only. Per the issue, can-injection's SecOC bullet is now a pointer here; the SOME/IP concept keeps its Ethernet-side SecOC boundary. Related reciprocated on five pages.

## [2026-11-01] concept | #48: firmware acquisition — the read-side channels

New concept page, the read-side counterpart to the update-trust concepts: the channels by which the corpus's firmware images were obtained, organised by precondition and yield — diagnostic transfer (pq-flasher's CCP dumps, ConeScan's J2534 path; gated by seed/key, yield curated by the diagnostic surface), factory bootstrap loaders (TC1791 CAN BSL; the 32-bit boot password as the whole gate; full flash including the boot region diagnostics withhold), bench extraction (the brake-ECU paper's BDM dump — S12X read-out protection supported but not enabled — doubling as runtime probe and back-flash path; secoc-key-extractor as the enabling-prior-step pattern), captured-session reassembly (uds-firmware-extraction; no live vehicle, but the capture holds only what the updater wrote), and update-package decryption (VW_Flash's ODX extractor). The cross-channel findings are stated: gates concentrate on the cheap channels while log/package channels shift the security question to the distribution chain; yield and precondition trade off; and the acquisition channel is every firmware result's sampling frame — the brake-ECU differential needed capture and dump precisely because their coverage is complementary and opposite. Related reciprocated on eight pages.

## [2026-11-01] concept | #49: bootloader stages and bootstrap entry

New concept page on the boot chain the firmware corpus documents: silicon-vendor ROM bootstrap (TC1791 CAN BSL — immutable, pin-entered, its 32-bit password a lifetime property of the silicon), supplier bootloader (Simos18's locked ASW stage undermined by the resident weaker SBOOT, reachable by a by-design PWM pin signal and an undocumented UDS routine, its password recoverable through a CRC bounds-check flaw; VW_Flash productising the entry-plus-recovery chain), and application-stage update paths as execution hooks (the Toyota EPS RAM-upload path in secoc-key-extractor). Entry modes collected (hardware state, diagnostic routine, update path, credential recovery), and the composition failure stated: per-stage credentials provisioned by different parties share no strength floor, so the chain's security is the minimum over stages while the defender must hold all of them — the boot-side mirror of the multi-level collapse on the diagnostic-service abuse page. Boundaries stated explicitly per the issue: the UDS routine is a diagnostic service but its consequence (stage transition) belongs here; secure firmware updates verifies arriving images downstream of the chain this page audits. Related reciprocated on six pages.

## [2026-11-01] concept | #50: simulation and test doubles

New concept page: the corpus's simulation layer organised into four fidelity rungs — virtual-bus node simulation (ICSim; BUSMASTER's rest-bus mode; CANdevStudio), recorded-behaviour replay (UDSim's learn-then-simulate loop; uds-server), declarative ECU doubles (doip-sim-ecu-dsl), and physical miniature networks (RAMN), with Veins/VaN3Twin/F2MD as the network-scale V2X counterpart. Each rung carries its documented fidelity limit: no physics below the frame on a virtual bus; a replay double cannot invent unseen behaviour (fuzzing it explores the recording, not the ECU); a declarative double tests clients against the specification, not ECUs against reality; a bench's message set is no production vehicle's. The page names why the corpus routes through doubles (safety, repeatability, access) and the ladder posture — develop low, validate high, name the rung in the claim. The evaluation's recorded caveat (weakest ADD on falsifiability — an ecosystem fact) is carried on the page itself. Related reciprocated on seven tool pages.

## [2026-11-01] concept | #51: protocol-aware diagnostic fuzzing

New concept page, written from the corpus's strong instances as its filing required (several pages' fuzzing claims are thin or aspirational — the page says so). The organising claim: frame-random mutation finds disruption but cannot reach the deep diagnostic states, which are gated behind session management and SecurityAccess — so the strong fuzzers are distinguished by grammar- and state-aware generation (service/DID/routine grammar models; replay-mutation inheriting validity from recordings) and by harness discipline (session keep-alive, per-target seed/key implementations, crash-state recovery). Oracles collected: liveness, negative-response anomalies (including the state-enforcement refusals the specification promises — the gaps diagnostic-service abuse catalogues), state leakage, and cross-version differentials; a good campaign's output is a divergence map, not a crash log. The inverted case (simulated ECUs fuzzing testers) is scoped in briefly. Cross-linked to diagnostic-service abuse (surface vs method) and the simulation page (rehearsal doubles). Related reciprocated on seven pages.

## [2026-11-01] concept | #52: the calibration plane (XCP/A2L)

New standalone concept page (the issue left standalone-vs-fold open; standalone chosen because the plane's trust model is distinct, and the page records that reasoning). XCP as the development plane that survives into production: memory semantics instead of diagnostic services (raw address access, calibration-page switching, DAQ), gated per-resource by its own seed-and-key; A2L files as sensitive unauthenticated metadata that turn byte access into named knobs (pyA2L); the differences from the diagnostic plane (granularity of effect, development provenance as inheritance rather than decision, the calibration toolchain's key-DLL ecosystem); and the composition case from Beneath the Bonnet, where diagnostic services download the XCP stack into RAM — the planes compose rather than compete. Tooling posture recorded: CaringCaribou's XCP discovery/dumping module and AutoFuze's XCP fuzzing path make a live XCP slave a checklist item on modern ECU audits. Related reciprocated on six pages.

## [2026-11-01] concept | #53: secure-firmware-updates gains the checksum worked instance

Surgical update per the mining pass: the concept already carried the general point (checksums are algebraically recomputable; Simos18's CRC bounds-check flaw) but not the flashing layer's evidence. New subsection "The flashing layer: checksum repair as routine" adds: pq-flasher's patch-then-fix-checksums pipeline; VW_Flash handling the ECM2→ECM3 monitoring checksums as a routine step (a watcher checking checksums detects only flashers who skip it); and CVN correction — the Calibration Verification Number regulators read is itself algebraically rewritable via medc17-checksum-tool, so even the type-approval identifier can be made consistent with modified software. Cross-linked to the IVI update-trust page's integrity-without-authenticity class without duplicating it, as scoped. pq-flasher and vw-flash joined the concept's related and page list; reciprocated.

## [2026-11-01] concept | #54: the EV–EVSE charging trust chain

New concept page for the vehicle↔charger link (ISO 15118 / DIN 70121), the companion the OCPP concept (charger↔backend) lacked. Organised as a chain of three independently failing links, each anchored on a measurement or demonstration at full depth in the KB: association (SLAC pairing is unauthenticated and radiated beyond the cable — Losing the Car Keys recovered the NMK from plaintext SLAC in 31 of 54 observed sessions; Brokenwire starves the same medium by preamble), transport (TLS specified but measured absent — Current Affairs' census of 325 chargers: 12% offer TLS, 6% compliant, zero mutual TLS, zero ISO 15118-20; DIN 70121 has no TLS at all), and Plug & Charge authorisation (chain validation, revocation, and session binding as separate links — Charge It to My Neighbor relayed three messages to bill a victim's contract with every signature valid, because the PnC signature covers the challenge alone). The chain property stated: partial security composes badly, and a claim naming one link's status covers a third of the chain. Related reciprocated on seven pages.

## [2026-11-01] concept | #55: rolling-code failure classes

New concept page for the third RKE attack family — neither relay (live extension) nor key recovery (cloning), but attacks on the freshness machinery: static/harvested codes (RollJam's jam-and-bank; Lock It's checksum-byte selective jamming), resynchronisation abuse (RollBack's time-agnostic replay driving the resync machine backwards — receiver-implementation property, TI uniformly immune; Rolling-PWN as the Honda instance), window and counter brute-force (flipper-arf, KAT; the acceptance window as the attacker's search bound), and desynchronisation as effect (VW-4's counter-behind blocking rule letting an attacker lock the genuine fob out). The unifying claim: rolling codes relocate trust from the code's secrecy to the receiver's counter state, and windows/resync/blocking rules are that state's attack surface. The issue's stale caveat is discharged on the page: the RollBack paper reached full depth in the papers campaign, so the class rests on it directly. Stealing Cars SoK supplies the taxonomy alignment and the undeployed-defences baseline. Related reciprocated on six pages.

## [2026-11-01] concept | #56: TARA methodology — the artefact chain

New concept page, the KB's first methodology (not mechanism) concept, written to the falsifiable-synthesis standard its evaluation demanded. The ISO/SAE 21434 artefact chain stated whole (item → assets → threat scenarios → attack paths → per-step feasibility composed into path feasibility → risk → treatment; UN R155 Annex 5 as the shared key), with the KB's Security Analysis pages placed as its layers: threat taxonomy (Automotive Threat Matrix), system modelling (the NCC template's DFD/STRIDE generation), automation across the three-pole spectrum the batch-10 feed added (manual expert; AutoTARA's MAL graph simulation with CTSA/CRRA; DefenseWeaver's function-level generation — the granularity axis the issue's scope revision required — with its QNX failure case kept; Security AutoDesigner as the commercial pole), and lifecycle embedding (AVCDL). The chain's end stated: a TARA selects treatments (e.g. Uptane for the update path) but does not contain them; granularity mismatch and model-reality gaps carried as its supported failure modes. Related reciprocated on six pages.

## [2026-11-01] concept | #57: IVI runtime privilege and service exposure

New concept page, the runtime companion to ivi-update-trust: IVI trust failures that are not on the update path. Anchor case is the BYD Dolphin DiLink assessment's three sequential boundary failures — vehicle permissions declared at normal protection level, a client-side check with an auto-granting override, and 13+ root services accepting Binder calls from the shell UID, with a factory debug app in the same image — composing to unprivileged-shell-to-CAN reach. Supporting instances: MMI 3G's manufacturer-provided SD script-execution mechanism (designed-in runtime surface) and the Q50's stock USB media-watcher parsing untrusted packages at service privilege. The unifying claim: IVI platforms inherit a general-purpose OS privilege model whose documented failures are places the model was declared but not enforced, with enforcement living one layer away from the resource it guards. The evaluation's weakest-ADD marking is carried on the page, with its relative brevity stated as an honest reflection of corpus depth. Related reciprocated on four pages.

## [2026-11-01] concept | #58: v2x-credential-management gains pseudonym change strategies

Surgical update per the mining pass (the standalone change-strategies concept was declined; the gap closes here). New "Pseudonym change strategies" section synthesises the Petit/Schaub/Feiri/Kargl survey's taxonomy — periodic, random/distance-based, silent periods, vehicle-centric context-aware, density-based/cooperative and mix-zones — as bets about which linking signal (timing, position, trajectory continuity) the change breaks, against the issuance design space the page already covered. Two bindings stated: change strategies consume the ticket supply at different rates (an issuance input, not a detail), and change policy is misbehavior detection's starvation problem from the other side — F2MD's report-count finding is the taxonomy meeting the authority loop. The survey page's full depth (papers batch 5) cleared the build gate; related links between the two pages were already reciprocal and are unchanged.

## [2026-11-01] concept | #59: physical-channel sensor attacks

New concept page for the class that forges measurements, not messages. Two modes as filed — false-measurement injection (WALNUT's acoustic resonance through MEMS conditioning flaws; Illusion and Dazzle's optical relay; GNSS profiling attacks; the thermal camera's stateful, delayed calibration-poisoning) and channel saturation/blinding (Petit 2015's founding experiments; dazzle; the Heat Is On equalization collapse, which extends the exploited conditioning chain by an image-formation stage). The defence analysis adopts the batch-11 feed's locus axis — conditioning chain / estimator / human operator — with GNSS as the hard endpoint (the civilian signal is unauthenticated by design, no conditioning fix exists) and Drift with Devil's estimator defence becoming the attack mechanism as the axis's sharpest result. Boundaries kept: TPMS-class digital protocols and PKES relay excluded and cross-linked; camera adversarial patterns noted as a neighbouring class awaiting its own decision. The filing scope's stub-depth caveat for GPS/thermal is discharged: both reached full in the papers campaign. Related reciprocated on seven papers.

## [2026-11-01] concept | #60: the external attack surface and the telematics pivot

New standalone concept page (the evaluation's fold-into-can-injection alternative was not taken; the seam is written explicitly instead). Entry classes organised from the full papers: indirect physical media (Checkoway's media-parser vectors), service infrastructure (the wormable PassThru device — compromise once, inherit the fleet it services), short-range wireless (presence-free Bluetooth pairing; TPMS crossed by reception alone, yielding tracking before injection), long-range cellular/telematics (Koscher's dual-homed bridge; the Jeep arc as the completed pivot), and aftermarket owner-installed devices (Plug-N-Pwned's 77-dongle census — the category, not a vendor, is the problem). The joint pattern stated: connectivity units are simultaneously the most externally exposed and the most internally privileged components in the vehicle. Non-injection outcomes covered (tracking, exfiltration, C2 residency) since the bus-side concepts price only actuation. The seam: can-injection owns bus-side access paths, this page owns the boundary before the bus; IVI update trust cross-linked as the neighbouring special case. Related reciprocated on six pages.

## [2026-11-01] concept | #61: shared, default, and global secrets — the break-once pattern

New concept page, the concept queue's last build. Four failure shapes collected across the full paper pages: the global master key (VW Group RKE — sound AUT64/XTEA behind one worldwide key, ~100M vehicles from one extraction), the per-type shared secret (Beneath the Bonnet's diagnostic ciphers, with the level collapse compounding it), the unchanged default (Hitag2's datasheet password in at least half the tested cars; Megamos's known default PIN; Foster's fleet-wide shared root SSH key), and the constant/predictable challenge (the PAM's constant 11 22 33 seed; Koscher's part-number-wide telematics challenge/response). The fleet arithmetic stated: the attacker pays extraction once per scope and amortises over every unit in it — which is why these failures outrank cipher breaks in real-world consequence. Counter-designs are the corpus's own: per-vehicle/per-ECU diversification, V2X's per-device credential architecture, Uptane's per-vehicle metadata binding. The diagnostic instance stays on uds-seed-key, cross-linked not duplicated. Related reciprocated on six pages. With this landing, the 16-item concept queue from the pilot evaluation and the corpus-wide mining pass is fully built: 25 concept pages.

## [2026-11-02] adopt | OpenShelf spec 1.4 adoption: uid backfill + restamp

Minted the KB `uid` and a `uid` for all 257 pages with `openshelf uid`
(the spec 1.4 adoption path, SPEC §4.1), restamped kb.yaml
`openshelf: "0.1"` → `"1.4"`, and taught tools/ingest.py the uid
lifecycle: mint on stub creation, preserve verbatim on rewrites.
Gates: ingest ×2 idempotent (0/0/0), `openshelf lint --strict` clean;
wiki diff is exactly one added `uid:` line per page.

## [2026-11-02] closeout | Research Papers campaign closed: 64 of 65 at full/deep (#12)

Issue #12 closed as deferred by the owner's decision. Every writable
Research Paper is at full depth (Koscher 2010 at deep); the sole
exception, Petit & Shladover 2015 (DOI 10.1109/TITS.2014.2342271),
stays at stub — the IEEE full text is paywalled, no open copy exists
(re-verified 2026-11-02 via Unpaywall, OpenAlex, Semantic Scholar),
and a full page is not written from secondary sources. Reopens if a
legitimate full text surfaces; the batch-5 attributed draft is
preserved in the research notes. The KB now has no open issues.

## [2026-11-14] edit | Scrub maintainer first name from two pages

Owner direction: public KB pages carry the hexsecs handle only, never the
maintainer's first name. wiki/canarchy.md and
wiki/awesome-embedded-security.md both named the maintainer in prose; both
now attribute to hexsecs, and the canarchy page keeps its
maintainer-interest note in handle terms. No other page named the
maintainer (full-KB sweep, 2026-11-14).

## [2026-11-14] edit | Ownership sentences removed entirely (owner revision)

Follow-up to the entry above: the owner revised the direction — the
ownership sentences on wiki/canarchy.md and
wiki/awesome-embedded-security.md are removed entirely rather than
re-attributed to the handle. The canarchy page keeps its plain author
credit.

## [2026-11-16] tooling | link_mine.py + concept_scan.py: cross-link pass for the whole KB

Ported the link miner from the embedded KB and ran it in fill +
reciprocate mode: the 21 stub pages that carried no `related:` now
have mined sets (eight hand-curated where venue-token matches made
the raw sets a Car Hacking Village clique rather than topical
links), and 358 one-way links in the hand-built graph were completed
reciprocally — house practice is that a link runs both ways, and
30% of the graph's edges didn't. Four list entries whose pages had
never been ingested (bypassing-debug-password-protection-on-the-
rh850-family, fleet-cyber-challenge, openvehiclediag, vasp) were
created by the sync and mined in the same pass. Authored pages'
existing sets were preserved verbatim and in order; the miner only
appended. Gates: ingest x2 idempotent (0/0/0); lint warnings are
the pre-existing duplicate-source ones, untouched by this change.

## [2026-11-16] scan | First concept scan: no new candidates filed

tools/concept_scan.py over 250 entity pages / 25 existing concepts.
Top recurring themes are venue tokens (filtered into the tool's
GENERIC list with this entry), corpus-generic nouns, facets (dbc,
doip, v2x), or themes existing concepts already own (UDS →
diagnostic-service-abuse; CCS charging → charging-trust-chain).
No filings; the weekly scan resurfaces themes as the corpus grows.

## [2026-11-17] campaign | Zero-stubs deepening campaign begins (local branches)

Owner direction: promote all 26 stubs plus six high-centrality brief pages
(car-hacking-dataset, road, the J1939 transport-protocol talk,
car-hacking-village, can-train-and-test, the-car-hacker-s-handbook) to
`depth: full`; the other 45 briefs stay the intentional pointer tier.
All work is local — feature branches in worktrees, gates green, no push.

Wave 0 (mechanical, verified before integration):
- chore/dedupe-related `7f4f4a8` removes 198 duplicate `related:` blocks
  across 156 pages (all blocks byte-identical; deletions only).
- fix/linkmine-related-dupes `ee787aa` stops `write_page()` re-emitting
  `related:` on every matching line; 4 regression tests.
- tool/link-check `8d8774f` adds `tools/link_check.py` (stdlib, --json)
  for broken body links, unresolved `related:` slugs and reachability;
  8 regression tests. Real-KB scan: 0 / 0 / 0.
All three merged into deepen/campaign-2026-11 before content work.

Slice 1 (`558de50`): can-playground, canexplorer, pycangui and
openvehiclediag promoted stub -> full from upstream READMEs and GitHub
API status (checked 2026-11-17), with reciprocal `related:` already in
place. Over-long restored `summary:` lines kept verbatim from HEAD.

## [2026-11-17] deepen | Slice 2: tools and hardware interfaces (6 stubs -> full)

doggie, linusbconverter, zephyr-reference-ecu, idrive7-8-ssh-root, ocppuzz
and vasp promoted stub -> full from upstream READMEs and GitHub API status
(checked 2026-11-17), keeping uid/summary/related verbatim. Status values:
active for the four live projects, maintenance for doggie (last push
2025-10-27), archived for vasp (owner-archived, 2023). Safety notes call out
evilDoggie's destructive bus primitives, the MGU flash wiping coding and
Digital Key pairings, and OCPPuzz's LLM-derived oracle. Gates after the
slice: ingest x2 idempotent, lint clean, link checker 0/0/0, tests pass.

## [2026-11-17] deepen | Slice 3: firmware, debug and DEF CON talks (4 stubs -> full)

bypassing-debug-password-protection-on-the-rh850-family,
fleet-cyber-challenge,
automotive-flash-bootloaders-exposing-automotive-ecu-updates and
abusing-can-bus-protocol-specification-for-denial-of-service-in-embedded-systems
promoted stub -> full. Primary sources: Quarkslab's March 2026 RH850
fault-injection post (crowbar glitch of ISOVCL, power-analysis trigger,
ChipWhisperer Husky vs Pico Glitcher), NMFTA's own Fleet Cyber Challenge
page, and the DEF CON caption transcripts for Lapczynski (bootloaders,
UDS 0x27/0x34/0x36/0x37 and the OTA attack surface) and Petran (CAN DLC
0xF overflow into an 8-byte buffer, NXP board and Tesla Model 3 NFC
security controller). Status: published for the three articles/talks,
active for the NMFTA lab. Safety notes cover physical ECU modification,
flash wiping coding and Digital Key pairings, and the DoS-only impact of
the DLC overflow. Gates after the slice: ingest x2 idempotent
(0/0/0), lint clean, link checker 0/0/0, tests pass, diff check clean.

## [2026-11-17] deepen | Slice 4: research papers and the Ethernet reference (6 stubs -> full)

a-formal-security-analysis-of-can-xl, automotive-ethernet,
ble-theft-auto-..., hotwire-..., perspective-shift-... and
potential-cyberattacks-on-automated-vehicles promoted stub -> full from
primary sources: USENIX Security 26 / WOOT 26 / VehicleSec 26 official
abstract pages, the UCSD BLE Theft Auto project site and disclosure
timeline, UC Berkeley ITS's official abstract for Petit & Shladover, and
the Cambridge/Google Books listing for Matheus & Königseder. Two sources
were deliberately limited: the Petit & Shladover full text remains
paywalled, so that page is full-depth strictly from the primary abstract
with the limitation stated; the BLE exposure figures (1.4M systems in the
paper abstract, >2M vehicles on the project site) are attributed separately
rather than reconciled. Fixed two body links missing the .md suffix caught
by the link checker. Gates: ingest x2 idempotent, lint clean, link checker
0/0/0, tests pass, diff check clean.

## [2026-11-17] deepen | Slice 5: the last 6 stubs (all conference talks)

how-i-discovered-and-hacked-learning-codes-of-the-key-fob-of-a-car-assembled-in-my-country,
meet-salinas-the-first-ever-sms-commanded-car-infotainment-rat,
over-the-air-compromise-of-modern-volkswagen-group-vehicles,
pedal-to-the-bare-metal,
research-only-understanding-the-scope-of-automotive-cyberattacks-in-the-wild and
the-vehicle-may-be-sick-denial-of-diagnostic-services-by-exploiting-the-can-transport-protocol
promoted stub -> full. Primary sources: DEF CON 32 and DEF CON 26 Car Hacking
Village caption transcripts (Erazo key fob / Regalado Salinas RAT), the official
Black Hat EU 24 (VW MIB3) and Black Hat USA 26 (Tesla Wall Connector) slide
decks extracted with pdftotext, the USENIX VehicleSec 26 keynote abstract for
Savage, and the official escar USA 2026 slides for the ISO-TP DoS work. Auto-
generated caption transcripts are flagged as such, and each page states what
was not independently verified. Scope limits preserved: the VW and pedal pages
keep the speakers' own "lab only" / coordinated-disclosure caveats; the Savage
page records that it is an abstract-based summary of a keynote. Fixed one body
link missing the .md suffix. Gates: ingest x2 idempotent (0/0/0), lint clean,
link checker 0/0/0, tests pass, diff check clean. ZERO STUBS after this slice.

## [2026-11-17] deepen | Slice 6: six high-centrality briefs -> full

car-hacking-dataset, road,
expanding-the-attack-scenarios-of-sae-j1939-..., car-hacking-village,
can-train-and-test and the-car-hacker-s-handbook promoted brief -> full.
Primary sources: the HCRL Car-Hacking Dataset page and Lampe & Meng's arXiv
survey of datasets (which supplies the parked-vehicle caveat and records a
Hyundai-vs-Kia vehicle discrepancy that is now flagged rather than silently
resolved); the ROAD project site and the PLOS ONE companion paper DOI; the
Zenodo deposit for the J1939 paper with the full PDF extracted via pdftotext
to name all 14 scenarios and the 11/14 success count; the Car Hacking Village
events page (501(c)(3) EIN, 2025-26 calendar); the can-train-and-test arXiv
paper for file counts, nine attack types and the four known/unknown splits;
and the OpenGarages handbook page for the CC BY-NC-SA licence and contents.
These were the six briefs named in the campaign brief; all remaining briefs
stay at pointer tier. Gates: ingest x2 idempotent (0/0/0), lint clean, link
checker 0/0/0, tests pass, diff check clean.

## [2026-11-17] audit | Crosslink coverage and concept-theme mining pass

Corpus-wide audit of the 255 entity pages and 25 existing concepts. Built
tools/link_audit.py (5 unit tests) to measure crosslink coverage alongside
link_check.py's validity gate and concept_scan.py's theme candidates.

Coverage before: 141/255 entity pages linked to any concept; two article-level
orphans (canalyse, owasp-automotive-security-cheat-sheet) had no inbound link
from another article; 30 theme candidates recurred across full-depth pages.

Concept verdicts (evaluation standard: corpus evidence, synthesis, overlap,
build readiness):
- ADD: dbc-semantic-layer (13 full pages), doip (11), iso-tp (6), j1939 (5),
  lin-bus (8). Each states a synthesis no entity page states — a DBC is an
  unverified claim the toolchain treats as fact; DoIP converts a physical
  access assumption into network reachability plus a new handshake; ISO-TP
  and J1939 transports are stateful attack surfaces, not pipes; LIN is
  trusted by topology, not authentication — with explicit boundaries against
  neighbouring concepts and counter-cases. Uids minted by `openshelf uid`.
- UPDATE: can-injection / external-attack-surface — OBD-II access-path and
  dongle material already covered there; reciprocated links added instead of
  a second page. uds-seed-key / diagnostic-service-abuse — UDS themes covered;
  new concepts link in rather than duplicate.
- DECLINE: venue/format labels (def con, black hat, ndss, ieee, vehiclesec,
  car hacking) are categories, not syntheses; iso/21434 and tara belong to
  tara-methodology; ccs/ocpp to charging-trust-chain and ocpp-charging-attacks;
  ids to in-vehicle-intrusion-detection and misbehavior-detection; keyless
  entry to key-fob-relay-attacks and rolling-code-failure-classes; socketcan,
  python-can and usb are technology labels rather than cross-cutting claims.

Reciprocated `related:` frontmatter and body links on all 40 entity pages the
new concepts draw on, added four inbound article links to each orphan, and
regenerated index.md through ingest. Coverage after: 163/255 entity pages link
to a concept, 0 article orphans, 14 one-way entity related pairs, all 30
concepts have >= 6 inbound links. Gates: ingest x2 idempotent, lint 0 errors,
link checker 0/0/0, 17 tests pass, diff check clean.

## [2026-11-17] hygiene | Crosslink hygiene: reciprocate related pairs and add concept hooks

Follow-up to the crosslink/concept audit. Two deterministic passes over the
255 entity pages and 30 concept pages:

1. Auto-reciprocated all 14 one-way entity `related:` pairs reported by
   tools/link_audit.py — the target page now links back to the source in both
   frontmatter and the body `## Related` section.
2. Added curated concept hooks to entity pages that linked to no concept,
   grouped by clear thematic fit: physical-channel-sensor-attacks (10 sensor /
   perception papers), in-vehicle-intrusion-detection (11 dataset / IDS
   entries), charging-trust-chain (8 EV charging entries), tara-methodology
   (6 standards / risk entries), external-attack-surface (11 remote-access /
   telematics entries), plus targeted hooks for firmware-acquisition,
   bootloader-stages, can-availability, calibration-plane, diagnostic-service-
   abuse, can-message-authentication, rolling-code-failure-classes, key-fob-
   relay-attacks, ivi-runtime-privilege, ocpp-charging-attacks, simulation-
   and-test-doubles and misbehavior-detection.

71 pages edited. Coverage: one-way entity related pairs 14 → 0; entity pages
with no concept link 92 → 28; orphans still 0. The 28 remaining unlinked pages
have no clear thematic hook and were left alone rather than force-linked.

Four pages (a-first-physical-world-trajectory-prediction…, a-survey-of-remote-
automotive-attack-surfaces, does-physical-adversarial-example…, robust-physical-
world-attacks…) moved a few tokens over the 2500-token soft `full` budget from
the added link (2501–2519). Accepted: the warnings are non-failing advisories,
lint reports 0 errors, and trimming researched prose to save 1–19 tokens would
degrade the content. Total warnings 50 → 54.

Gates: ingest ×2 idempotent, lint 0 errors, link checker 0/0/0, link audit
0 orphans, 17 tests pass, diff check clean.

## [2026-11-17] deepen | Brief tranche 2: six high-centrality briefs to full

Ranked all 45 remaining brief pages by inbound-link centrality (distinct pages
linking in, counting YAML related slugs and body links). Promoted the top
sourceable six from `brief` to `full`, keeping uid, summary, list_summary,
related, category, URL and status verbatim and adding a sourced "How it works"
section plus explicit limits:

- awesome-vehicle-security (5 inbound) — structure of the annotated README:
  Learn front door, language-sliced Software tree, untiered Hardware catalogue,
  and the Coordinated Disclosure subsection (GM/Stellantis/Tesla/ASRG/Zeekr).
- autohack (4) — multi-bus capture design, the two-file Zenodo delivery, the
  five-class attack taxonomy including UDS, and reconciliation of the licence
  observation (brief recorded none; current record shows CC BY 4.0).
- automotive-cybersecurity-engineering-handbook (4) — Google Books contents
  arc from E/E architecture to ECU-level controls, TARA chain and author's
  builder background; notes the unresolved ISBN and chapter-count deltas.
- owasp-automotive-security-cheat-sheet (3) — all five sections and the
  inline "what this does not do" limits; safety-failure framing.
- can-mirgu (3) — moving-vehicle capture, two-tree folder structure, the
  three attack directories and the role of Attacks_metadata.json.
- syncan (3) — signal-space schema, 10 IDs / 20 signals, four-file training
  concatenation, six test conditions and the all-IDs labelling rule.

Deferred the other high-centrality briefs (mostly books and forum/venue labels)
where a `full` page would have no accessible primary source beyond the already-
recorded publisher abstract, or where centrality came from list membership
rather than substantive reuse. The rank remains recorded for the next tranche.

Sources read 2026-11-17: the upstream READMEs for the four repo/list entries,
the OWASP Cheat Sheet Series master markdown, the Zenodo record and Google
Books. No archives downloaded, no vehicles or benches exercised. Gates: ingest
x2 idempotent, lint 0 errors and no new warnings, link checker 0/0/0, 17 tests
pass, diff check clean.

## [2026-11-17] navigate | Faceted indexes, concept map, glossary and maintenance queue

Added a second navigation axis without touching the flat page namespace or the
ingest contract. `tools/taxonomy.py` now holds the curated vocabularies: 27
cross-cutting facets, a 36-entry acronym/standard glossary, four concept
clusters and four reading paths. `tools/backfill_navigation.py` is an idempotent
one-off that wrote `facets:` to all 285 pages, `cluster:` to the 30 concept
pages, and normalised 68 inline `related:` lists into the block shape used by
the rest of the KB — no body, uid or date changed.

`tools/ingest.py` now generates and the L1 index now links:
`wiki/index-facet-*.md` (27 topic indexes with per-section browse lines),
`wiki/index-concept-map.md`, `wiki/index-glossary.md` and
`wiki/index-needs-attention.md` (17 unverified, 39 brief, 5 tombstoned; the
graph-orphan and stale-verification queues were empty at generation time).
The declared `sources: raw` path is now real: `raw/.gitkeep` marks the L3
staging directory, with its conventions recorded in README.md and AGENTS.md.

New `tests/test_navigation.py` covers facet classification, backfill
idempotence and taxonomy targets. Gates: ingest x2 idempotent, lint 0 errors
and no new warnings (54 pre-existing warnings), link checker 0 broken / 0
unresolved / 0 unreachable across 333 pages, 26 unittest tests pass.

## [2026-11-17] deepen | Concept hooks, two deep concepts, and the thin-full six

Three linked tranches landed together, closing the gap between the entity layer
and the concept synthesis:

- **Concept hooks** — 28 entity pages that previously linked to no concept now
  carry 47 new concept `related` links and a short `## Connections` section;
  the target concepts reciprocate. `entities_without_concept_link` is now 0.
- **Deep concepts** — `shared-and-default-secrets` (1,535 words) and
  `bootloader-stages` (1,611 words) moved to `depth: deep`, with checked
  sources, explicit limits and sibling links. Dead upstream URLs were kept and
  recorded rather than silently replaced with working mirrors.
- **Thin-full six** — `uds-firmware-extraction`, `python-doipclient`, `autopi`,
  `cantoolz`, `ecubus-pro` and `canmatrix` grew from 219–255 words to
  463–541 words of sourced how-it-works, still at `depth: full`.

Reciprocals were reconciled for every concept link added in this tranche, plus
the one new entity–entity pair the audit caught. Gates: ingest x2 idempotent,
lint 0 errors / 56 warnings (54 pre-existing; the two new ones are duplicate
source citations on the deepened concepts), link checker 0 broken / 0
unresolved / 0 unreachable across 333 pages, link audit 0 orphans / 0
concept-less entities / 0 one-way pairs, 26 tests pass, `git diff --check`
clean. Page uids, created dates and list provenance were preserved.

## [2026-11-17] verify | Resolve the 17 unknown resource statuses

Verified every `status: unknown` page against its live resource: GitHub
repository metadata (`pushed_at`, archived/disabled flags, open issues) for the
12 repos, direct HTTP for the three sites, CEUR-WS PDF download and title check
for CANter, and Crossref metadata for Chimaera (Springer's page was
bot-blocked; DOI record confirmed publication 2024-05-08).

Stamped `last_checked: 2026-11-17` and a `status_note` carrying the evidence on
all 17 pages: 4 active, 11 maintenance, 2 published. `unknown` is now 0. The
four active resources are can-daq, OWASP Automotive EMB 60, OpenGarages and the
AutoNetSec standards page; the two publications are CANter and Chimaera.
`archived` remains reserved for delisted entries, so dormant-but-listed repos
became `maintenance`, not `archived`.

`status_note` is documented in AGENTS.md and preserved by the ingester as an
unmanaged block. Gates: ingest x2 idempotent, lint 0 errors / 56 warnings
(unchanged), link checker 0/0/0, link audit 0 orphans / 0 concept-less entities
/ 0 one-way pairs, 26 tests pass, `git diff --check` clean.

## [2026-11-17] deepen | Concept hooks, brief triage, and the second thin-full six

Three linked tranches, following the pattern of the earlier content campaigns:

- **Reinforce five weak concepts** — 11 entity pages gained genuine inbound
  hooks to `can-message-authentication`, `ivi-runtime-privilege`,
  `diagnostic-fuzzing` and `bootloader-stages`, each reciprocated. Two
  suggested shared-secret hooks were rejected as wrong (an RH850 fault-
  injection bypass and a replay attack recover no secret). `can-message-
  authentication` moved to `depth: deep` (1,365 words) with checked DOI and
  PDF sources; two vatiCAN/LeiA inaccuracies were corrected. The lowest
  concept inbound is now 11 (was 10).
- **Brief triage** — all 39 `brief` pages carry a `depth_note`: 36
  `brief by design` (books, talks, datasets, learning indexes, awesome lists
  — no accessible primary text) and 3 `deepen candidate` (CANdid, Cross-
  Vehicle Generalisation Benchmark, Fast and Compromised). The generated
  needs-attention hub now splits those buckets, plus an `Untriaged briefs`
  queue that is empty until a new brief arrives.
- **Thin-full six** — `can-utils`, `canalyzat0r`, `cantools`, `conescan`,
  `icsim` and `obdium` grew from 261–265 words to 491–549 words of sourced
  how-it-works, still `depth: full`. `conescan`'s empty build doc and
  unsupported "complete RequestDownload" wording were corrected.

`tools/ingest.py` gained a `triage_kind()` classifier to drive the new queue;
`tests/test_ingest.py` covers it (30 tests total now). Plain `depth_note` and
`status_note` frontmatter remain unmanaged and survive syncs. `AGENTS.md`
documents `depth_note`.

Reciprocals were reconciled for every concept link added in this tranche.
Gates: ingest x2 idempotent, lint 0 errors / 56 warnings (baseline — no new
warnings), link checker 0/0/0 across 333 pages, link audit 0 orphans / 0
concept-less entities / 0 one-way pairs, 30 tests pass, `git diff --check`
clean.

## [2026-11-17] chore | Reciprocate the historical entity→concept related pairs

Closed the 112 one-way `related:` pairs between entity pages and concepts that
predated the reciprocity discipline (the four introduced by the last tranche
were already reconciled before merge). For each entity that named a concept in
`related:` but was not named back, the entity slug was appended to that
concept's `related:` block — 112 slugs across 21 concept pages, all valid
entity pages (including three archived tombstones, consistent with the existing
pattern that concepts still link to `syncan`, `vasp`, `canalyse` and `kayak`).

No body prose, sources, provenance or uids changed; only concept `related:`
lists and `updated:` stamps. The stricter entity→concept check now reports 0
one-way pairs (it was 112), alongside `link_audit`'s 0 orphans / 0 concept-less
entities / 0 entity one-way pairs. Gates: ingest x2 idempotent, lint 0 errors /
56 warnings (baseline), link checker 0/0/0 across 333 pages, 30 tests pass,
`git diff --check` clean.

## [2026-11-23] scan | Weekly concept scan: link pass + no new candidates

Link pass (`tools/link_mine.py --fill-only --reciprocate`): 18 entity pages
gained mined `related:` sets or reciprocal back-links; graph orphans 3 -> 0
(cabana, hacking-two-automakers-forgerock-path-confusion-rce-and-remote-
vehicle-access, webusb-can). Ingest x2 idempotent (0/0/0).

Concept scan (`tools/concept_scan.py --min-pages 5 --top 25`): 258 entity
pages / 30 existing concepts, 25 candidates, 0 filed, 25 declined:
- iso (26), sae (10) — standards-org tokens, not syntheses.
- uds (26), can bus (21), dbc (12), lin (8), some (8), v2x (10), ccs (11),
  ids (7) — owned by existing concepts (diagnostic-service-abuse,
  can-injection, dbc-semantic-layer, lin-bus, someip,
  v2x-credential-management, charging-trust-chain,
  in-vehicle-intrusion-detection).
- car hacking (11), def con car (8), black hat (10), con (9), def (9),
  ndss (8), vehiclesec (8), ieee (7) — venue tokens.
- usa (9) — geographic token.
- obd-ii (8) — overlap: external-attack-surface already owns the OBD-II
  dongle class (Plug-N-Pwned, DongleScope, autopi, donglescope in its
  related list); a separate concept would double-own the mechanism.
  Revisit trigger: a synthesis the boundary page can't state (e.g. a
  diagnostic-port trust model distinct from the entry classes).
- socketcan (8), usb (8) — tool/library facets.
- autonomous driving (7), lidar (7), road (7) — below the ~8 bar;
  sensor-attack material already owned by physical-channel-sensor-attacks
  / misbehavior-detection.

## [2026-11-30] scan | Weekly concept scan: link pass + no new candidates

Link pass (`tools/link_mine.py --fill-only --reciprocate`): 270 entity
pages, mined sets avg 6.79 related/page, 0 pages with none; changed 244
pages (1 previously unlinked, 376 reciprocal adds); graph orphans 1 -> 0.
Ingest x2 idempotent (0/0/0).

Concept scan (`tools/concept_scan.py --min-pages 5 --top 25`): 276 entity
pages / 30 existing concepts, 25 candidates, 0 filed, 25 declined:
- uds (29), can bus (23), dbc (13), lin (8), some (9), v2x (10), ccs (11),
  ids (9), intrusion detection (8) — owned by existing concepts
  (diagnostic-service-abuse, uds-seed-key, can-injection,
  dbc-semantic-layer, lin-bus, someip, v2x-credential-management,
  charging-trust-chain, in-vehicle-intrusion-detection).
- iso (28), sae (10) — standards-org tokens.
- car hacking (15), con car hacking (12), def con car (12), con (14),
  def (14), black hat (10), ndss (8), vehiclesec (8), ieee (7) — venue
  tokens.
- usa (9) — geographic token.
- obd-ii (8) — declined 2026-11-23; revisit trigger (a diagnostic-port
  trust model distinct from the entry classes) not met.
- socketcan (8), usb (9) — tool/library facets.
- autonomous driving (7) — below the ~8 bar; sensor-attack material
  already owned by physical-channel-sensor-attacks / misbehavior-detection.

## [2026-12-07] scan | Weekly concept scan: link pass + no new candidates

Link pass (`tools/link_mine.py --fill-only --reciprocate`): 274 entity pages, mined sets avg 6.85 related/page, 0 pages with none; changed 24 pages (4 previously unlinked, 20 reciprocal adds). Ingest x2 idempotent (0/0/0).

Concept scan (`tools/concept_scan.py --min-pages 5 --top 25`): 280 entity pages / 30 existing concepts, 25 candidates, 0 filed, 25 declined:
- uds (29), can bus (24), dbc (13), lin (8), some (9), v2x (10), ccs (12), ids (10), intrusion detection (8) — owned by existing concepts (diagnostic-service-abuse, uds-seed-key, can-injection, dbc-semantic-layer, lin-bus, someip, v2x-credential-management, charging-trust-chain, in-vehicle-intrusion-detection).
- iso (28), sae (10) — standards-org tokens.
- car hacking (15), con car hacking (12), def con car (12), con (14), def (14), black hat (10), ndss (8), vehiclesec (8) — venue tokens.
- usa (9) — geographic token.
- obd-ii (8) — declined 2026-11-23; revisit trigger (a diagnostic-port trust model distinct from the entry classes) not met.
- socketcan (8), usb (9) — tool/library facets.
- in-vehicle (8) — corpus-generic token.
- autonomous driving (7) — below the ~8 bar; sensor-attack material already owned by physical-channel-sensor-attacks / misbehavior-detection.

## [2026-12-14] scan | Weekly concept scan: link pass + no new candidates

Link pass (`tools/link_mine.py --fill-only --reciprocate`): 278 entity pages, mined sets avg 6.90 related/page, 0 pages with none; changed 18 pages (4 previously unlinked, 19 reciprocal adds). Ingest x2 idempotent (0/0/0).

Concept scan (`tools/concept_scan.py --min-pages 5 --top 25`): 284 entity pages / 30 existing concepts, 25 candidates, 0 filed, 25 declined:
- uds (29), can bus (24), ccs (13), dbc (13), ids (10), v2x (10), intrusion detection (8), lin (8), ocpp (8) — owned by existing concepts (diagnostic-service-abuse, uds-seed-key, can-injection, charging-trust-chain, dbc-semantic-layer, in-vehicle-intrusion-detection, v2x-credential-management, lin-bus, ocpp-charging-attacks).
- iso (28), sae (10) — standards-org tokens.
- car hacking (15), con (14), def (14), con car hacking (12), def con car (12), black hat (10), ndss (8), vehiclesec (8) — venue tokens.
- usa (9) — geographic token; in-vehicle (9), some (9) — corpus-generic / fragment tokens (SOME/IP owned by someip).
- obd-ii (8) — declined 2026-11-23; revisit trigger (a diagnostic-port trust model distinct from the entry classes) not met.
- socketcan (8), usb (9) — tool/library facets.

## [2026-12-21] scan | Weekly concept scan: link pass + no new candidates

Link pass (`tools/link_mine.py --fill-only --reciprocate`): 280 entity pages, mined sets avg 6.94 related/page, 0 pages with none; changed 14 pages (2 previously unlinked, 12 reciprocal adds). Ingest x2 idempotent (0/0/0).

Concept scan (`tools/concept_scan.py --min-pages 5 --top 25`): 286 entity pages / 30 existing concepts, 25 candidates, 0 filed, 25 declined:
- uds (30), can bus (24), ccs (13), dbc (13), ids (10), v2x (10), intrusion detection (8), lin (8), ocpp (8) — owned by existing concepts (diagnostic-service-abuse, uds-seed-key, can-injection, charging-trust-chain, dbc-semantic-layer, in-vehicle-intrusion-detection, v2x-credential-management, lin-bus, ocpp-charging-attacks).
- iso (28), sae (10) — standards-org tokens.
- car hacking (15), con (14), def (14), con car hacking (12), def con car (12), black hat (10), ndss (8), vehiclesec (8) — venue tokens.
- usa (9) — geographic token; in-vehicle (9), some (9) — corpus-generic / fragment tokens (SOME/IP owned by someip).
- obd-ii (8) — declined 2026-11-23; revisit trigger (a diagnostic-port trust model distinct from the entry classes) not met.
- socketcan (8), usb (9) — tool/library facets.
