<p align="center">
  <img alt="logo" width="180" src="logo.svg"/>
</p>

<h1 align="center">RongYuan Keyboard Driver CSWSH</h1>

<p align="center">
  <b>Cross-Site WebSocket Hijacking in the RongYuan Unified Keyboard Driver</b><br>
  Any website can inject macros, remap keys and execute commands on your machine - just by you visiting a page.<br><br>
  283 brands. 2507 devices. Zero authentication.<br>
  <i>Wubba lubba dub dub!</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CWE--942-CORS%20Misconfiguration-critical?style=flat-square" alt="CWE-942"/>
  <img src="https://img.shields.io/badge/CWE--306-Missing%20Auth-critical?style=flat-square" alt="CWE-306"/>
  <img src="https://img.shields.io/badge/CWE--862-Missing%20Authz-critical?style=flat-square" alt="CWE-862"/>
  <img src="https://img.shields.io/badge/CVE-PENDING-orange?style=flat-square" alt="CVE"/>
</p>

<p align="center">
  <b>Full technical report (PDF):</b> <a href="report/RongYuan_CSWSH_Report.pdf">report/RongYuan_CSWSH_Report.pdf</a>
</p>

---

## What is this?

**Shenzhen RongYuan Technology** is the OEM/ODM behind a unified Electron-based keyboard driver shipped under **283 different brand names** - Akko, Epomaker, AttackShark, MonsGeek, YUNZII, Fantech, Darmoshark, AJAZZ, and hundreds more.

The driver runs a gRPC-web server on `127.0.0.1:3814` that copies whatever `Origin` a request comes from into `Access-Control-Allow-Origin`, adds `Access-Control-Allow-Credentials: true`, and asks for absolutely no authentication. That means any website you visit can talk directly to your keyboard firmware.

> **Correction:** an earlier version of this README said the server returns `Access-Control-Allow-Origin: *`. That came from our own Linux re-implementation, not from the vendor driver. Testing the original driver on Windows shows it **reflects any Origin** (e.g. `https://example.com`) with `Access-Control-Allow-Credentials: true` and `Access-Control-Max-Age: 86400`.

No token. No nonce. No origin check. Nothing.

The driver is an Electron app that **runs in the background** as a system tray application. Most users launch it once to configure their keyboard and leave it running - or it starts automatically on boot. As long as the driver process is alive, the gRPC server on port 3814 is listening and accepting unauthenticated requests from any origin. The user doesn't need to have the driver window open - the background process is enough.

## What can an attacker do?

| Attack | What happens |
|--------|-------------|
| Macro Injection | Write arbitrary keystroke sequences into firmware memory |
| Key Remapping | Remap any key to trigger an injected macro |
| Command Execution | Chain the above to pop a shell on keypress |
| LED Control | Change your keyboard's RGB lighting |
| Device Enumeration | List all connected keyboards and their HID paths |
| Config Exfiltration | Read key matrix, macro slots, device settings |

All of this from a webpage. No install, no prompt, no warning.

---

## PoC

The included `index.html` demonstrates the full attack chain:

1. Discovers the connected keyboard via gRPC `watchDevList`
2. Writes a macro payload (Win+R - "cmd" - Enter) to firmware slot 0
3. Remaps the Enter key to trigger that macro
4. Press Enter - CMD opens

```bash
cd research
python3 -m http.server 8888
```

Open `http://localhost:8888` while the keyboard driver is running.

> **Heads up:** This PoC writes to macro slot 0 and remaps Enter. The remap is software-based (Electron keyboard hook) and resets when you close the driver. The macro data persists in firmware until overwritten.

---

## Attack Flow

```
┌──────────────┐ HTTP POST (CORS: reflected) ┌──────────────────┐
│              │ ──────────────────────────── │                  │
│  Malicious   │   gRPC-web on 127.0.0.1     │  RongYuan Driver │
│  Website     │       :3814                  │  (Electron App)  │
│              │ ◄──────────────────────────  │                  │
└──────────────┘    No auth, no origin check  └────────┬─────────┘
                                                       │
                                              HID Feature Reports
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │    Keyboard      │
                                              │    Firmware      │
                                              │  (macro storage, │
                                              │   key matrix)    │
                                              └──────────────────┘
```

---

## Who is affected?

The driver's device database has **2507 profiles** across **283 brands**. Here are the top 30:

