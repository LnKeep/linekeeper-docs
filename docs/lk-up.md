# LK Up (LineKeeper Up)

Free maintenance management software (CMMS). One program runs on the plant's own Mac, Windows or Linux PC (the server). Technicians and everyone else use it from a phone or a browser on the plant network, offline where the Wi-Fi ends, and it syncs later.

LK Up records maintenance work. It controls nothing on the machine.

- Product page and download: [lnkeep.tech/up](https://lnkeep.tech/up)
- Manual: [lnkeep.tech/up/manual](https://lnkeep.tech/up/manual) (Spanish: [manual de usuario](https://lnkeep.tech/es/manual-de-usuario-lk-up.html))
- Twelve how-to videos: [lnkeep.tech/up#videos](https://lnkeep.tech/up#videos)
- Source code (Apache 2.0): [github.com/LnKeep/lk-up](https://github.com/LnKeep/lk-up)

**Status:** released. Current versions: Mac and Linux 0.24.0 (27 December 2026), Windows 0.23.1 (22 November 2026).

**Price:** free for every person in the plant, with no limit on people, machines or history. Never priced per seat. There is no paid plan; if anything paid is ever added it will be optional and flat per plant, and what is free today stays free.

---

## Platforms

| Where | What |
|---|---|
| Mac (server) | macOS 14 or later, Apple silicon or Intel. Signed with an Apple Developer ID and notarized. Also on the [Mac App Store](https://apps.apple.com/us/app/linekeeper-up-server/id6818917764) as LineKeeper Up Server (server 0.23.1 inside, Apple silicon only). |
| Windows (server) | Windows 10 or 11 64-bit, or Windows Server 2016 or later. Code-signed by LineKeeper LLC. Installs the server as a Windows service and the LineKeeper Up Assistant in the tray. |
| iPhone, iPad | [LineKeeper Up on the App Store](https://apps.apple.com/us/app/linekeeper-up/id6815968506) |
| Android | [LineKeeper Up on Google Play](https://play.google.com/store/apps/details?id=net.linekeeper.up), or the web app added to the home screen |
| Any browser | The web app at `https://<server>:8420` |
| Linux (server) | Debian 12 or Ubuntu 22.04 or later, 64-bit Intel or AMD. A package installs the server as a systemd service; a second one adds the LineKeeper Up Assistant for a PC with a desktop. An archive with an install script serves other distributions with systemd. The packages are not signed; compare the SHA-256. |

Installation: see [Getting started](getting-started.md#install-lk-up-for-the-plant).

---

## Requests from the floor

<p>
  <img src="../images/screenshots/tech-asset-scan.webp" alt="LK Up asset scan" width="360">
  <img src="../images/screenshots/phone-technician-home.webp" alt="LK Up technician home on a phone" width="360">
</p>

*Scanning an asset and the technician home screen (demo data).*

- **Report by QR code.** Anyone scans the label on a machine and reports a problem in the app, or on a public report page with no sign-in (English or Spanish, up to three photos). An administrator prints a QR poster per site or location.
- **"I see it too"** instead of a duplicate report.
- **"Is the machine stopped?"** marks the request critical and, with a machine chosen, starts its downtime.
- **Triage:** accept into a work order, merge, reject with a reason, reopen.
- **"Did it help?"** When the work is done, the reporter is asked. "No" opens a follow-up linked to the work.
- **Tell the mechanic:** an operator scans the machine and sends a few words, a photo or a voice note to every technician of the site. The mechanic answers *Seen*, *Fixed…* or *Make a work order*. **Quick fix** records a repair nobody wrote down. **Free tasks** lists work nobody has taken.
- **Operator checks** at shift start, shift end, after a washdown or after a stop. Every *No* goes to the mechanics.

## Work orders

<p>
  <img src="../images/screenshots/manager-work-orders.webp" alt="LK Up work orders" width="360">
  <img src="../images/screenshots/phone-work-order.webp" alt="LK Up work order on a phone" width="360">
</p>

*Work orders on the desktop and on a phone (demo data).*

- Asset, priority, assignee or team, due date, time estimate, from a template if wished.
- Start, Hold (with a reason), Done, Close, Reopen, with full history.
- Photos, comments with @mentions, voice notes, a timer and labour by person, parts used or reserved, costs, custom fields, required fields to close, signature on closing, PDF with the plant's logo.
- The Done sheet asks for cause, action taken and failure codes.
- Approval above a set cost.
- Checklists (pass/fail, numbers with limits, text, photo, meter, signature) and a procedure library with conditional items and versions. A failed item can open a corrective work order by itself.
- **Contractor link:** send one work order to an outside crew as a link; it shows only that job.
- Bulk edits, filters, saved views, CSV / PDF / Excel export.

## Preventive maintenance

<img src="../images/screenshots/manager-pm.webp" alt="LK Up preventive maintenance" width="720">

*Preventive maintenance (demo data).*

- By calendar (fixed or floating from when the work was done, with lead days) or by meter (every so many hours or units).
- The server creates each work order when its lead time begins.
- Preview of the next five due dates, postpone, pause, a monthly PM that absorbs the weekly one, inspection rounds over several machines.
- **While it is stopped:** offers the planned maintenance that fits a machine already down.
- **PM that caught nothing:** schedules that found nothing three times running, and machines that broke down although their PM was on time.

## Assets, parts and purchasing

- **Assets:** sites, locations, machines, sub-assemblies, each with a QR label, photos, documents with revisions, custom fields, criticality, manufacturer, model, serial, vendor and warranty. Asset templates. A floor plan with machines lit by state. Labels print on Avery 5160 sheets or 50×25 mm thermal.
- **Components:** serial-numbered motors, gearboxes and the like with their own history, sent out for repair with the vendor's RMA number.
- **Meters:** run hours or cycles, with a forecast of the next service. Can be fed by an LK On device (beta).
- **Tools:** check-out and check-in by scan, offline too.
- **Parts:** catalog, bill of materials per machine, several storerooms with transfers, minimums and maximums, reservations for work orders, blind counts by phone, parts not moved in 90/180/365 days, barcode scanning (Code 128, Code 39, EAN, UPC, ITF, Data Matrix, QR). Scanning an empty box offers *Reorder*.
- **Vendors** with price lists and document expiry reminders.
- **Purchase orders:** draft, approve above an amount, send, receive, keep the invoice. *Reorder everything below min* makes one draft per vendor.
- **GL codes and budgets** per site and fiscal year.

## Downtime and reliability

<img src="../images/screenshots/manager-reports.webp" alt="LK Up reports" width="720">

*Reports (demo data).*

- *Machine stopped* / *Machine running again* mark downtime, offline too.
- A new stop is *Not specified* until someone says why, so unexplained stops don't count as failures. Planned downtime doesn't lower availability or MTBF.
- Problem, cause and action codes (a starter set of 31 codes after ISO 14224) and the five whys.
- **Reports:** PM on time, downtime by reason and asset, MTBF, MTTR, availability, top problem codes, parts consumed, stale stock, labour and costs, technician load, spend, budget. Each exports to CSV, PDF and Excel. History is unlimited.
- **Report builder** without SQL, saved reports by email weekly or monthly.
- **Case PDF:** one page per machine for a meeting, including what the downtime cost if an hour's cost is set.
- **Manager's home:** open, overdue, on hold, new requests, machines down.
- **Wall board:** a screen with no sign-in that shows what is down at one site, refreshed every 30 seconds.

## Planning and people

- Calendar by week, month or team week, drag and drop to reassign.
- Teams, shifts, a roster with "who is on now", skills and certificates with expiry reminders.
- Roles: Operator, Technician, Manager, Administrator, Viewer, per site; custom roles.
- **Station mode** for a shared tablet with PIN sign-in.
- English and Spanish per person; light, dark, high-contrast and color-blind-friendly themes.

## Notifications and integrations

- In-app bell, Telegram and email through the plant's own mail server; a daily digest.
- **Telegram that listens:** report a problem by sending a machine code and a photo, reply "done" to finish your own work order.
- Private **calendar link** for your jobs.
- **Automation rules** for routing and escalation. A rule only fills an empty field or raises; it never overwrites what a person chose, closes, approves, deletes or touches money or stock.
- **REST API** with per-person tokens and an OpenAPI description.
- **Webhooks** (signed with HMAC-SHA256) to your own address, Slack or Microsoft Teams.
- **AI assistants through MCP** can read your records as one person, and write only with a token you mark for them.

## Offline work

Phones and browsers keep a copy of the data each person may see. Lists, machine pages, work orders, the calendar, search and reports work without the network. Reporting problems, marking machines stopped, moving work orders, checklists, time, parts and comments are saved on the phone first (encrypted per person) and sent on the next sync. After 72 hours without the server (adjustable) the phone asks for an online sign-in.

## Security

- Passwords hashed with scrypt; two-step sign-in (TOTP) with recovery codes; passkeys and single sign-on over OpenID Connect (Microsoft Entra ID, Google Workspace, Keycloak, Authentik) in web browsers.
- HTTPS inside the plant with its own certificate authority. A phone trusts the server by scanning the plant QR.
- Audit trail of every change; a separate server-only audit log of sign-ins, devices, passwords, backups and settings.
- **Electronic records mode** for plants that need 21 CFR Part 11 readiness (reasons for changes, signed checklist items, audit trail export). Readiness support, not a certification.

More in [Security and data](security.md).

## Moving in and out

- Import assets, parts, people, PM schedules and work order history from CSV or Excel with a preview. Free Excel templates on [lnkeep.tech](https://lnkeep.tech/equipment-list-template-excel.html) use the import's own columns.
- Reads exports from MaintainX, UpKeep, Limble and Fiix. These column maps come from the vendors' public documentation and have not yet been checked against a real export.
- Export everything as CSV, Excel or JSON at any time.

## Backups

A snapshot every night at 02:00 (newest fourteen kept), one more on demand, copies to another disk or network folder, and a change journal written every few seconds. A recovery keys file (locked with a passphrase) makes a restored server trusted by every phone. If the PC breaks, restore the newest snapshot on another Mac or PC and the phones reconnect to the same plant.

## Updates

The server makes no update call. New versions appear on [lnkeep.tech/up](https://lnkeep.tech/up) with the date and SHA-256. Mac: replace the app. Windows: run the newer installer. Linux: install the newer package over the old one. Data, certificate and every phone's trust are kept.

---

## Honest limits

- The server is one PC that must stay on. A dead PC means restoring from a backup, so back up to another disk.
- The phone apps update through the stores and can lag the web app.
- Passkeys and single sign-on work in web browsers, not in the phone app.
- Imports from other CMMSes are not yet tested on real exports.
- The database and snapshots are plain files, not encrypted by LK Up. Use disk encryption.
- Windows SmartScreen may warn while the new signature builds reputation; the uninstaller is not signed.
- No third-party security audit yet.

## Planned

- An optional online LK Up server hosted by LineKeeper. Not decided yet: end-to-end encryption and key custody, the host and its country, the terms. They will be written on the [security page](https://lnkeep.tech/security.html#online) before any customer's data goes there.
