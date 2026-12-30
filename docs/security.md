# Security and data

The full page, kept up to date: [lnkeep.tech/security.html](https://lnkeep.tech/security.html).

## What leaves the plant

Nothing by default. None of the three products sends telemetry, analytics, crash reports or an update check. Fonts are bundled.

| Product | What can leave, and only if you turn it on |
|---|---|
| LK Go | Nothing. Only the App Store or Google Play for the app itself. |
| LK On | Telegram or WhatsApp alarm messages; Tailscale (your own VPN, view only); the update channel (a signed manifest fetched only when an engineer presses Update, or a USB stick); the link to LK Up on the plant network. All off until an engineer turns them on. |
| LK Up | A Telegram bot; email through the mail server you name; webhooks you configure; a push relay for phone notifications if you set one; your own identity provider for single sign-on. The server makes no update call. |

## What listens

No product opens a port to the internet, and there is no vendor access.

- **LK Go** listens on nothing. It only connects out to the controller (TCP 44818, 102, 502).
- **LK On:** web interface on TCP 5000 (HTTP, plant side), a redirect on TCP 80, mDNS `_linekeeper._tcp`. The history database listens on loopback only. The machine-side port has no default route.
- **LK Up:** HTTPS on TCP 8420 with its own local certificate authority (ECDSA P-256). Phones pin its fingerprint from the plant QR code.

## Writing to the PLC

- **Over the internet LK On reads and never writes.** This is fixed in the software, not a setting. It refuses every write and alarm acknowledgment over a VPN or proxy with a logged 403.
- **The PLC program is never modified.** Diagnostics only read.
- **On LK On, writes are unlocked per tag** by the plant's own qualified person, confirmed, and checked against limits.
- On the plant network, a write from a phone or browser to LK On needs the physical **LOCAL/REMOTE key** at the device. A broken wire reads LOCAL. No key assigned means no remote control.
- Motion is hold-to-run with a lease and a heartbeat; a lost connection writes zero.
- LK On blocks tags with "safety" in the name; LK Go does not. This is a naming heuristic, not a safety function.
- Every write goes in the audit log (last 20,000 entries on LK On).
- **LK Go** without LK On talks to the controller over whatever network the phone is on, and has no connection through us. After the paid unlock it writes the tags you put on a panel or dashboard. If your own VPN brings the phone into the machine network, it can write there too, so decide who gets that VPN.
- **LK Up** controls nothing on the machine.

## Sign-in

- **LK Up:** passwords hashed with scrypt; passkeys; TOTP two-step sign-in with ten recovery codes; single sign-on over OpenID Connect with PKCE (Microsoft Entra ID, Google Workspace, Keycloak, Authentik). Passkeys and SSO work in web browsers, not in the phone app.
- **LK On:** roles Administrator, Mechanic, Operator, Viewer. PINs hashed with PBKDF2-HMAC-SHA256 (60,000 rounds). Five wrong PINs lock that name for a minute. The device's own screen is a locked browser: no desktop, no address bar.

## Updates and signing

- **LK On:** Ed25519-signed release manifest, SHA-256 checked, automatic rollback after three failed starts. Nothing updates itself. Signed release files are published in the public repository [zritel17/linekeeper-dist](https://github.com/zritel17/linekeeper-dist).
- **LK Up:** no update call. Versions are published on the site with SHA-256. The Mac app is notarized by Apple; the Windows installer and the programs inside it are code-signed by LineKeeper LLC; the Linux packages are not signed.
- **LK Go** and the LK Up phone apps come through the App Store and Google Play.

## Where data lives

| Product | Where | Export |
|---|---|---|
| LK On | On the device: configuration, events, learned model, history | CSV per tag, the whole machine as one file, USB export |
| LK Up | On your PC: one SQLite database, a change journal, a snapshot every night at 02:00 (fourteen kept) | CSV, Excel, JSON at any time |
| LK Go | On the phone only | Machine profile as a file |

Phones running LK Up keep an encrypted working copy for offline use (AES-GCM-256, with the key in the phone's Keychain or Keystore).

## What is not claimed

- Not a certified HMI and not a safety device.
- No third-party penetration test or security audit yet.
- No encryption at rest by LineKeeper. Use disk encryption on the LK Up PC, and keep the LK On device inside the cabinet.
- No promise that Windows shows no warning for the LK Up installer. It is code-signed; the uninstaller is not.
- Not protected against what is outside LineKeeper's code: another program writing straight to the PLC, someone signing in to the device's operating system, a power loss mid-command.

LineKeeper is a young, small company. The people who build the products answer security questions directly; send a questionnaire through the [support page](https://lnkeep.tech/support.html).

## Planned

An optional online LK Up server hosted by LineKeeper: an off-site copy, the main server for a plant with no PC, or a way to try before installing. End-to-end encryption, who holds the keys, the host and its country and the terms are not decided yet. They will be written on the [security page](https://lnkeep.tech/security.html#online) before any customer's data goes there. Nothing on the plant network will depend on it.
