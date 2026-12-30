# Status and roadmap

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

## What is in beta now

**LK On, the supervisor:** the Now screen, findings, *What I decided*, health score per mechanism, learned cycle, the machine graph and Equipment screen, mechanism cards, photos and marked parts, teach a mechanism, repairs with a check, replay, *What if?*, program versions, shadow run, recovery readiness, controller health, PowerFlex parameter snapshots, the control cabinet card, the Overview dashboard, OEE, energy per part, external RS-485 sensors, run hours from motor current, the wiring table (early).

**LK On ↔ LK Up link:** stops as downtime, run hours and cycles as meters, *Call maintenance*, findings as requests, documents and part numbers on the asset.

## Experimental

- Allen-Bradley PLC-5 and Kinetix drives on LK On.
- L5X → PLCopen XML export (for moving a program to another PLC brand). Not yet opened on OpenPLC Editor or CODESYS installs; safety logic is never converted.

## Planned / in development

- **Optional online LK Up server**, hosted by LineKeeper: an off-site copy, the main server for a plant with no PC, or a way to try before installing. Encryption, key custody, host and terms are not decided; they will be published on the [security page](https://lnkeep.tech/security.html#online) before any customer data goes there.
- **An optional online server with AI and advanced analytics.** In development. Nothing on the plant network will depend on it.
- **Reading an electrical drawing for you with AI**, for a price per machine. Today you can do it with your own AI and [our free prompt](https://lnkeep.tech/wiring-table) (beta).
- **Finding a supplier and ordering parts** from the parts list.
- **All machines and plants on one online screen.**
- **A remote programmer's own VPN session to the PLC through LK On**, with the operator's consent or the physical key. Does not exist yet.
- **More HMI import formats** (View Designer, FactoryTalk Optix, TIA Portal / WinCC, Weintek). Not read yet.
- **CAN FD** on LK On. The port is detected, not used yet.

Ideas that may or may not be built, looking for testers and sponsors: [lnkeep.tech/lk-up-ideas-testers-sponsors.html](https://lnkeep.tech/lk-up-ideas-testers-sponsors.html).

Nothing on this page is a promise of a date.
