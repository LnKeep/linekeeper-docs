# FAQ

## General

**What does LineKeeper make?**
A system that explains how a machine works, shows where it gets stuck, and keeps repairs, parts and every stop on record. LK On is an industrial touchscreen on the machine that reads the controller and says in plain words what is going on. LK Up is free maintenance software on your own PC. LK Go is a phone app: live values are free, and with Pro ($59.99 once) it stands in for a dead panel.

**Does LineKeeper already have customers?**
Yes, LineKeeper already has customers, and we keep developing it. The latest releases, what is in beta and what is in development are on the [status page](roadmap.md).

**What are you working on next?**
In development, not available yet: reading an electrical drawing for you with AI, a wiring sheet you fill in by hand, finding a supplier and ordering parts from the parts list, and an optional online server with AI and analytics for all your machines and plants. We give no dates.

**Which one do I need?**
Start with LK Up: it's free, and work orders and repair history pay off on day one. Add LK On to the machines whose stops cost the most. If a panel is dead today, LK Go. Each works on its own.

**Does anything need the cloud?**
No. LK On runs on the device, LK Up on your PC, LK Go talks straight to the controller. Internet is only used for optional alarm messages, optional remote viewing and software updates. An optional online server is in development; nothing on the plant network will depend on it.

**Does it change the PLC program?**
No. The products read. LK On writes only to tags the plant's own qualified person unlocked; LK Go writes only with Pro, and only the tags on your panel or dashboard.

**Is it a certified HMI or a safety device?**
No to both. LK On and LK Go are a temporary bridge and a diagnostics tool. The PLC's safety program, lockout/tagout and guards stay in charge. Never use them for safety functions.

**Is the source code public?**
LK Go and LK Up, yes, under the Apache License 2.0: [lk-go](https://github.com/LnKeep/lk-go), [lk-up](https://github.com/LnKeep/lk-up). LK On, the device, is closed source.

**Can we try it on one machine first?**
Yes, the four-week pilot. Nothing to pay during the pilot. See [Pricing](pricing.md#the-four-week-pilot).

**We're a system integrator. Where do we fit?**
LK On holds a profile per machine, builds each from your project files and gives revocable per-person remote viewing with an audit log. LK Go exports your screens as a file the customer installs. On LK On, writes stay locked until the plant unlocks the tags you name. See [lnkeep.tech/for-integrators.html](https://lnkeep.tech/for-integrators.html).

## LK Go

**The panel is already dead and we never made a copy. Too late?**
No. A saved copy restores in minutes; without one, it's about an hour of work. On Allen-Bradley Logix the controller hands over its whole tag list, so you can search by name. If you have the panel's project export, the free [HMI converter](https://lnkeep.tech/hmi-converter.html) brings the controls back with their tag names.

**Which PLCs does it support?**
Allen-Bradley CompactLogix and ControlLogix (EtherNet/IP), SLC-500 and MicroLogix on Ethernet (PCCC), Siemens S7-300/400/1200/1500 (S7comm), and any Modbus TCP device. PLC-5 is experimental. Not Micro800.

**My S7-1200/1500 refuses to connect.**
Almost always one of two factory defaults: PUT/GET is disabled, or the data blocks have optimized access. The app shows the exact TIA Portal steps for each.

**Do I need a gateway or OPC server?**
No. The app speaks the same protocols an HMI uses, directly to the controller.

**Will our IT allow it?**
Here's what IT will want to know: no cloud, no account, nothing leaves the plant; reads use the standard HMI requests on TCP 44818, 102 and 502 with about the load of one extra HMI screen; no inbound ports on the phone; the free tier can't write. See the [IT brief](https://lnkeep.tech/go#it-brief).

**What does Pro cost and unlock?**
$59.99 once, no subscription. It unlocks writing values and machine history on real controllers. In the App Store it is listed as "Write Unlock".

**Does it work on iPad and Android tablets?**
Yes, the same app, with more tiles and bigger buttons.

## LK On

**When does it ship?**
First-batch units ship within 8 weeks of order. If the window is missed by more than 2 weeks, everyone is emailed and offered a full refund.

**Can I get my money back?**
A full refund any time before your unit ships. After delivery, 30 days to send it back complete and undamaged, shipping at your cost.

**What's in the box?**
The device with software, a DC power supply, a mounting bracket (VESA or panel mount), an Ethernet cable and a one-page recovery guide.

**Is there a subscription?**
No. One price; updates included.

**Can our plant pay by invoice or PO?**
Yes. Reserve a unit, mention the PO, and LineKeeper sends an invoice (NET-30 for plants).

**Can one unit cover several machines?**
Yes, one profile per machine. Only one machine is connected at a time.

**Does it need LK Up?**
No. The link to LK Up is optional and in beta.

**What happens to the screens I built in LK Go?**
LK Go copies panels and dashboards onto the device in two taps, and back.

## LK Up

**Is it really free? What's the catch?**
It was built by a maintenance team that wanted work orders, a parts room and honest downtime numbers without a per-seat bill. Everything is free for every person in the plant. There is no paid plan today.

**Which computer do I need?**
Any Mac (macOS 14 or later), Windows 10/11 PC or PC with Debian 12 or Ubuntu 22.04 or later, on the plant network, that stays on. No database server and no separate software.

**How long does setup take?**
A few minutes to install, then eight setup steps. A plant that imports its machine list from a spreadsheet is usually working within half an hour.

**Does it work without internet?**
Yes. The server runs on the plant network. Phones keep a local copy and sync when they reach the server again.

**Where is my data?**
On your Mac or PC, in one data folder. It doesn't pass through LineKeeper's servers.

**What if the server PC breaks?**
Restore the newest nightly snapshot on another Mac or PC. With the recovery keys file, phones reconnect to the same plant.

**Can I bring data from MaintainX, UpKeep, Limble or Fiix?**
Yes, from their exports, with the columns matched for you. The column maps are from the vendors' public documentation and haven't been checked against a real export yet.

**Something I need is missing.**
Write through the [support page](https://lnkeep.tech/support.html). Say what you need and how you work today.
