# LK Go (LineKeeper Go)

A free phone and tablet app that turns a phone into a PLC dashboard and operator panel. It talks straight to the controller on the local network. No PLC program changes, no gateway, no cloud, no account.

The idea: copy the operator screen while the HMI still works, and run the machine from the phone the day it doesn't.

- Product page: [lnkeep.tech/go](https://lnkeep.tech/go)
- IT brief: [lnkeep.tech/go#it-brief](https://lnkeep.tech/go#it-brief)
- iPhone and iPad: [App Store](https://apps.apple.com/us/app/linekeeper/id6791371574) (listed as "LineKeeper")
- Android: [Google Play](https://play.google.com/store/apps/details?id=net.linekeeper.plc_dashboard)
- Source code (Apache 2.0): [github.com/LnKeep/lk-go](https://github.com/LnKeep/lk-go); machine profile format: [PROFILE_FORMAT.md](https://github.com/LnKeep/lk-go/blob/main/docs/PROFILE_FORMAT.md)

**Status:** released.

**Price:** free to download. Reading, browsing, dashboards, panel layout, alarms and the network scan are free. **Pro** is $59.99 once, in-app, never a subscription (listed in the App Store as "Write Unlock"). Pro unlocks writing values and machine history on real controllers, for all three protocols, unlimited machines and tags.

**Who it is for:** plants whose HMI panel (PanelView, Siemens KTP or Comfort and others) has died or may die; service and commissioning engineers who need a portable tag browser without licensed software; integrators supporting a customer's dead panel without a site visit; anyone who wants a dashboard or alarms for one machine without buying SCADA.

---

## Supported controllers

| Controller | Protocol |
|---|---|
| Allen-Bradley CompactLogix, ControlLogix (Logix 5000) | EtherNet/IP |
| Allen-Bradley SLC-500, MicroLogix, on Ethernet | PCCC over EtherNet/IP; the data files (N7, B3, T4…) are listed automatically |
| Siemens S7-300/400, S7-1200/1500 | S7comm (S7-1200/1500 need PUT/GET enabled and non-optimized DBs) |
| PowerFlex drives, read only | EtherNet/IP, straight to the drive: output frequency, current and voltages, and the fault in words |
| Any Modbus TCP device (Schneider, AutomationDirect and Click PLCs, VFDs, energy meters, gateways) | Modbus TCP |

PLC-5 is experimental. Micro800 is not supported by LK Go.

The drive card is written for the PowerFlex 520-series (523, 525). The 750-series, 70/700 and 4-class cards are in the app but not verified on real drives yet; the 70/700 card shows raw values and no fault. LK Go never writes to a drive.

## Getting the phone on the network

The phone must reach the controller: plant Wi-Fi that routes to the PLC network, or a wired USB-C or Lightning Ethernet adapter into a spare switch port. If a laptop on that network can ping the PLC, the app can connect. There is no cloud relay. Adapters and Wi-Fi bridges, and when you don't need them: [lnkeep.tech/gear](https://lnkeep.tech/gear).

---

## Functions

### Network scan

<img src="../images/screenshots/app-connect.webp" alt="LK Go connect screen" width="260">

*Connecting to a controller (demo line).*

One sweep fingerprints EtherNet/IP, Modbus and S7 devices on the subnet. Each find is a card with the recommended protocol; a tap fills in the connection. A port that answers but refuses data says so, with the fix. If the PLC is on another subnet (behind a VPN or a segmented network), enter its address by hand. *Free.*

### Tag browser

<img src="../images/screenshots/app-tags.webp" alt="LK Go tag browser" width="260">

*Tag browser (demo line).*

On Allen-Bradley Logix the controller hands over its own tag list: controller- and program-scoped tags, UDTs and arrays unfolded, I/O modules included, live with types and search. No export files and no mapping. The app uses its own EtherNet/IP (CIP) client written in pure Dart. Tag lists are cached per PLC so a machine opens at once. *Free.*

### Named points for Siemens S7 and Modbus

These protocols carry no tag names. Add an address (`DB1.DBD4`, `M0.0`, `IW2`, `40001`) with type and scaling, name it once, and watch a live preview as you type. When an S7 CPU refuses, the app shows the exact TIA Portal fix (enable PUT/GET in the CPU's protection settings; untick optimized block access on the DBs) instead of timing out. *Free.*

### Dashboards

<img src="../images/screenshots/app-dashboard.webp" alt="LK Go dashboard" width="260">

*A dashboard (demo line).*

Number, gauge, LED and trend tiles from every PLC of the machine, mixed brands included, organized into pages. Each tile is labeled with the PLC it reads; each PLC reconnects on its own. *Free.*

### Operator panel

Large start/stop pulse buttons, hold-to-run jog, latching switches, setpoints and status lamps, in pages per part of the machine. Full-screen panel mode keeps the screen awake. Buttons are big enough for gloves on an iPad. Building the layout is free; the buttons write for real only with Pro.

### Guarded writes (Pro)

- Values are checked against the point's type and limits.
- Setpoints and switches ask for confirmation. Start, stop and jog buttons act at once, like on a real panel.
- Hold-to-run buttons release the moment the app loses focus.
- The first write shows a one-time responsibility notice.
- Only the tags you put on a panel or dashboard can be written; the app lists the writes of the session: when, which tag, which value.

The free app cannot write at all.

### Alarms

Alarm words and status codes map to operator texts, so every bit of an INT or DINT can be one message. Active alarms show in a red banner over every tab and on an Alarms screen with a session journal. An unnamed bit that fires can be named on the spot. *Free.*

### Machine history (Pro)

<img src="../images/screenshots/app-history.webp" alt="LK Go machine history" width="260">

*Machine history (demo line).*

A parameter snapshot taken the first time the app connects to a PLC, and a timestamped change log of every dashboard tag while the app is connected, with a marker whenever the link dropped. Put today's setpoints beside the snapshot and see which number moved. History lives on the phone and records only while the app is connected: a technician's notebook, not a plant historian (24/7 recording is LK On's job). Free on the demo line.

### Machine profiles

PLCs, named points, dashboards and panels are saved as one profile. Export it as a file and share it; a colleague gets the same screens. A profile can also come from the free [HMI project converter](https://lnkeep.tech/hmi-converter.html) (a `.plcdash.json`), offline by AirDrop, cable or SD card. *Free.*

### Working with LK On

- **Devices screen:** finds LK On devices on the network. It looks for them over mDNS first; if nothing answers within about two seconds, it checks port 5000 on the phone's own subnet. A device on another subnet can be added by address.
- After signing in with the device's own role and password, dashboards and operator panels copy both ways. Nothing on the device is wiped.
- **Remote control bar:** when an LK On device has a remote-control key and its window is open, LK Go can start the prepared functions, with the warning before motion, only from the plant network. Not a safety function; the phone is not an emergency stop.

### Demo line

Two virtual PLCs with moving values, a packager that jams and wants a reset, and working start/stop/jog. Every Pro feature is free there.

### Tablets

The same app on iPad and Android tablets, with more tiles and bigger buttons. Company tablets under MDM can be mounted as a panel.

---

## For IT

- No cloud, no account; nothing leaves the plant.
- Reads are the standard HMI request types on EtherNet/IP TCP 44818, S7comm TCP 102 and Modbus TCP 502, with about the polling load of one extra HMI screen.
- No PLC program change. No inbound ports on the phone.
- The free tier is read-only, so IT can allow it as a view-only tool and treat writing as a separate decision.

---

## Honest limits

- A temporary bridge, not a certified HMI and not a safety device. Never use it for safety functions.
- Writes only after the paid unlock, and only the tags you put on a panel or dashboard. Panel buttons act on the press; setpoints and switches ask for confirmation. The app does not check which network the phone is on: if your own VPN brings it into the machine network, it can write there too.
- S7-1200/1500 need PUT/GET and non-optimized DBs. PLC-5 is experimental, and Micro800 is not supported.
- The HMI converter reads FactoryTalk View ME/SE exports and tag CSVs only; graphics and alarm logic are not carried over, and a compiled `.mer` alone is not enough.
- Machine history lives on the phone and records only while connected.
