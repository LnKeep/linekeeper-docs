# Troubleshooting

If you're stuck, write through the [support page](https://lnkeep.tech/support.html). Include the product, the controller family and model, what you did and what happened. A line that is down is answered first.

## LK Go

| Symptom | What to check |
|---|---|
| The scan finds nothing | Is the phone on the same network as the PLC? If a laptop on that network can't ping the PLC, the phone can't reach it either. Plant Wi-Fi is often separate from the machine network; try a wired Ethernet adapter. If the PLC is behind a router or VPN, add it by IP address. |
| An S7-1200/1500 refuses to connect | Enable PUT/GET in the CPU's protection settings and untick optimized block access on the DBs you read. The app shows the exact TIA Portal steps. |
| A port answers but refuses data | The scan card says so and gives the fix. |
| Modbus or S7 shows no tag names | These protocols carry none. Add addresses and name them. |
| Buttons on the panel don't write | Writing needs Pro, and each tag must be unlocked. |
| LK On device isn't found | LK Go looks over mDNS, then checks port 5000 on the phone's own subnet. A device on another subnet must be added by address. |

## LK On

Work top to bottom: power → network → connection → recording → display.

| Symptom | What to do |
|---|---|
| Screen is dark | Tap it. Still dark: check the power supply and cable. |
| Can't open the interface from a browser | Be on the same network. Read the address off the device's screen (*Setup → Network and remote*), or use `http://linekeeper-XXXX.local:5000`. Use `http://` and port `:5000`. |
| A Wi-Fi network `LineKeeper-XXXX` appeared | The device lost every network and is waiting to be set up. Join it; the setup page opens. Pick the plant Wi-Fi again or check the cable. |
| "Invalid password" | Check the role: Operator and Administrator have different passwords. A lost administrator password is reset from the device's service console (see the manual). |
| *Connect* fails | Check the IP and slot (usually 0). Try *Find PLCs*. Put the device on the PLC's subnet. Some plant firewalls block TCP 44818, 102 or 502. |
| Connected, but no tags | Modbus and S7 carry no names. With an empty tag map the device scans memory; an empty list means nothing answered. On Modbus check unit ID and port. On S7-1200/1500 allow PUT/GET and check rack and slot. |
| "Reconnecting…" for minutes | Reseat cables at the device and the cabinet; check the PLC is powered. The device keeps retrying. |
| "Data stale" all the time | The network path to the PLC is overloaded or flaky. Check cabling and switches. |
| A panel button doesn't respond | If the connection lamp isn't green, fix the connection first. If the tag is locked, an administrator unlocks it once. |
| A phone can't start a function | The key switch at the device must be on REMOTE and you must take control. Remote control works only on the plant network, never over Tailscale. |
| Ladder shows grey tags | The export is older than the program running now. Export a fresh `.L5X` and replace the file. |
| An alarm never fires | The tag must be in the recorder and active, and the recorder running. Check the condition's direction and the minimum duration. |
| Telegram or WhatsApp messages don't arrive | Is the channel enabled? Does the device have internet? For WhatsApp outside the 24-hour window, set a template. |
| Dashboard says "No data for period" | Add the tag to history. A period before recording began has no data. |
| Something broke after an update | A failed update rolls back by itself. If the interface misbehaves, hard-refresh the browser. |
| Anything else | Open *System logs* (click the status lamp). Send the last lines or a screenshot. |

## LK Up

| Symptom | What to do |
|---|---|
| The browser warns about the certificate | Install the server's certificate once from its trust page (`/trust`) and restart the browser. On iPhone or iPad, open the page in Safari. |
| The phone app can't reach the server | Check the phone is on the plant Wi-Fi and the address and port match *Settings → Server*. Run the connection check on the Connect page and send its report. |
| "Certificate changed" on a phone | Ask your administrator before choosing. It is expected only after the server was reinstalled with fresh data. |
| Windows Assistant is red after a reinstall | *Forget this server…*, then connect again with the new invite code from the installer's Finish page. |
| The service looks stopped right after Windows starts | The server waits for the network before it makes its certificate. Wait a minute. |
| Mac says the port is taken | Another program holds port 8420. Use *Change port…* in the menu. |
| A scanned code isn't found | Sync and try again. For a worn label, type the code printed under the QR. |
| *Needs attention* under Sync | The server refused a change. Fix what it names and *Retry*, or *Discard*. |
| Labels print without a working QR | Connect to the server once before printing, then print at 100%. |
| Lost the phone with the authenticator | Sign in with a recovery code. With no codes, an administrator resets two-step sign-in. |
| Firefox on the server PC still warns | Firefox has its own certificate store. Import the certificate from the trust page. |
| A page says *Online only* | Restricted documents, imports, exports, automations and webhooks need the server. |

When you write in, say what you were doing, what the page said, and the version numbers from *Settings → About*.
