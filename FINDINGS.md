# CSWSH Vulnerability — RongYuan Tech Keyboard/Mouse Driver

## Vendor
**Shenzhen RongYuan Technology Co., Ltd.** (深圳市榕源科技有限公司)
- Domains: `rongyuan.tech`, `qmk.top`
- Backend API: `api.rongyuan.tech:3814`, `api2.qmk.top:3816`
- Role: OEM/ODM — develops the unified Electron driver used by **283 brands** and **2507 device profiles**

## Affected Software
- **Application:** "AJAZZ Driver（R）" / RongYuan Unified Keyboard & Mouse Driver
- **Version tested:** V2.1.91
- **Framework:** Electron 22.3.15
- **Platforms:** Windows (Electron), macOS (Electron), Linux (3rd party port exists)
- **Distribution:** Each brand ships a rebranded copy from https://api3.rongyuan.tech:3816/product

## Vulnerability Summary
The driver runs a gRPC-web server on `127.0.0.1:3814` with:
1. **No authentication** — any process can send commands
2. **Origin reflection** — the request `Origin` is copied into `Access-Control-Allow-Origin` together with `Access-Control-Allow-Credentials: true`, so any website can call the driver (verified on Windows with `https://example.com`; `Access-Control-Max-Age: 86400`)

> Earlier versions of this document said `Access-Control-Allow-Origin: *`. That value came from our own Linux re-implementation of the service, not from the vendor driver, and has been corrected.

3. **No Origin validation** — no allowlist, no token, no nonce
4. **Full HID access** — the gRPC API exposes raw HID feature report read/write to the keyboard firmware

**CWE IDs:**
- CWE-942: Overly Permissive Cross-domain Whitelist (Origin reflection)
- CWE-306: Missing Authentication for Critical Function
- CWE-862: Missing Authorization

## Impact (Confirmed via PoC)
A malicious webpage can, without user interaction beyond visiting the page:
- **Inject macros** into keyboard firmware (command 0x0B) — e.g., Win+R → "cmd" → Enter
- **Remap any key** to trigger a macro (commands 0x0A, 0x10) — e.g., Enter → opens CMD
- **Change LED settings** (command 0x04)
- **Read device configuration** (commands 0x89, 0x93, etc.)
- **Enumerate connected keyboards** (watchDevList gRPC stream)

Demonstrated: visiting a webpage remaps the Enter key to open `cmd.exe` on Windows.

## Affected Brands (283 total, top 30 by device count)

| # | Brand | Devices | Notable Models |
|---|-------|---------|----------------|
| 1 | **RongYuan** (OEM) | 288 | (white-label) |
| 2 | **Akko** | 214 | 3061S HE, 3068B Plus, 5075B Plus, MOD007B |
| 3 | **Epomaker** | 121 | EP84, EP68, Eclair 75, DynaTab 75X |
| 4 | **FL·ESPORTS** (腹灵) | 93 | various |
| 5 | **RoyalAxe** | 73 | L75, L98, R68, R87, F75 |
| 6 | **Keydous** | 63 | NJ68, NJ80, NJ81 |
| 7 | **HexGears** | 58 | A1, V99, Y7, BOX 710 |
| 8 | **MonsGeek** (Akko sub-brand) | 55 | M1, M5, ICE75, FUN60 |
| 9 | **Ducky** (凯酷) | 42 | various |
| 10 | **YUNZII** | 41 | AL66, AL75, RT75, B75 PRO |
| 11 | **AttackShark** | 40 | K75, K86, K87, X65, X68 |
| 12 | **AJAZZ** | 40 | AK40Pro, AK692, AK816, AC067, ALUX68 |
| 13 | **Gamakay** | 34 | various |
| 14 | **Fantech** | 32 | Maxfit61, Maxfit81 HE, Maxfit108, Tanto |
| 15 | **比乐** | 32 | various |
| 16 | **Darmoshark** | 30 | K7 PRO, K8, TOP75, KT68PRO |
| 17 | **LTC** | 29 | various |
| 18 | **KiiBoom** | 25 | various |
| 19 | **Dukharo** | 24 | various |
| 20 | **DUSTSILVER** | 22 | D66, D84, K84, K61 |
| 21 | **EWEADN** | 21 | K68, K75, V82, V99, ZAP68 |
| 22 | **AJAZZ Mouse** | 21 | (mouse products) |
| 23 | **NOPPOO** | 20 | various |
| 24 | **MEETION** | 20 | various |
| 25 | **DAGK** | 19 | various |
| 26 | **VKMS** | 20 | various |
| 27 | **Keychron** | 1 | Q1 HE |
| 28 | **IQUNIX** | 1 | OG80 |
| 29 | **FEKER** | 4 | IK75, K75 |
| 30 | **LANGTU** | 3 | L8/L9/L10 RGB |