| # | Brand | Devices | # | Brand | Devices |
|---|-------|---------|---|-------|---------|
| 1 | RongYuan (OEM) | 288 | 16 | Fantech | 32 |
| 2 | Akko | 214 | 17 | Darmoshark | 30 |
| 3 | Epomaker | 121 | 18 | LTC | 29 |
| 4 | FL-ESPORTS | 93 | 19 | KiiBoom | 25 |
| 5 | RoyalAxe | 73 | 20 | Dukharo | 24 |
| 6 | Keydous | 63 | 21 | DUSTSILVER | 22 |
| 7 | HexGears | 58 | 22 | EWEADN | 21 |
| 8 | MonsGeek | 55 | 23 | NOPPOO | 20 |
| 9 | Ducky | 42 | 24 | MEETION | 20 |
| 10 | YUNZII | 41 | 25 | DAGK | 19 |
| 11 | AttackShark | 40 | 26 | VKMS | 20 |
| 12 | AJAZZ | 40 | 27 | Keychron | 1 |
| 13 | Gamakay | 34 | 28 | IQUNIX | 1 |
| 14 | VGN | 32 | 29 | FEKER | 4 |
| 15 | WOMIER | 20 | 30 | LANGTU | 3 |

**+ 253 more.** Full list in [FINDINGS.md](FINDINGS.md).

---

## Technical Details

### gRPC-web Server

| Property | Value |
|----------|-------|
| Endpoint | `http://127.0.0.1:3814` |
| Protocol | gRPC-web-text (base64 protobuf over HTTP) |
| Service | `driver.DriverGrpc` |
| CORS | `Access-Control-Allow-Origin` = request Origin, `Access-Control-Allow-Credentials: true` |
| Auth | None |

### HID Commands

64-byte feature reports via vendor-specific HID interface (usage page `0xFFFF`):

| Cmd | Name | What it does |
|-----|------|-------------|
| `0x04` | FEA_CMD_SET_LEDPARAM | Change RGB lighting (in some device tables `0x04` is `FEA_CMD_SET_REPORT`) |
| `0x09` | FEA_CMD_SET_KEYMATRIX | Write full key matrix (9 pages) |
| `0x0A` | FEA_CMD_SET_KEYENABLE | Per-key config, macro binding |
| `0x0B` | FEA_CMD_SET_MACRO | Write macro data (56 bytes/page) |
| `0x10` | FEA_CMD_SET_FN | Used in the PoC key remap |
| `0x13` | FEA_CMD_SET_KEYMATRIX_SIMPLE | Single-key matrix write |

Names are the driver's own `FEA_CMD_*` constants. The driver contains several command tables for different device families, and the same code can mean different things in different tables.

### Macro Format

```
[repeat_lo, repeat_hi, keycode, action, keycode, action, ...]

action byte:
  0x80 | delay_ms  = key DOWN with delay
  delay_ms          = key UP with delay

Extended delay (4-byte entry):
  [keycode, 0x00, delay_lo, delay_hi]

Terminator: [0x00, 0x00, 0x00, 0x00]
```

### How key remap works on Windows

Key remapping is **software-based** - the Electron app hooks keyboard input and replaces keystrokes with macro playback at the OS level. Remap kicks in immediately after the gRPC command and stays active as long as the driver is running.

---

## Impact

| Factor | Value |
|--------|-------|
| Attack Vector | Network (any website) |
| User Interaction | None beyond visiting a page |
| Privileges Required | None |
| Scope | Changed - keyboard to OS command execution |
| Confidentiality | Low - config exfiltration |
| Integrity | High - arbitrary macro injection, key remap |
| Availability | Low - remap disrupts normal keyboard use |

### Real-world scenario

1. You have one of the 283 affected keyboards with the driver running
2. You visit a compromised or malicious website
3. The website silently writes a macro and remaps a key you use often
4. You press that key - attacker's payload executes
5. No prompt. No warning. No consent dialog. Nothing.

---

## How to fix this

Recommendations for the vendor:

1. **Stop reflecting Origin** - don't copy the request Origin into `Access-Control-Allow-Origin` on a localhost service that talks to hardware. Reject cross-origin requests or use a strict allowlist
2. **Add authentication** - per-session token or nonce that the legitimate UI knows but external websites can't guess
3. **Validate Origin** - check the Origin header and reject anything that isn't the driver's own UI
4. **Gate dangerous commands** - require user confirmation for macro writes and key remaps

---

## Timeline

| Date | Event |
|------|-------|
| November 2026 | Vulnerability discovered during authorized security research |
| December 2, 2026 | PoC confirmed working on Windows (Enter - CMD) |
| December 2026 | CERT/CC vulnerability report submitted |
| December 2026 | MITRE CVE request submitted |
| TBD | Vendor notification |
| TBD | Public disclosure |

---

## Legal

This research was conducted on **my own hardware** (AJAZZ ALUX68 PLUS, VID `0x3151`, PID `0x502D`) as authorized security research. No third-party systems were accessed. The PoC is provided for educational and defensive purposes.

---

<p align="center">
  <b>Discovered by <a href="https://github.com/RickiDevs">RickiDevs</a> (Elvin Latifli)</b>
</p>
