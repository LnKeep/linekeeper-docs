# Why LineKeeper

What it does differently, and where it is still behind.

## What is different

**It starts from the controller, not from a form.** Most maintenance records depend on someone typing in what happened after the repair. The PLC already knows when the machine stopped, which alarm came first and which input it was waiting for. LK On records that by itself, so the record is a by-product of the machine running, not extra work.

**It explains, in plain words.** A finding names the rung, the part and where the part physically is ("Input 7 of the card in slot 1"). *Why is it off?* follows the ladder down to the input the logic is waiting for and tells a control problem from a mechanical one. A stop it can't explain stays "Cause not known" instead of a guess.

**It helps you understand the problem, not only fix it.** An answer gets the machine running. Replay shows how it got to the stop: the minute before and the minute after, one change at a time, from what your own machine recorded. A mechanic who understands how a stop happened can work on keeping it from coming back. LK On does not promise that it won't. *Replay is beta.*

**It reads the program without a license.** LK On shows the `.L5X` as live ladder; the free [L5X viewer](https://lnkeep.tech/l5x-viewer.html) reads it in a browser. No Studio 5000 seat is needed to see why an output is off.

**It gets a machine running when the panel dies.** LK Go puts live values on a phone in about 15 minutes and, with Pro, start/stop buttons. LK On rebuilds the operator panel from the old project or the PLC program, and finds a tag when you press a button on the machine.

**Nothing leaves the plant.** No cloud account, no telemetry, no vendor access. LK On runs on the device, LK Up on your PC, LK Go on the phone. Over the internet, LK On only reads.

**The PLC program is never modified.** LK On writes only to the tags the plant's own qualified person unlocked; LK Go writes only with Pro, and only the tags on your panel or dashboard.

**Nothing per seat.** LK Up is free for every person in the plant. LK On and LK Go Pro are one-time prices with free updates.

**Your data can leave with you.** LK Up exports everything as CSV, Excel and JSON at any time, and imports from spreadsheets and other CMMSes.

**It is honest about status.** Released features are described in the present tense. Features in shipped software that are still being proven on real machines are marked *beta*. Things not shipped are marked *planned* and never presented as available.

**Built by maintenance people.** LineKeeper started from a field service technician's daily problem: arriving at a down machine with nobody able to say what happened.

## Compared with common alternatives

| Situation | Usual answer | With LineKeeper |
|---|---|---|
| HMI panel died, replacement is weeks away | Wait, or rent an engineer with a licensed laptop to rebuild screens | LK Go on a phone today; LK On on the machine as a stand-in panel |
| Need to know why a machine stopped | Ask around, read the alarm banner, connect a laptop | LK On records every stop with the minute before and after, and names where to look |
| Need a CMMS | Per-seat cloud subscription | LK Up, free, on your own PC |
| Need dashboards for one machine | A SCADA project | LK Go dashboards (free), or LK On with 24/7 history |
| Need to read the PLC program | A Studio 5000 license | LK On live ladder, or the free browser viewer |

A comparison of LK Up with MaintainX, UpKeep, Limble and Fiix, including where LK Up is still behind, is on [lnkeep.tech](https://lnkeep.tech/lk-up-vs-maintainx-upkeep-limble-fiix.html).

## Where it is still behind

- LK On's diagnostics are beta. They are being proven on real machines now.
- LK On is a preorder; the first batch ships within 8 weeks of order.
- HMI import reads FactoryTalk View and CSV exports only. View Designer, Optix, TIA Portal / WinCC and Weintek are not read yet.
- LK On can't read the program out of the controller; it works from the `.L5X` a person exports.
- LK Up runs on one PC that must stay on.
- No third-party security audit yet.
- A small company: support comes from the people who build the products, which is fast but not a 24/7 call center.

## What it is not

- Not a certified HMI.
- Not a safety device. Never use it for safety functions.
- Not a permanent replacement for a machine's panel.
- Not a promise to prevent any particular failure.
