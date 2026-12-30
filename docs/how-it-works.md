# How it works

## The idea

A machine's PLC already knows what happened: which input dropped, which output it was waiting to switch, which alarm came first. The trouble is that this knowledge sits inside the controller, and the person who has to fix the machine usually can't read it without a licensed laptop and the original project files.

LineKeeper puts four things in one place, next to the machine:

1. **What the controller reports**, read live over the network.
2. **The PLC program** (an Allen-Bradley `.L5X` export), so the device can follow the logic.
3. **The wiring diagram**, if you have one, written as a [wiring table](#the-wiring-table).
4. **How the machine normally behaves**, learned from recordings.

From these it works out what is wrong and says it in plain words to the operator, the mechanic and the manager. Then it keeps the stop and the repair on record.

The mechanic can also play back the minute before the stop and see what changed (beta). The aim is to understand the problem, not only fix it, so the same stop can be kept from coming back.

## What runs where

<img src="../images/architecture.svg" alt="How LK On, LK Up and LK Go fit together on the plant network">

| Part | Where it runs | Talks to |
|---|---|---|
| LK On | On the device (quad-core ARM, 8 GB RAM, 32 GB eMMC), mounted on or near the machine | The PLC, drives and its own sensors; browsers and LK Go on the plant network; LK Up (optional) |
| LK Up | One program (the server) on a plant Mac, Windows or Linux PC | Phones, tablets and browsers on the plant network; LK On devices (optional) |
| LK Go | The phone or tablet | The PLC directly; LK On devices (optional) |

Nothing depends on a LineKeeper server or a cloud account.

- **LK On** keeps its configuration, event recordings, learned model and history on the device.
- **LK Up** keeps everything in one data folder on the plant PC (a SQLite database, a change journal and nightly snapshots).
- **LK Go** keeps everything on the phone.

## How LK On reads a machine

<img src="../images/diagnostics.svg" alt="How LK On works out what is wrong: record, learn, compare, explain">

1. **Connect.** *Find PLCs* scans the network for EtherNet/IP, Modbus and OPC UA devices. On Allen-Bradley Logix and OPC UA the controller hands over its own tag names. Siemens S7 and Modbus carry no names, so the device scans the controller's memory and lists what answers, or reads names from a tag map or a symbol-table export.
2. **Record.** Recording starts by itself on connect. Every on/off signal and I/O bit is recorded on change into an event ring on disk. On first connect up to 200 numeric tags join the history automatically. History is kept on the device: raw values 30 days, hourly averages 1 year, daily averages 5 years.
3. **Learn.** From the program and the recordings the device learns the machine's repeating cycle, its operating modes, and what follows what and how fast. The model improves itself every 15 minutes of running.
4. **Compare.** When something differs from what was learned (a movement that didn't happen, a response that is slower than it used to be, a signal in the wrong state for this step, a sensor that stopped answering) it becomes a *finding*.
5. **Explain.** A finding names the rung and the part to look at, and where the part physically is, for example "Input 7 of the card in slot 1".

Steps 3 to 5 are **beta**. Steps 1 and 2, the operator panel, live ladder, dashboards and alarms are released.

### Control problem or mechanical problem?

With the PLC program on the device, *Why is it off?* follows the logic behind any on/off signal: every rung that writes it, which conditions are met and which are not, down to the physical input the logic is waiting for. That lets it tell two very different situations apart:

- **The PLC is holding off on a condition.** Something upstream isn't satisfied: look at that input.
- **The PLC did its part and the machine didn't answer.** The output was commanded but the confirmation never came: look at the valve, cylinder, sensor or wiring.

### The machine model

Inside, LK On keeps one model per machine with five layers for each mechanism:

| Layer | Example |
|---|---|
| Physical | Cylinder, valve, sensor, card and channel |
| Control | Which output switches it, which input confirms it |
| Observed | How long each step usually takes |
| Diagnostic | Open findings, health score |
| Service | Repairs, part numbers, photos, documents |

Every link in the model says where it came from: the program, the recordings, or a person. An arrow means "comes before", never "broke". When the device can't tell the cause of a stop, it says "Cause not known" instead of guessing.

### The wiring table

A wiring table is the electrical schematic written down as one JSON file (format `lkwiring/1`). You make it yourself, for example with an AI service you already use and the prompt published on [lnkeep.tech/wiring-table](https://lnkeep.tech/wiring-table), and you check it. LineKeeper never receives the drawing or the file.

Before applying it, the device compares it with the program by position and says how many points agree and what differs. Once applied, findings show the designator, sheet, wire and fuse, and several inputs that lose power together are reported as one finding. Beta, early.

## How LK On and LK Up work together (beta)

<img src="../images/stop-to-repair.svg" alt="From a stop on the machine to a closed repair in LK Up">

LK Up never sends commands to the device. The device sends what the machine did, and reads the machine's record back:

- **Stops** become downtime on the right asset, marked "From the device", with the alarm as the cause and what the machine saw.
- **Run hours and cycles** arrive as meters, so preventive maintenance can follow real running time.
- **Call maintenance** on the device's panel raises a request every technician sees on the phone, with the alarm and the device's latest findings attached.
- **Findings** the device keeps seeing become requests, and close when they stop.
- The **PLC program and HMI export** appear as documents on the asset.
- **The machine's record comes back:** the mechanic sees open work orders, past repairs, planned maintenance and parts used on the LK On screen, with no names of people and no costs. Needs LK Up 0.23 and LK On 1.50 or later.

Needs LK Up 0.20 or later and LK On 1.41 or later. You connect a device to an asset by scanning a QR code in the LK Up app.

## How LK Go reaches the PLC

The phone talks to the controller over the same protocols an HMI uses: EtherNet/IP (TCP 44818), S7comm (TCP 102) and Modbus TCP (TCP 502). There is no gateway and no relay. If a laptop on that network can ping the PLC, the phone can connect.

On Allen-Bradley Logix the app uses its own EtherNet/IP (CIP) client written in pure Dart, so it reads the controller's tag list directly with nothing installed on the PLC.

## Updates

- **LK On** installs only releases signed with Ed25519 (SHA-256 checked), and only when an engineer presses Update or brings a USB stick. Three failed starts roll back to the previous release automatically.
- **LK Up** makes no update call. New versions appear on [lnkeep.tech/up](https://lnkeep.tech/up) with the date and SHA-256. Updating keeps data, certificates and every phone's trust.
- **LK Go** and the LK Up phone apps update through the App Store and Google Play.

More in [Security and data](security.md).
