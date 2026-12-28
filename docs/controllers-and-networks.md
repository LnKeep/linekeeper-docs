# Controllers and networks

## Supported controllers

| Controller | Protocol | LK On | LK Go | Tag names |
|---|---|---|---|---|
| Allen-Bradley ControlLogix, CompactLogix | EtherNet/IP (CIP) | Yes, reads and writes | Yes, reads; writes with Pro | From the controller, including UDTs, arrays, timers, counters and I/O modules |
| Allen-Bradley SLC-500, MicroLogix | PCCC over EtherNet/IP | Yes | Yes, reads; writes with Pro | Data files (N7, B3, T4…), optional tag map |
| Allen-Bradley PLC-5 | PCCC | Experimental | Experimental | Data files |
| Allen-Bradley Micro800 | | Not listed | No | |
| PowerFlex drives | EtherNet/IP | Read only | Read only: 520-series (523, 525); 750-series, 70/700 and 4-class not verified on real drives yet | |
| Kinetix drives | EtherNet/IP | Experimental, read only | No | |
| Any CIP device | EtherNet/IP | Read only, from a tag map | No | Tag map |
| Siemens S7-300/400/1200/1500 | S7comm | Yes | Yes | None in the protocol: memory scan, tag map or symbol export |
| Modbus TCP devices | Modbus TCP | Yes | Yes | None in the protocol: memory scan, tag map or symbol table |
| Modbus RTU devices | RS-485 / RS-232 | Yes | No | Tag map |
| OPC UA servers | OPC UA | Yes | No | From the server |

LK Up does not connect to PLCs. It gets machine data from LK On (beta link) or from people.

### Siemens S7-1200 and S7-1500

Two CPU settings are needed:

- **PUT/GET access** allowed in the CPU's protection settings.
- **Optimized block access** unticked on the data blocks you want to read.

These are CPU access settings, not program changes. When the CPU refuses, LK Go shows the exact TIA Portal fix instead of timing out. A data block with optimized access doesn't answer and isn't listed.

### Modbus and S7 without names

Modbus and S7 carry no tag names. Three ways to get readable values:

1. **Memory scan.** Leave the tag map empty and LK On lists what answers: `MW0`, `M0`… on Modbus; `I0.0`, `Q0.0`, `M0.0`, `DB5.DBW0`… on S7. Name the values that matter later.
2. **Tag map.** One line per value with its address and name.
3. **Symbol export.** Hand LK On the programming software's export (Schneider Control Expert `.xsy`, Machine Expert Basic CSV, or any table with an address column and a name column). The device writes the tag map from it.

In LK Go you add addresses (`DB1.DBD4`, `M0.0`, `IW2`, `40001`) with type and scaling.

### Schneider controllers with OPC UA

A Schneider controller with an OPC UA server (PacDrive LMC, M241/M251/M262, M580) shows in LK On's *Find PLCs* as an OPC UA server. The names come from the controller with no tag map.

---

## Ports

| Port | Protocol | Who uses it | Direction |
|---|---|---|---|
| TCP 44818 | EtherNet/IP | LK On, LK Go | Outbound to the PLC |
| TCP 102 | S7comm | LK On, LK Go | Outbound to the PLC |
| TCP 502 | Modbus TCP | LK On, LK Go | Outbound to the PLC |
| TCP 4840 (typical) | OPC UA | LK On | Outbound to the OPC UA server |
| TCP 5000 | HTTP | LK On web interface | Inbound on the plant side |
| TCP 80 | HTTP | LK On, redirect to 5000 | Inbound on the plant side |
| UDP 5353 | mDNS `_linekeeper._tcp` | LK On announces itself, LK Go listens | Local network |
| TCP 8420 | HTTPS | LK Up server | Inbound from phones and browsers on the plant network |

Some plant firewalls block EtherNet/IP, S7 or Modbus between networks. If a laptop on the same network can't reach the PLC either, the products can't.

No product opens a port to the internet. More in [Security and data](security.md).

---

## Reaching the PLC from a phone

LK Go talks to the PLC directly. The phone needs a network path to it:

- **Plant Wi-Fi that routes to the PLC network.** Check with IT; many plants keep the machine network separate.
- **A wired adapter.** A USB-C or Lightning Ethernet adapter into a spare port on the machine's switch puts the phone on the machine network directly.
- **A test:** if a laptop on that network can ping the PLC, the app can connect.

Adapters, Wi-Fi bridges and when you don't need them: [lnkeep.tech/gear](https://lnkeep.tech/gear). A walk-through: [Connect to a PLC over Wi-Fi](https://lnkeep.tech/connect-to-plc-via-wifi.html).

---

## Finding devices

### Finding PLCs

- **LK On:** *Find PLCs* scans the network for EtherNet/IP, Modbus and OPC UA devices and fills in the connection form.
- **LK Go:** one scan fingerprints EtherNet/IP, Modbus and S7 devices on the phone's subnet and recommends a protocol for each.

A scan only sees the subnet you are on. If the PLC is behind a VPN, a router or on a segmented network, enter its IP address by hand.

### Finding LK On devices from LK Go

1. LK Go browses for LK On devices over mDNS.
2. If nothing answers within about two seconds (common on networks that block multicast, or behind routers), it checks port 5000 across the phone's own subnet and confirms each device that answers.
3. A device on another subnet can always be added by address under *Add device by address*.

### Networks with two routers (double NAT) or a remote-access gateway

Broadcast and multicast discovery stop at a router. When a machine sits behind its own router or a remote-access gateway, devices on the other side won't show up in a scan, even though they can be reached by address. In that case:

- Find the device's or PLC's IP address (on the device's own screen, in the router, or from the machine's documentation).
- Add it by address in LK Go, or enter it in LK On's connection form.
- Make sure the route between the two networks allows the ports above.

### LK On on the network

- Wired (DHCP or static) and Wi-Fi, set from the screen.
- When the device has no network, it starts a setup hotspot `LineKeeper-XXXX` within about 90 seconds.
- The interface is at `http://<device-address>:5000` or `http://linekeeper-XXXX.local:5000`. The address is shown on the device under *Setup → Network and remote*.
- The 7-inch model has two Ethernet ports. The machine-side port carries no default route, so nothing on the machine network reaches the internet through the device.
- Optional remote viewing over your own Tailscale VPN. LK On can act as a subnet router so a programmer can reach the PLC's own address; this is opened and closed per person. Writes over a VPN are refused.

### LK Up on the network

- The server listens on `https://<server-address>:8420`. The address is in the Mac app's menu, the Assistant on Windows and Linux, and *Settings → Server* in the web app.
- Phones trust the server by scanning the plant QR, or by installing its certificate from the trust page (`/trust`).
- The Windows installer opens port 8420 in Windows Firewall. The Linux install opens it when ufw or firewalld is active.
- If the port is taken on a Mac, the menu offers *Change port*.
