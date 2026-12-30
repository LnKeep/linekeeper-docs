# Status and roadmap

LineKeeper already has customers, and the products keep being developed. Updated 30 December 2026.

Status words used across these docs:

- **Released:** in shipped software and in use.
- **Beta:** in shipped software, still being proven on real machines.
- **Experimental:** works on the bench, not yet tested in the field.
- **Planned / in development:** not shipped. Not available.

## Current versions

| Product | Version | Date |
|---|---|---|
| LK On | 1.51.0 | 10 December 2026 |
| LK Up (Mac) | 0.24.0 | 27 December 2026 |
| LK Up (Windows) | 0.23.1 | 22 November 2026 |
| LK Up (Linux) | 0.24.0 | 27 December 2026 |
| LK Up (iPhone, iPad) | 0.23.1 | 24 November 2026 |
| LK Up (Android) | 0.23.1 | 23 November 2026 |
| LK Go | See the App Store / Google Play | |

## Recent releases

- **28 December 2026:** LineKeeper Up Server is on the [Mac App Store](https://apps.apple.com/us/app/linekeeper-up-server/id6818917764).
- **27 December 2026:** LK Up 0.24.0, the first version for Linux (Debian, Ubuntu), and a new version for the Mac.
- **16 December 2026:** the source code of [LK Go](https://github.com/LnKeep/lk-go) and [LK Up](https://github.com/LnKeep/lk-up) is public under the Apache License 2.0.
- **10 December 2026:** LK On 1.51.0.
- **23 and 24 November 2026:** LK Up 0.23.1 for Android and iPhone.
- **19 November 2026:** LK On 1.50.0 and LK Up 0.23.0. The mechanic sees the machine's record from LK Up on the LK On screen: open work orders, past repairs and parts used (beta).
- **13 November 2026:** LK Go 1.15.2, the first version on Google Play; the same version is on the App Store.

What changed in every LK Up version is in its [changelog](https://github.com/LnKeep/lk-up/blob/main/CHANGELOG.md).

## What is in beta now

**LK On, the supervisor:** the Now screen, findings, *What I decided*, health score per mechanism, learned cycle, the machine graph and Equipment screen, mechanism cards, photos and marked parts, teach a mechanism, repairs with a check, replay, *What if?*, program versions, shadow run, recovery readiness, controller health, PowerFlex parameter snapshots, the control cabinet card, the Overview dashboard, OEE, energy per part, external RS-485 sensors, run hours from motor current, the wiring table (early).

**LK On ↔ LK Up link:** stops as downtime, run hours and cycles as meters, *Call maintenance*, findings as requests, documents and part numbers on the asset, and the machine's record from LK Up on the device.

## Experimental

- Allen-Bradley PLC-5 and Kinetix drives on LK On.
- L5X → PLCopen XML export (for moving a program to another PLC brand). Not yet opened on OpenPLC Editor or CODESYS installs; safety logic is never converted.

## Planned / in development (not available)

- **Optional online LK Up server**, hosted by LineKeeper: an off-site copy, the main server for a plant with no PC, or a way to try before installing. Encryption, key custody, host and terms are not decided; they will be published on the [security page](https://lnkeep.tech/security.html#online) before any customer data goes there.
- **An optional online server with AI and advanced analytics.** In development. Nothing on the plant network will depend on it.
- **Reading an electrical drawing for you with AI**, for a price per machine. Today you can do it with your own AI and [our free prompt](https://lnkeep.tech/wiring-table) (beta).
- **A wiring sheet in Excel** that a person fills in by hand, without AI.
- **Finding a supplier and ordering parts** from the parts list.
- **All machines and plants on one online screen.**
- **A remote programmer's own VPN session to the PLC through LK On**, with the operator's consent or the physical key. Does not exist yet.
- **More HMI import formats** (View Designer, FactoryTalk Optix, TIA Portal / WinCC, Weintek). Not read yet.
- **CAN FD** on LK On. The port is detected, not used yet.

## Being considered (may never be built)

Answers from the plant's own manuals and repair history with AI, problem reports by voice, failure forecasts from meters and history, ERP connectors, barcode guns and NFC tags, SMS notifications. Each one, with what would make us build it: [ideas looking for testers and sponsors](https://lnkeep.tech/lk-up-ideas-testers-sponsors.html).

Nothing on this page is a promise of a date.
