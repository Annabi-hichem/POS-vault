---
status: accepted
date: 2026-12-03
---
# ADR-008 Hardware abstraction

## Context
The v1 grocery till ([[ADR-006 First business type - grocery and superette]], [[MVP Scope]]) drives four kinds of device ([[Hardware]]):
- a **ticket printer** (ESC/POS, over USB, network or serial), which also opens the **cash drawer**;
- a **barcode reader**: most act as a keyboard, some can act as a serial (COM) port;
- a **checkout scale** that sends live weight over USB/serial;
- a **network label scale** (Wi-Fi) that receives the product list (PLU) and prints barcode labels.

Protocols differ per brand, and CI must never need a device (CLAUDE.md). A device failing must never lose a sale or corrupt fiscal data.

## Decision

### 1. Device-neutral interfaces in `Pos.Domain`, implementations in `Pos.Hardware`
| Interface | Does | v1 implementations |
|---|---|---|
| `IReceiptPrinter` | Prints a `ReceiptDocument`; opens the cash drawer; reports status (ready, out of paper, offline) | ESC/POS renderer + transport (Windows spooler RAW for USB, TCP 9100 for network, serial); simulator |
| `IBarcodeScanner` | Raises `Scanned(code)` | Keyboard wedge (fed by the UI, see 4); serial/COM; simulator |
| `ICheckoutScale` | Returns a **stable** weight, or a clear state (unstable, zero, overload, offline) | One serial protocol, chosen with the scale brand; simulator |
| `IScaleCatalogSync` | Pushes the PLU list to a label scale and reports success or failure per scale | **One** brand adapter, chosen from the interviews; simulator |

- The **receipt is built in the domain** as a device-neutral `ReceiptDocument`: lines, alignment, bold, totals, barcode or QR. The ESC/POS renderer turns it into bytes. Receipt content is therefore tested without a printer, and a second printer language would only need a new renderer.
- **Rendering and transport are separate:** the same ESC/POS bytes go over USB, the network or serial.

### 2. Scale labels are parsed in the domain
- `ScaleLabelFormat` is configurable per store: prefix (e.g. `2x`), digits for the product code, digits for the value, value type (**weight in grams** or **price in millimes**), and the EAN-13 check digit.
- Parsing is pure code in `Pos.Domain`, tested with real label samples collected during interviews.
- **Weights are integer grams** (`Weight` value type), never floating point, just as money is integer millimes. This is **BR-006** in [[Business Rules]].

### 3. Failure rules (the important part)
- **The sale is committed before anything is printed.** If printing fails, the till shows the problem and offers **reprint**. A device failure never rolls back or blocks a paid sale.
- A checkout scale reading is accepted **only when stable**. Typing a weight by hand needs the manager role and is written to the audit log.
- If a label scale sync fails, the till shows which scale is out of date and since when, and retries. The scale keeps working with its last list.
- Every device call is asynchronous with a timeout, and never blocks the UI.

### 4. Keyboard-wedge scanners
A keyboard scanner types into whatever has focus in the WebView. The checkout page listens globally for **fast keystroke bursts ending with Enter** and turns them into `Scanned(code)`, even when a text field has focus. Where the scanner supports it, **serial (USB-COM) mode is preferred**, because it avoids focus problems entirely. The device settings let the user choose.
- *Note 2026-12-07 (proposed; Login V1.1 review, [[Login]] flow 3, M4 and spec gap S11):* **the burst listener also runs on the login, PIN-entry and approval-prompt screens**, where a scan is **ignored**: its characters never reach the field, it never counts as a PIN try, and one neutral line says so (`Login.ScanIgnored`). §4 above covers only the checkout page.
  - **On these screens a burst counts as a scan only if it is longer than 6 characters** (and fast, ending with Enter, as on the checkout). Why: a PIN is at most 6 digits (USER-011), and someone practised can type a short PIN and Enter on a physical keyboard about as fast as a scanner sends it, so speed alone can't tell the two apart. Length can: EAN-8, the shortest common retail barcode, has 8 digits, and the shop's scale labels are EAN-13 (§2).
  - Keys that arrive within the burst gap are held until the burst ends, then applied as typing (6 or fewer) or dropped as a scan (more than 6), so a scan's first digits never show in the PIN field.
  - In serial mode, a `Scanned(code)` on these screens is ignored the same way.
  - **Named limit:** a code of 6 characters or fewer (a shop's own short codes) scanned at the login screen would read as typed digits and cost one PIN try. Nobody scans at login on purpose, and the real fix already exists: serial mode, which §4 prefers. No backlog item: n = 0 shops with codes that short.
  - Tests, with the login screen: `ADR008_Burst_longer_than_six_at_login_is_a_scan_and_ignored`, `ADR008_Six_fast_digits_and_enter_at_login_are_typing`.

### 5. Configuration and simulators
- Device settings (type, brand, port or IP address, label format) **belong to the till**, because they describe its own hardware. They are edited in the back-office screens inside the till. *(Adds a "device settings: owned by the till" row to [[ADR-005 Data ownership and sync]] once accepted.)*
  - *Note 2026-12-03 (D1 review):* the **scale label format is per store**, as §2 says, not per till: the labels come from the shop's scales, and every till of the store reads the same labels. It lives in the store settings ([[Data Model]], StoreSettings). The other device settings here stay per till.
- **Every interface has a simulator** that can be chosen in the settings:
  - the printer simulator writes the receipt as text;
  - the scale simulators return scripted weights;
  - the label-scale simulator records the pushed PLUs.
  CI uses only simulators. The same simulators power **demo and training mode**.

## Options considered
1. **Call devices directly from the screens**: fastest at first, but untestable without hardware and breaks CI. Rejected.
2. **A third-party POS device library** (OPOS / UnifiedPOS): standard on Windows, but needs vendor OPOS drivers installed on each PC, and many cheap devices sold in Tunisia ship without them. Rejected for v1. An OPOS adapter can still be added behind the same interfaces if a shop needs it.
3. **Our own small interfaces with one adapter per protocol, plus simulators.** *(chosen)*

## Consequences
- ✅ Fiscal and receipt logic is fully testable without devices; CI needs no hardware.
- ✅ A new printer, scale brand or protocol is one new adapter, with no change to the checkout flow.
- ✅ Demo and training mode come for free from the simulators.
- ⚠️ We own each protocol adapter. Every brand added is code and tests, so v1 supports **one** checkout-scale protocol and **one** label-scale brand, both chosen from what the interviewed shops use.
- ⚠️ **Risk:** some label-scale brands only document their network protocol for registered partners. Check documentation is available **before** choosing the brand.
  - *Note 2026-12-03 (Team review decision 5):* the label-scale PLU push moves to **after the first pilot**. No interviewed shop has shown one yet (n = 0), and the protocol risk above is unresolved. `IScaleCatalogSync` stays in the design; the brand adapter waits. Scanning scale labels (§2) stays in the MVP.
- ⚠️ USB printers through the Windows spooler need the printer's driver installed (or the generic text driver). The installer guide must cover it.

## Status
accepted (decided by the product owner, 2026-12-03)

*Pending, 2026-12-07:* the §4 note of 2026-12-07 (scanner at login) is **proposed**. The accepted text above it is unchanged.
