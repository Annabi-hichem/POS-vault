---
type: sprint
status: done (closed 2026-12-20, all 8 tasks; #29 merged as 6fc0ba2)
start: 2026-12-21
end: 2027-01-03
---
# Sprint 2: a scanned cash sale, saved and printed on the simulator

*Drafted by the lead 2026-12-20, from the product owner's direction of the same day: Sprint 2 serves a demo for shop owners. Plan only what serves it. Gate 1 (same day): the demo is scan → cart → cash → receipt on the printer simulator; the Z stays in Sprint 6.*

## 1. Goal and demo
- **Sprint 2 goal:** on the till screen, a scanned sale paid in cash is saved append-only in one transaction and its receipt prints on the printer simulator.
- **The demo is this sprint's goal: scan → cart → cash → receipt.** The Z stays in Sprint 6 (product owner, gate 1): it has no spec, flow or mockup yet, and leaving it out brings the demo a week closer. An owner asking for the day's total gets a spoken answer for now.
- **Demo date: 2027-01-10** (first week of Sprint 3): the product owner's friend installs a demo build on their own PC and tests it ([§4](#4-sprint-3-outline-planned-at-its-gate-1)). *Accepted 2026-12-20. Checked against Sprint 1's actual hours once the product owner gives them: if the pace is below the estimates, the date moves, not the scope.*
- **The demo runs as one fixed cashier, with seeded products.** No login (Sprint 8), no product screens, no Shop settings: none of them is in the demo.

## 2. Tasks
Capacity: 20 h, **14 h planned**. The weeks of 2026-12-21 and 2026-12-28 are holidays; 14 h kept (gate 1 question 4).

| # | Task | Branch | Owner | Est. (h) | Actual (h) |
|---|---|---|---|---|---|
| 1 | **Housekeeping, first day:** README (Sprint 1 task 8) + the CLAUDE.md process change, one `docs:` PR; Dependabot ignores major versions + EF Core / `dotnet-ef` 10.0.16 + xunit 4.0.4, one `chore:` PR | `docs/readme-and-process`, `chore/dependabot-majors` | lead | 0.5 | |
| 2 | **Finalise transaction** (Sprint 1 task 7, unchanged): `OpenSession`, finalise with stock movements, BR-004/005/012/013 tests, the reference sale; then Sprint 1 gate 2 checks 2 and 4 | `feat/finalise-transaction` | test-engineer (tests) + lead | 3 | |
| 3 | **The till opens a real database:** `Pos.Till` → `Pos.Data`; file in `%LocalAppData%\PosData\`; backup before `Migrate()`, restore on failure (CLAUDE.md Data); a missing trigger refuses to sell. The full ADR-009 startup sequence stays on the pilot gate | `feat/till-database` | lead | 1.5 | |
| 4 | **Demo shop data:** `Barcode` table and lookup by code (Data Model); a demo seed (store, till, fiscal profile, one cashier, about 30 products, weighed ones included), run only in demo mode | `feat/demo-data` | lead | 1.5 | |
| 5 | **Money formatter** (RCPT-002, invariant « 1 234,500 »), used by screen and receipt | `feat/money-format` | test-engineer + lead | 1 | |
| 6 | **Checkout screen** ([[Checkout]] V2.3, validated): scan field (a USB scanner types the code and Enter), cart lines, quantity, remove a line, total; first bUnit tests | `feat/checkout-screen` | lead | 3 | |
| 7 | **Cash payment** (V2.3 pay states: notes, exact, typed amount, « Arrondi », change) → finalise | same | lead | 1.5 | |
| 8 | **Receipt on the simulator:** receipt from the saved ticket ([[Receipt]] V1.4, validated 2026-12-20), ESC/POS bytes checked by a snapshot test (approved text files, decision 9), printer simulator showing the receipt in a window | `feat/receipt-simulator` | lead | 2.5 | |
| | **Total** | | | **14.5** | |

**Order:** 1, 2 (the fiscal core first), 3, 4, 5, then 6–8.
**Cut line:** if the sprint runs late, task 8 moves to Sprint 3's first days, before the demo build. The demo date holds; if task 7 slips too, the demo moves a week.
**Over by 0.5 h, named:** 14.5 h planned vs 14 h. Accepted because Sprint 3 has room; the alternative is moving task 5 into task 6.

## 3. Design during Sprint 2
None. The Z design passes (session/Z flow, Cash Register & Shifts v0.1, Close/Z mockup) move with the Z to Sprint 6's design. [[Receipt]] V1.4 validated 2026-12-20 (gate 1).

## 4. Sprint 3 (outline, planned at its gate 1)
2027-01-04 → 2027-01-17.
- **First week, before the demo on 2027-01-10:** task 8 if it slipped (2.5 h); a **crash log** (≈ 1 h, moved ahead of `till.json`: the friend's PC is where an unexpected crash will happen, and without a log I can't see it; **with the crash log:** log the exception `CheckoutModel.PrintReceiptAsync` swallows, with the ticket number, since today a layout or reader bug shows only as « imprimante non connectée », supervisor review of #29, 2026-12-20); the **demo build** for the product owner's friend (≈ 2 h with the rehearsal): self-contained publish (no .NET install needed), WebView2 runtime check at start, printer and scanner simulators on, demo data seeded, a one-page « Comment tester » sheet in French; a rehearsal on a clean Windows user account.
- **After the demo:** ADR-009 §3 rules (b) and (c) in the CI walk (≈ 1 h, accepted 2026-12-20); `till.json` (≈ 1 h); the rest planned at Sprint 3 gate 1 from the demo feedback.
- **Open point for Sprint 3 gate 1 (CLAUDE.md conflict):** CLAUDE.md requires a signed build "before the first install by someone else" and the installer ADR "before the first install on another PC". The friend's build is that first install. Recommendation: an **unsigned zip, no installer, no auto-update**, named as a compromise (a test copy on a friend's PC, not a release; Windows SmartScreen will warn once); the real fix (certificate + installer ADR) stays where it is, before the first shop. Needs the product owner's OK, and the CLAUDE.md wording with it.

## 5. Moved out by the demo goal
| Item | Was | Moves to | Why it can wait |
|---|---|---|---|
| Z report: open and close a session, Z on screen, and its design (flow, Cash Register & Shifts, Close/Z mockup) | Sprint 3 (proposal of 2026-12-20) | **Sprint 6** (Sprint Plan row 6, unchanged) | Product owner, gate 1: the demo is the sale and the receipt |
| Refund (BR-011, its finalise branch) | Sprint 2, first | **Sprint 4, first** | Not in the demo; no real sale happens before the pilot. Fiscal, so it stays first after the demo |
| ADR-012 in code (`PermissionService`, Manager PIN, audit log), VAT rate entry, Shop settings and first-run screens, product screens | Sprint 3 | Sprint 4 onward | The demo uses a fixed cashier and seeded data |
| Real ESC/POS printer | Sprint 2 | after the shop 01 visit and the printer purchase | The simulator is enough for a demo |
| ADR-009's full startup sequence (marker, probe, trigger repair with audit, host restart) | Sprint 2 | before the pilot (pilot gate) | The demo PC holds no real data |

## 6. Gate 1: before code
| # | Question | Recommendation | Answer |
|---|---|---|---|
| 1 | Demo at the end of Sprint 3, **2027-01-17**, not end of Sprint 2 | **Yes:** the Z alone has no spec, flow or mockup yet, and the sale already fills Sprint 2 | **Changed (2026-12-20):** the Z stays in Sprint 6; the demo is the sale and receipt, **2027-01-10**, with a demo build for a friend in Sprint 3 |
| 2 | Refund moves to Sprint 4, first | **Yes:** fiscal but outside the demo; nothing real is sold before the pilot | Yes (2026-12-20) |
| 3 | Scanning in the demo = a USB scanner in keyboard mode (or typing the code); the `Barcode` table comes in now, its management screen later | **Yes:** smallest thing that makes "scan" real | Yes (2026-12-20) |
| 4 | Holiday capacity: are 14 h realistic between 2026-12-21 and 2027-01-03? | Your call. If not, plan 10 h: tasks 1–5 + 6, and 7–8 move to Sprint 3 with the demo date a week later | Yes, 14 h kept (2026-12-20) |
| 5 | Validate Receipt V1.4 | Before task 8 | Validated (2026-12-20) |
| 6 | Where demo data lives (task 4) | Its own database, `%LocalAppData%\PosDemo\pos.db`, opened by `--demo`, beside the till's `PosData`, never inside it: demo sales are append-only too (Team review #14) | Yes (2026-12-20) |
| 7 | The same item scanned again (task 6) | +1 on its existing line when that line has no discount; otherwise a new line; a weighed item always a new line. Why: a shorter ticket and receipt (« 2 × 1,350 »); a Manager-approved discount doesn't change behind the approval | Yes (2026-12-20) |
| 8 | New checkout texts (tasks 6–7): 5 from task 6 (scan placeholder, « 1 ligne », change refused title and body, « DT »), and 11 keys for words V2.3 draws but its texts table lacks (Paiement, Autre montant, Retour, Valider/Confirm, Reste à payer, Espèces reçues, rendu, Payé en espèces, Ticket {0}, Virgule, Effacer), EN wording new | As in the resource files | Yes (2026-12-20) |
| 9 | Snapshot tool for the receipt tests (task 8): Verify 33.9 fails the build without a paid sponsorship or a yearly exemption | Drop Verify: approved receipts as plain text files in the tests, a ~25-line helper (writes `*.received.txt`, fails on the first differing line). Why: no licence dependency for a product meant to earn money; the real oracle is the mockup's own layout script anyway | Yes (2026-12-20) |
| 10 | « Œ » on a PC858 printer, which lacks it (RCPT-082) | « Oe » before a lower-case letter, otherwise « OE »; « œ » → « oe ». WPC1252 prints « Œ » itself | Yes (2026-12-20) |
| 11 | Printer simulator window title (task 8) | « Imprimante simulée » / "Simulated printer" | Yes (2026-12-20) |

## 7. Bilan
*2026-12-20 (lead):*
- **Done:** tasks 1–8, all of the plan; the cut line was never used. PRs #19–#21 and #23–#29 are merged (`main` at `6fc0ba2`). 1148 tests.
- **Goal:** met. A scanned sale paid in cash is saved in one transaction, and its receipt prints on the simulator window. This was checked by a click-through on the real demo till (ticket S01-T01-00000009).
- **Slipped:** nothing from the plan.
- **Grew:**
  - Task 8 became two PRs: layout and simulator (#28), then the wiring (#29).
  - Verify was dropped for approved text files (decision 9). Trying Verify first cost one round.
  - PR sizes broke the 400-line rule: #27 was +4477 and #28 +3364, about 60 % of each tests and approved files. Splitting by screen state would have kept each PR reviewable.
- **Unplanned:** #26, the test-engineer agent moved to Sonnet.
- **Actual hours: ≈ 3.6 h, an estimate**, same method as [[Sprint 1]] §5, a floor. All 14.5 estimated hours were done in that time, on 2026-12-20. **What it means:** the hour estimates measure the work (lead and agents write the code); they no longer measure the product owner's time, which goes to decisions, validation and merges. So the demo date holds, and Sprint 3 stays at 14 h of work; the limit is the product owner's validation, not 20 h of capacity. From Sprint 3, the lead writes the start and end of each working session in the sprint note (§ Working sessions), so no one has to keep a timesheet.

### Backlog for the product analyst (from tasks 2–8)
- **Domain:**
  - `Cart` accepts a non-v7 Id; BR-005 holds only by convention. The fix is a one-line guard.
  - A missing product gives a `DbUpdateException`, not a `WriteRefusal`.
  - The same `Authorization` object could be reused on another cart (ADR-012 scope).
- **Data:**
  - The stale `-wal` restore test needs `Restore` as its own step (pilot gate).
  - The `Undiscoverable` limit. Trigger: a second DbContext with migrations in `Pos.Data`.
- **Demo-only code:** `DemoCashier` and `DemoShop.StartSelling` are replaced by `PermissionService` and the session screens (Sprint 4 onward). The audit for line removal comes with them (USER-055).
- **Spec text (Receipts & Printing):**
  - RCPT-073 names Verify. It should name approved text files and give the barcode row text « [Code 128: payload] ».
  - RCPT-080: `ESC @` before `ESC t`.
  - RCPT-082: the Œ rule (decision 10).
- **Not built from the mockups:**
  - From Checkout V2.3: « Réimprimer », the last-ticket line and the print-failure bodies. Only the after-sale status line exists.
  - From Receipt V1.4: the line-discount and mixed-payment variants have no snapshot test.
- **Receipts:**
  - Refund receipts (Sprint 4, with the refund).
  - The barcode-width test at each width (RCPT-081).
  - The print timeout (RCPT-072) isn't coded. The simulator never hangs, but a real printer can.
- **Settings:** the printer profile and the receipt language are hard-coded in `Startup.cs`. Both are named compromises, until device settings exist.
- **Sprint 3, already planned:** the crash log, which also logs the exception `CheckoutModel.PrintReceiptAsync` swallows.

## 8. Team retro
*2026-12-20 (lead; the product owner adds or corrects):*
- **test-engineer (Sonnet from #26):**
  - Did well: found that « Œufs x6 » can't print on PC858 before any customer would have seen it.
  - Adjust: nothing.
- **Supervisor session (first sprint):**
  - Did well: caught two real defects.
    - `[CallerFilePath]` becomes "/_/" under `ContinuousIntegrationBuild`, so CI would have written the receipts to the wrong folder.
    - The print catch turns every exception into « non connectée ».
  - Adjust: nothing.
- **reviewer, architect, ux-designer, product-analyst, devops:** not used. The sprint was code against accepted specs and mockups.
- **lead:**
  - Got wrong:
    - added Verify before checking its licence;
    - the oversized PRs;
    - removing the D:\_ folder was refused, and the product owner was left to delete it.
  - Adjust:
    - check a new package's licence before adding it;
    - split a screen PR by state before it passes 1,000 lines.

## 9. Retro
- 👍 
- 👎 
- 🔧
