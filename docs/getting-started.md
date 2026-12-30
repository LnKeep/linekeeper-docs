# Getting started

Pick the section that matches your day.

- [A panel is dead right now](#a-panel-is-dead-right-now)
- [Set up LK On on a machine](#set-up-lk-on-on-a-machine)
- [Install LK Up for the plant](#install-lk-up-for-the-plant)
- [Prepare for a panel failure before it happens](#prepare-for-a-panel-failure-before-it-happens)
- [Try it without a PLC](#try-it-without-a-plc)

---

## A panel is dead right now

<img src="../images/panel-died.svg" alt="The day an HMI panel dies: triage, LK Go, operator panel, LK On">

1. **Start with the 10-minute triage guide:** [lnkeep.tech/line-down.html](https://lnkeep.tech/line-down.html). It helps rule out the simple causes first.
2. **Get the phone onto the machine network.** Use plant Wi-Fi that routes to the PLC network, or a USB-C / Lightning Ethernet adapter into a spare switch port. If a laptop on that network can ping the PLC, the phone can connect.
3. **Install LK Go** (free): [App Store](https://apps.apple.com/us/app/linekeeper/id6791371574) (listed as "LineKeeper") or [Google Play](https://play.google.com/store/apps/details?id=net.linekeeper.plc_dashboard).
4. **Scan the network.** One scan finds EtherNet/IP, S7 and Modbus devices on the subnet. Tap the controller to fill in the connection.
5. **Find the values.** On Allen-Bradley Logix the tag list comes straight from the controller. On Siemens S7 and Modbus you add addresses and name them.
6. **Build the operator panel:** start/stop buttons, jog, setpoints, lamps. If you have the old panel's FactoryTalk View export or a tag CSV, the free [HMI project converter](https://lnkeep.tech/hmi-converter.html) turns it into an LK Go screen in the browser.
7. **Writing to the PLC needs Pro** ($59.99, one-time). Setpoints and switches ask for confirmation; panel buttons act on the press.

Live values on the phone take about 15 minutes. A full operator screen takes minutes if a copy was saved in advance, and about an hour of work without one.

If the replacement panel is weeks away, LK On can be mounted on the machine as the operator screen in the meantime. Its **Restore control** wizard rebuilds the panel from the old project or the PLC program (`.L5X`). LK On also finds a tag when you press a button on the machine.

> LK Go and LK On are a temporary bridge, not a certified HMI and not a safety device. The PLC's safety program, lockout/tagout and guards stay in charge.

---

## Set up LK On on a machine

What you need: the device powered (DC supply, see [LK On hardware](lk-on.md#hardware)), a network path between the device and the PLC (a cable to the machine's switch, or the same plant network), and a phone or computer for the first minutes.

1. **First boot.** The device shows a short setup wizard on its own screen: create the administrator password, then connect to Wi-Fi or skip it if you only use the wired port.
   - No screen in reach, or no network? Within about 90 seconds the device starts its own Wi-Fi hotspot `LineKeeper-XXXX`. Join it from a phone or laptop and the setup wizard opens as a captive portal. The hotspot password is in the [manual](https://lnkeep.tech/user-guide.html).
2. **Open the interface** on the device's screen, or in a browser at `http://<device-address>:5000`. On most networks `http://linekeeper-XXXX.local:5000` also works (XXXX is printed on the device).
3. **Sign in** as Administrator.
4. **Connect to the PLC.** In *Setup → Connection and recording*, press **Find PLCs**. The device lists the controllers it sees (EtherNet/IP, Modbus, OPC UA). Tap one, or choose the protocol by hand and enter the IP address (plus slot for Logix and S7, port and unit ID for Modbus). Press **Connect** and tick **Auto-connect**.
5. **Get the operator panel back** (if you are replacing a dead panel): *Panel → Restore control*.
6. **Recording starts by itself.** Every on/off signal is recorded on change; up to 200 numeric tags join the history on the first connect. Prune or add tags under *Setup → Connection and recording → Recorder*.
7. **Give the device the program.** *Setup → Machine knowledge → Files → Add a file* takes the `.L5X` export, the old panel's project, a Modbus symbol table, a wiring table or a photo. The device recognises each file by its content and says what applying it would do.
8. **Check:** a green connection lamp in the top bar, fresh values on the dashboard within a minute, auto-connect on, an operator password set, the configuration exported.

From here: the **Now** screen tells what the machine is doing in one sentence; **Stops** lists every stop; **Program → Ladder** shows the program live. See [LK On](lk-on.md).

**No machine at hand?** Choose *PLC emulator* in the equipment list. The device connects to a built-in demo line with synthetic tags.

---

## Install LK Up for the plant

LK Up is one program per plant. Pick a computer that stays on:

- **Mac:** macOS 14 or later, Apple silicon or Intel.
- **Windows:** Windows 10 or 11 (64-bit) or Windows Server 2016 or later, with an administrator account for the installation.
- **Linux:** Debian 12 or Ubuntu 22.04 or later, 64-bit Intel or AMD, with an account that can use `sudo`.

Download it from [lnkeep.tech/up](https://lnkeep.tech/up#download). The version, date and SHA-256 checksum are next to each button.

### Mac

1. Open the disk image, drag **LineKeeper Up** to Applications and open it. It is signed with an Apple Developer ID and notarized.
2. The welcome window shows the data folder and the port. Press **Install and start**.
3. The lamp in the menu bar turns green: the server is running.

### Windows

1. Run the installer (code-signed by LineKeeper LLC). If SmartScreen warns, click *More info*, check that the publisher reads LineKeeper LLC, then *Run anyway*.
2. The installer sets up the server as a Windows service, opens port 8420 in the firewall, trusts the plant certificate in this PC's browsers and installs the **LineKeeper Up Assistant** (a tray lamp).
3. The Finish page shows the first administrator invite code; the Assistant signs in with it and opens Setup.

### Linux

1. Download the server package and, for a PC with a desktop, the Assistant package. In the folder with the files run `sudo apt install ./lkup-server_<version>_amd64.deb ./lkup-assistant_<version>_amd64.deb`.
2. The install sets up the server as the systemd service `lkup`, opens port 8420 when ufw or firewalld is active, trusts the plant certificate on this PC and prints the first administrator invite code.
3. Open the **LineKeeper Up Assistant** and press **Read the first invite**; it signs in and opens Setup. Without a desktop, run `sudo lkup setup` in a terminal: the same eight steps.

### The eight setup steps (Mac, Windows and Linux)

1. **Server** is running.
2. **Certificate** trusted in this computer's browsers.
3. **Administrator:** name, email, password.
4. **Plant:** organization name and first site.
5. **People:** a manager and a technician, each with an invite code.
6. **Phone:** scan the invite QR with the LineKeeper Up app.
7. **First task:** a work order for the technician. When they start it and mark it done on the phone, the whole path works.
8. **Backup:** a first backup (and, on Windows and Linux, a folder for automatic copies).

About half an hour from the download. Then import machines and parts from a spreadsheet and print QR labels.

### Phones and other computers

- **App:** LineKeeper Up on the [App Store](https://apps.apple.com/us/app/linekeeper-up/id6815968506) or [Google Play](https://play.google.com/store/apps/details?id=net.linekeeper.up). Scan the plant QR once.
- **Browser:** open `https://<server-address>:8420`. The first time, install the server's certificate from its trust page (`/trust`) and check the fingerprint against the plant poster. Add it to the home screen to use it like an app, offline included.
- **Shared tablet at the line:** an administrator makes it a *station*; people sign in with a PIN.
- **Screen on the wall:** a *wall board* address with no sign-in shows what is down at one site.

See [LK Up](lk-up.md).

---

## Prepare for a panel failure before it happens

Do this while the old panel still works:

1. Install LK Go and connect to the machine's PLC.
2. Name the tags behind the buttons you need: from the tag browser on Logix, as named points on S7 and Modbus.
3. Build the operator panel and save the **machine profile**. Export it and keep a copy where the next person can find it.
4. Keep the PLC program export (`.L5X`) and the panel's project export somewhere safe. LK On keeps them on the device and shows what is and is not backed up on its *Recovery readiness* card (beta).

---

## Try it without a PLC

- **LK Go:** a built-in demo line (two virtual PLCs, a packager that jams). Every Pro feature is free there.
- **LK On:** the [interactive demo](https://lnkeep.tech/demo) runs a simulated bottling line, its ladder program and LK On's 10-inch screen in the browser. Open the guard, jam the capper, stick a valve and watch the device explain it.
- **LK Up:** a demo plant inside the app.
