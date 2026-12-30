<p align="center"><img src="images/banner.svg" alt="LineKeeper: machines tell people why they stopped" width="900"></p>

# LineKeeper

LineKeeper explains how your machine works, shows where it gets stuck, and keeps repairs, parts and every stop on record, inside your plant.

The controller (PLC) in every machine already knows what happened. LineKeeper reads it, keeps what it reports together with the PLC program, the wiring diagram (if there is one) and how the machine normally behaves, and says in plain words what stopped and where to look first. Every stop and every repair stays on record.

It helps mechanics not only fix a problem but understand it: LK On also shows what changed in the minute before the stop (beta), so the same stop can be kept from coming back.

LineKeeper is made by LineKeeper LLC, a small California company started by a field service technician. The starting point was a familiar situation: you arrive at a plant, the machine is down, and nobody can tell you what happened to it.

LineKeeper already has customers, and the products keep being developed. What came out lately, what is in beta and what is in development: [Status and roadmap](docs/roadmap.md).

Website: [lnkeep.tech](https://lnkeep.tech) (the old domain linekeeper.net redirects there).

> This repository holds documentation. The source code of LK Go and LK Up is open under the Apache License 2.0: [lk-go](https://github.com/LnKeep/lk-go) and [lk-up](https://github.com/LnKeep/lk-up). LK On is closed source.

---

## The three products

| Product | What it is | Runs on | Price | Status |
|---|---|---|---|---|
| **LK On** (LineKeeper On) | A 7″ or 10″ industrial touchscreen on the machine network. Reads the controller, records history, works as the operator panel or stands in for a dead one, and explains stops in plain words. | The device itself | 7″ $900, 10″ $1,200, one-time | Preorder. Operator panel, live ladder, history, dashboards and alarms are released. Diagnostics ("the supervisor") are beta. |
| **LK Up** (LineKeeper Up) | Free maintenance software (CMMS): work orders, preventive maintenance, assets, spare parts, purchasing, requests by QR code, downtime and reliability reports. | Your own Mac, Windows or Linux PC (server), plus iPhone, Android and browser apps | Free, no per-seat pricing | Released |
| **LK Go** (LineKeeper Go) | Phone and tablet app that talks straight to the PLC: tag browser, dashboards, operator panel, alarms. Live values are free; with Pro it stands in for a dead panel. | iPhone, iPad, Android | Free; Pro $59.99 one-time unlocks writes and machine history | Released |

Each product works on its own. LK On and LK Up together form one system: a stop on the machine becomes downtime on the right asset in LK Up, with what the machine saw attached (beta link).

There is also a **four-week pilot** on one problem machine, free during the pilot. See [Pricing and terms](docs/pricing.md).

## Which one to start with

- **A panel (HMI) is dead right now.** Install LK Go (free). Live values on a phone in about 15 minutes. See [Getting started](docs/getting-started.md#a-panel-is-dead-right-now).
- **You want maintenance records without a per-seat bill.** Download LK Up (free). A plant is usually working within half an hour. See [LK Up](docs/lk-up.md).
- **One machine keeps stopping and nobody knows why.** LK On on that machine, with LK Up, or the four-week pilot. See [LK On](docs/lk-on.md).
- **You want to prepare for a panel failure before it happens.** Build the operator screen in LK Go today, while the old panel still works.

## How it works, in one picture

<img src="images/architecture.svg" alt="How LK On, LK Up and LK Go fit together on the plant network">

- **No cloud.** LK On runs everything on the device. LK Up runs on a PC in your plant. LK Go talks from the phone straight to the controller. Internet is only used for optional alarm messages, optional remote viewing and software updates.
- **The PLC program is never modified.** Diagnostics only read. LK On writes only to tags a qualified person at the plant unlocked; LK Go writes only with Pro, and only the tags on your panel or dashboard.
- **Nothing per seat, per tag or per month.** One-time prices, free updates.

Details: [How it works](docs/how-it-works.md).

## Screenshots

<p>
  <img src="images/screenshots/now.webp" alt="LK On Now screen" width="420">
  <img src="images/screenshots/manager-dashboard.webp" alt="LK Up dashboard" width="420">
</p>

*LK On on the machine and the LK Up dashboard (demo data). More in [LK On](docs/lk-on.md), [LK Up](docs/lk-up.md) and [LK Go](docs/lk-go.md).*

## Supported controllers

| Controller | LK On | LK Go |
|---|---|---|
| Allen-Bradley ControlLogix, CompactLogix (EtherNet/IP) | Yes, tag names, UDTs and arrays read from the controller | Yes, same |
| Allen-Bradley SLC-500, MicroLogix (PCCC over Ethernet) | Yes | Yes |
| Allen-Bradley PLC-5 | Experimental | Experimental |
| Allen-Bradley Micro800 | Not listed | No |
| PowerFlex drives | Read-only | Read-only |
| Siemens S7-300/400/1200/1500 (S7comm) | Yes | Yes |
| Modbus TCP | Yes | Yes |
| Modbus RTU (RS-485/RS-232) | Yes | No |
| OPC UA | Yes | No |

S7-1200/1500 need PUT/GET enabled and non-optimized data blocks. That is a CPU access setting, not a program change. LK Up does not connect to PLCs. More in [Controllers and networks](docs/controllers-and-networks.md).

## Documentation

| Page | What is in it |
|---|---|
| [How it works](docs/how-it-works.md) | Architecture, what runs where, how the diagnostics reason, where data lives |
| [Getting started](docs/getting-started.md) | First steps for each product and each situation |
| [LK On](docs/lk-on.md) | The machine screen: hardware, every function, limits |
| [LK Up](docs/lk-up.md) | The maintenance system: install, functions, limits |
| [LK Go](docs/lk-go.md) | The phone app: functions, Pro, limits |
| [Controllers and networks](docs/controllers-and-networks.md) | Protocols, ports, Siemens and Modbus notes, getting a phone onto the machine network, finding devices |
| [Security and data](docs/security.md) | What leaves the plant, ports, writes, sign-in, updates |
| [Pricing and terms](docs/pricing.md) | Prices, shipping, refunds, the pilot |
| [Why LineKeeper](docs/why-linekeeper.md) | What it does differently, and what it does not do |
| [FAQ](docs/faq.md) | Common questions |
| [Troubleshooting](docs/troubleshooting.md) | Symptom, check, fix for each product |
| [Status and roadmap](docs/roadmap.md) | Recent releases, what is in beta, what is in development and what is only being considered |

The full manuals live on the website: [LK On manual](https://lnkeep.tech/user-guide.html), [LK Up manual](https://lnkeep.tech/up/manual).

## Honest limits

- LK On and LK Go are **not certified HMIs and not safety devices.** E-stops, guards and the PLC's safety program stay in charge. Never use them for safety functions.
- LK On is a temporary bridge and a diagnostics tool, not a permanent replacement for a machine's panel.
- LK On's diagnostics (findings, health scores, learned cycle) are **beta**: released, still being proven on real machines.
- LK Up records maintenance work. It controls nothing on the machine.

## Support

A person who builds the products reads every message. A line that is down is answered first.

- Contact form: [lnkeep.tech/support.html](https://lnkeep.tech/support.html)
- Email: hello@linekeeper.net

When you write, include the product, the controller family and model, what you did and what happened.

---

Allen-Bradley, ControlLogix, CompactLogix, Studio 5000, PanelView and PowerFlex are trademarks of Rockwell Automation. Siemens, S7 and TIA Portal are trademarks of Siemens AG. Other names belong to their owners.
