# LK On (LineKeeper On)

A 7″ or 10″ industrial touchscreen that plugs into the machine's network. It reads the controller, its drives and its own sensors, keeps everything about the machine in one place, and tells people in plain words what the machine is doing, what stopped and where to look first. It can also be the operator panel, or stand in for one that died.

It helps a mechanic with two things: fixing the stop, and understanding how the machine got there, so the same stop can be kept from coming back. See [Findings](#findings) and [Replay](#replay) (both beta).

Everything runs on the device: no server, no cloud account, no license per feature.

- Product page: [lnkeep.tech/on](https://lnkeep.tech/on)
- Full manual: [lnkeep.tech/user-guide.html](https://lnkeep.tech/user-guide.html)
- Live demo in the browser: [lnkeep.tech/demo](https://lnkeep.tech/demo)

**Status:** preorder (first batch). The operator panel, recording, live ladder, stops, dashboards and alarms are **released**. The diagnostics (findings, health score, learned cycle, machine graph, replay) are **beta**: in shipped software, still being proven on real machines.

**Who it is for:** maintenance teams (mechanic, maintenance manager, operator), controls engineers, integrators and machine builders, and anyone whose HMI panel has died.

---

## Hardware

| | 7-inch | 10-inch |
|---|---|---|
| Display | IPS 1024×600 | IPS 1280×800 |
| Ethernet | 2× Gigabit | 1× Gigabit |
| Power | 9–30 V DC | 15–30 V DC |
| Operating temperature | −10 to +60 °C | −20 to +70 °C |
| Size | 188×123×33 mm | 275.5×193.5×46 mm |
| Weight | 0.7 kg | 1.3 kg |

Both models:

- Quad-core 64-bit ARM, 8 GB RAM, 32 GB eMMC, Wi-Fi and Bluetooth, fanless.
- IP65 front when panel-mounted (the rear is not rated; ratings are the enclosure maker's). VESA or panel mount.
- Rear terminals: 2× RS-232, 2× RS-485, four isolated inputs, four isolated outputs, CAN FD (detected, not used yet). The terminals were checked on reference hardware on the bench, not yet in the field.
- In the box: the device with software, DC power supply, mounting bracket, Ethernet cable, one-page recovery guide.

Both models run the same software.

---

## The screens

### Now

<img src="../images/screenshots/now.webp" alt="LK On Now screen: what the machine is doing, in one sentence" width="720">

*The Now screen (demo data).*

The first screen, for every role. A lamp and one plain sentence: *Running as usual*, *Stopped: …*, *Alarm: …*. Under it:

- **What to check first**, named by place ("Input 7 of the card in slot 1") with a photo of the part if one was marked.
- **What changed**: slower than it used to be, a low health number, a sensor that stopped answering, a different controller, a switch to Program mode, a module fault, a clock that is off.
- **Five lamps:** controller, recording, alarms, sensors, ready to restore.
- **How well the device knows this machine:** "N of 8 ways", with the one step that adds the next.

"Running as usual" is the device's judgement from what it has seen, not a guarantee. It cannot see air, power, a guard or a missing part. *Beta.*

### Panel (operator screen)

<img src="../images/screenshots/restore-control.webp" alt="Restore control wizard on LK On" width="720">

*Restore control: rebuilding the operator panel from the connected controller (demo data).*

Buttons (momentary and maintained), lamps, numeric displays and inputs, text values, section headers. Several panels per machine; full-screen mode shows only the tiles. Writes go only to tags unlocked for writing. *Released.*

Ways to build it:

- **Restore control** (the panel-died wizard): finds the PLC, takes the dead panel's project export or the PLC program, or finds a tag when you press a button on the machine, asks you to confirm the list and builds the panel. Reports "Control restored" with the time it took. It only reads. *Released.*
- **Auto panel from the PLC program:** with the `.L5X` on the device, builds a panel from every control the ladder shows the old screens used to write (buttons, switches, setpoints, timer and counter presets), plus running and fault lamps. Understands timer and counter arrays and recipe tables. Never invents a section from a name alone. *Released.*
- **Import the old panel's project:** FactoryTalk View ME/SE export or a tag / cross-reference CSV. *Check tags against PLC* confirms each tag exists. View Designer, FactoryTalk Optix, TIA Portal / WinCC and Weintek exports are not read yet; graphics and alarm logic are not carried over. *Released.*
- **Find by action:** LK On finds a tag when you press a button on the machine. *Released.*
- **By hand**, or copied from LK Go.

### Equipment and the machine graph

<img src="../images/screenshots/machine.webp" alt="LK On machine graph" width="600">

*The machine graph (demo data).*

The machine as the device sees it, one picture at a time:

- **How it works:** one row per mechanism (switched by, through, moves, confirmed by) with live lamps.
- **Power:** a tree from the main switch down: what is fed from what, what goes dark if a fuse blows (needs a wiring table).
- **Wiring:** I/O cards and each point's channel, device, wire, terminals and sheet, and whether the drawing and the program agree.
- **Cycle:** one learned cycle as a ruler with the usual band per step.
- **Find:** type a designator or point name.

A tap on a mechanism opens its card: status, the steps of one stroke (time now against the usual time and the program's alarm limit), **Check first** (air line and flow control, valve, cylinder, sensor, coil with its wire and fuse), parts and wiring, and where each piece of knowledge came from. Mechanics can add notes, part numbers and photos. *Beta.*

Mechanisms come from the program (servo axes, instruction blocks tied to I/O), from **Teach a mechanism** (move it by hand, tick the values that moved), or are named on the map. *Beta.*

**Photos:** take a photo of the cabinet from a phone browser, tap each part a repair would start from, say what it is. A finding that names the part then shows the photo with a red dot. *Beta.*

### Findings

<img src="../images/screenshots/findings.webp" alt="LK On findings" width="600">

*Findings (demo data).*

What the device noticed, newest first, filtered by *Act now*, *Look into it*, *Note*, *Repaired*. Examples: a signal in the wrong state for this step, a movement that did not happen, the controller answering slowly, a response that grew slower over weeks (with day-by-day numbers), a stuck feedback, a level drifting from its norm, a sensor that does not answer.

Each finding says the rung and the part to look at and where the part physically is. With a wiring table, several inputs that lose their supply together are reported as one finding. A stop with no known cause stays **Cause not known**.

- **What I decided:** the device works out the running value, the parts counter, fault values, the mode selector and the mechanisms by itself and lists its decisions. When it can't tell, it asks.
- **Health score:** 0 to 100 per mechanism, compared with what that mechanism itself used to do. Slow changes are noticed over weeks.
- **Repaired:** the mechanic picks what was done (replaced the sensor, adjusted, cleaned, reset, reconnected a wire, other). The device records who and when, counts cycles and says by itself whether the symptom is gone.

*Beta.* Findings are for mechanics and administrators; operators don't see this page.

### Stops

<img src="../images/screenshots/kiosk-stops.webp" alt="LK On stops list in kiosk mode" width="720">

*Stops, as the operator sees them in kiosk mode (demo data).*

Every time the machine stood still: when, how long, why. Periods from today up to 400 days, CSV export. Short stops (under a minute) are counted separately: "the ones nobody writes down". The cause is the standing alarm, else the open finding, else *Cause not known*. "Where the time went" by cause and by mechanism. The 90-day alarm history is here too. *Released* as a screen; causes from findings follow the beta diagnostics.

### Replay

The minute before and the minute after a stop, played back like a video (1×, 4×, 16×, one change at a time). Shows the values that changed, a machine map lit by what moved, small charts, and **Show on the ladder**, which freezes the ladder as it stood at that instant. Only what was recorded; nothing is filled in between records. *Beta.*

This is the part for understanding a stop, not only clearing it: a mechanic who was not there can watch how the machine got to it, step by step. It works for stops still in the event recording (about 7–10 days on a busy machine).

### Program

<img src="../images/screenshots/ladder.webp" alt="LK On live ladder view" width="520">

*Live ladder (demo data).*

- **Live ladder:** the controller's `.L5X` rung by rung with live values on every operand, real tag names and rung comments. Read-only, for administrators. It is a snapshot of the file a person loaded: the device can't read the program out of the controller, and online edits made after the export are not shown. *Released.*
- **Why is it off?** For any on/off signal: every rung that writes it, which conditions are met or not, down to the physical input the logic waits for or a signal nothing in the ladder writes. Tells "held off by a PLC condition" from "the PLC did its part, the machine did not answer". *Released.*
- **What if?** Change the value a contact reads and see how the saved program would answer. Nothing is written to the controller. Timers, counters and math are not simulated. *Beta.*
- **Program versions:** every `.L5X` loaded is kept (newest 30) with a rung-by-rung diff. Hints when the running program may differ from the file. *Beta.*
- **Shadow run:** the device runs the saved program itself ten times a second on the values it reads and compares the result with the controller's outputs. A lasting disagreement becomes a finding (program changed, a force or jumper, an input that doesn't match its module). Follows simple rungs only; writes nothing. *Beta.*
- **Live tags:** every controller value, twice a second, with search, bit expansion, UDTs and arrays, I/O modules point by point. Toggle and Write only on unlocked tags. *Released.*
- **Open format export:** the stored program as PLCopen XML for another PLC brand. *Experimental.*

### Shifts, dashboards, alarms

- **Shifts:** one card per shift: parts made, time run, time stood still, stops, against the plan. Optional OEE (availability × performance × quality); quality needs a bad-part counter, otherwise OEE is not shown. *Released*; OEE card *beta*.
- **Downtime report:** where the lost time went, by cause, up to 400 days. *Released.*
- **Overview:** what the machine does now, parts against plan, stops and the biggest cause. A tile missing its input says what is missing instead of showing zero. *Beta.*
- **Dashboards of widgets:** charts with limit lines, gauges, counters, state timelines, error-code top-5, sequencer time per step and more; every widget can explain how its number is computed; CSV export. **Dashboards the program suggests** proposes up to five from the PLC program. *Released.* Energy per part: *beta*.
- **Alarms:** rules on recorded values (above, below, outside a band, equal, on/off, fault code) with hysteresis and minimum duration; from templates, from the program's alarm bits, or from sensor presets (vibration per ISO 10816 zones, bearing temperature, motor current per NEC 430.32). *Released.*
- **Notifications:** Telegram or WhatsApp, with an optional morning digest. These are third-party services; WhatsApp is paid. *Released.*
- **Fault code lookup:** built-in fault tables from vendors' manuals. Type the code as the machine shows it. *Released.*

### Controller and drives

- **Controller health** (Logix, once a minute): identity, Run/Program mode, modules by slot (OK, does not answer, fault, not the one in the program), the controller's clock against the device's, the last ten changes. *Beta.*
- **Drive parameters (PowerFlex):** a daily snapshot of every drive's parameters and what changed since. Read only. *Beta.*
- **Control cabinet card:** modules from the program with catalog number, revision and slot. *Beta.*
- **Recovery readiness:** what is saved for the day the controller, panel or a drive dies (program with fingerprint, HMI export, drive parameters, backup age). *Beta.*

---

## Recording and history

- Starts on its own when the device connects to the controller.
- Every on/off signal and I/O bit is recorded on change into an event ring on disk (about 7–10 days on a busy machine).
- Numeric tags: on change with a deadband, or every N seconds. Up to 200 join automatically on the first connect.
- History: raw 30 days, hourly averages 1 year, daily averages 5 years, on the device.

---

## Inputs, outputs and serial

- **Four isolated inputs** (5–24 V DC) appear as tags `LK.IN1`…`LK.IN4`: an andon button, a running contact, a door switch.
- **Four outputs** drive a stack light or a horn from an alarm, a lost PLC, a stopped line, a tag condition or a panel button. Outputs are off when LineKeeper is not running. Wire only indicators to them, never anything that moves or starts a machine.
- **RS-485** carries Modbus RTU to a PLC or sensors (two-wire half-duplex; no built-in 120 Ω termination). **RS-232 #1** is the service console by default.
- **External sensors** on RS-485 (temperature, vibration, current, energy) are read alongside the PLC, for what the PLC doesn't see. A library covers a few models; others by a custom map. *Beta.*
- **Run hours from motor current** for a machine with no PLC counter. *Beta, not yet bench-verified.*

---

## Several machines on one device

One profile per machine, each with its own PLC address, tags, panels, dashboards, alarms and history. Only one machine is connected at a time; switching stops the recorder and disconnects first. *Released.*

---

## People and access

- **Roles:** Operator (panel, alarms, stops, shifts, dashboards), Mechanic (a named person; also Findings, Why?, Replay, Repaired), Administrator (everything), Viewer (read-only, off by default).
- **Sign-in on the device:** name and 4–6 digit PIN, an RFID badge on a USB reader (125 kHz or 13.56 MHz), or a key switch wired to an input. A person's name goes on every value they write and every repair they mark.
- **Audit log** of every sign-in, write and unlock (last 20,000 entries).
- **Writes** go through a per-tag unlock list. Tags in a safety program or named "safety*" are blocked (a naming heuristic, not a safety function).

---

## Network and remote access

- Wired (DHCP or static) and Wi-Fi, set from the screen. Setup hotspot `LineKeeper-XXXX` when there is no network.
- Web interface at `http://<address>:5000` or `http://linekeeper-XXXX.local:5000`. Announced over mDNS so LK Go finds it.
- The machine-side port carries no default route: nothing on the machine network reaches the internet through the device.
- **Remote viewing over your own Tailscale VPN**, optional and off by default, per person and revocable. Over a VPN or any proxy every write and every alarm acknowledgment is refused with a logged 403. Remote access can be closed or narrowed remotely, never opened or widened.
- **Remote control from a phone, with a physical key:** one person can start prepared functions (pulse, hold-to-run, setpoint) from LK Go or a browser on the plant network, only while a key switch at the device is turned from LOCAL to REMOTE. The window is time-limited; a broken wire reads LOCAL; a beacon, horn and countdown warn people before motion; a machine-safety review must be recorded before any function that moves the machine is enabled. Not a safety function; the phone is not an emergency stop.

More in [Security and data](security.md).

---

## Backup and updates

- Export the configuration as one `.json`, the whole machine as one `.zip`, or to a USB stick (config, recent events as CSV, learned model, PLC program, HMI export, log).
- Updates: only Ed25519-signed releases, installed when an engineer presses Update or from a USB stick. Three failed starts roll back to the previous release. Factory reset needs an engineer and the word RESET.

---

## Works with

- **LK Up** (beta link): stops become downtime, run hours become meters, *Call maintenance* and repeated findings become requests, and the machine's record from LK Up shows on the device. Needs LK Up 0.20+ and LK On 1.41+. See [How it works](how-it-works.md#how-lk-on-and-lk-up-work-together-beta).
- **LK Go:** finds LK On devices on the network and copies dashboards and operator panels both ways.

---

## Honest limits

- Not a certified HMI and not a safety device. The PLC's safety program, lockout/tagout and guards stay in charge.
- A temporary bridge and a diagnostics tool, not a permanent replacement for the machine's panel.
- Writes happen only from the device's own screen (or a phone on the plant network with the key turned), per tag, unlocked by the customer's qualified person, and stay the customer's responsibility. Over the internet it is view only, always.
- Diagnostics are beta.
- The device can't read the program from the controller; the ladder shows the `.L5X` a person loaded.
- S7-1200/1500 need PUT/GET and non-optimized DBs; S7 and Modbus carry no tag names. PowerFlex drives are read-only; PLC-5 and Kinetix are experimental.
- The device does not encrypt its disk; it is meant to sit inside the cabinet.
- One machine connected at a time.
- Internet is only needed for alarm messages, optional remote access and updates.