**Other notable brands:** Mambasnake, VGN, WOMIER, iRocks, LUMINKEY, Monka, MADCATZ, COX, Blacklyte, NuPhy-related, Skyloong, MechLands, Domikey, DURGOD, acer, and 250+ more.

## Device Statistics
- **Total device profiles:** 2507
- **Keyboards:** 2287
- **Mice:** 218
- **Unique brands/companies:** 283
- **All use featureReportByteLength: 65** (64-byte HID feature reports + report ID)
- **Common VID:** 0x3151 (12625) = ShenZhen RongYuan

## Technical Details

### gRPC-web Server
- Endpoint: `http://127.0.0.1:3814`
- Protocol: gRPC-web-text (base64-encoded protobuf over HTTP POST)
- Service: `driver.DriverGrpc`
- Key methods: `sendMsg` (send HID command), `watchDevList` (enumerate devices)

### HID Command Protocol
- 64-byte feature reports via vendor-specific HID interface (usage page 0xFFFF)
- Checksum modes: BIT7 (byte[7] = 0xFF - sum(bytes[0:7])), BIT8, NONE
- Key commands:
  - `0x04` FEA_CMD_SET_LEDPARAM — change RGB lighting (in some device tables `0x04` is FEA_CMD_SET_REPORT)
  - `0x09` FEA_CMD_SET_KEYMATRIX — write full key matrix (9 pages)
  - `0x0A` FEA_CMD_SET_KEYENABLE — per-key config (remap, macro bind)
  - `0x0B` FEA_CMD_SET_MACRO — write macro data (multi-page, 56 bytes/page)
  - `0x10` FEA_CMD_SET_FN — used in the PoC key remap
  - `0x13` FEA_CMD_SET_KEYMATRIX_SIMPLE — single-key matrix write
  - Names are the driver's own `FEA_CMD_*` constants; the driver has several command tables for different device families, and the same code can mean different things in different tables.

### Attack Chain (PoC)
1. Web page → gRPC-web POST to `127.0.0.1:3814` (server reflects the page's Origin)
2. `watchDevList` → enumerate connected keyboards
3. `sendMsg` with `0x0B` → write macro (Win+R → "cmd" → Enter)
4. `sendMsg` with `0x0A`/`0x10` → remap Enter key to trigger macro
5. User presses Enter → CMD opens

### Key Remap Mechanism (Windows)
On Windows, key remapping is **software-based** via an Electron keyboard hook (`Nm()` function in the driver). The driver intercepts keystrokes and replaces them with macro playback. This means:
- Remap takes effect immediately after the gRPC command
- No firmware persistence needed — the Electron app handles it
- Remap is lost when the driver is closed

## Disclosure Timeline
- **2026-11-XX:** Vulnerability discovered during authorized security research on own device
- **2026-12-02:** PoC confirmed working on Windows (Enter → CMD)
- **TBD:** CERT/CC form submitted
- **TBD:** MITRE CVE request sent
- **TBD:** Vendor notification
- **TBD:** Public disclosure

## Researcher
- Authorized security research on personally owned AJAZZ ALUX68 PLUS keyboard
- VID: 0x3151, PID: 0x502D, device_id: 2303
