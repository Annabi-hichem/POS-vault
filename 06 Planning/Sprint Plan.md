---
status: proposed
updated: 2026-12-03
---
# Sprint Plan

> **Proposed 2026-12-03, waiting for the product owner's validation.**
> Sprint = **2 weeks**. Plan at most **70 % of the available hours**.
> Capacity: **? hours/week** (to give). Target demo date: **?** (to give).
> Update this note at every sprint event (start, gate 1, gate 2, end), not only the journal.

## Rules
- Each sprint has a note in `06 Planning/Sprints/` (template **Sprint**): goal, scope IDs, kickoff brief, **gate 1** (decisions before code), **gate 2** (screen checklist + CI green + review before merge), bilan and retro.
- **No feature before Sprint 0 is done.** No screen is coded before its mockup is **validated** ([[UI-UX Principles]], screen inventory).
- Order = **risk first**: fiscal core, then devices (printer, scanner, scales), then the screens that use them.

## Sprints
| # | Goal (one sentence) | Scope (IDs) | Estimate (days) | Actual | ± days | Status | Bilan |
|---|---|---|---|---|---|---|---|
| 0 | **Walking skeleton:** repo structure, CI green on a Windows runner, fiscal value types tested, an empty till window that starts | ADR-007; BR-003, BR-006, BR-007, BR-008 tests | ? |  |  | planned |  |
| 1 | Sell a ticket in the domain: lines, weighed lines, discounts, VAT per rate, refund; saved append-only in SQLite with backups | BR-001, BR-004, BR-005, BR-009; ADR-009 | ? |  |  | draft |  |
| 2 | Print a receipt on a real ESC/POS printer and on the simulator; reprint on failure | ADR-008 (printer) | ? |  |  | draft |  |
| 3 | Scan products: keyboard wedge and serial; product and barcode management screen | ADR-008 (scanner); mockups: Product management | ? |  |  | draft |  |
| 4 | Weigh: checkout scale (stable weight) and scale-label barcode parsing | ADR-008 (scales), BR-006 | ? |  |  | draft |  |
| 5 | Checkout and payment screens end to end (scan, weigh, pay, print) | Mockups: Checkout, Payment | ? |  |  | draft |  |
| 6 | Register session: open, cash in/out, X, close with Z report | BR-002, BR-010; mockup: Close | ? |  |  | draft |  |
| 7 | Stock: goods receipt, low-stock alerts, negative stock warning | ADR-005; mockups: Goods receipt, Stock alerts | ? |  |  | draft |  |
| 8 | Users and PIN login, roles, audit log; backup settings and restore | ADR-009; mockup: Login | ? |  |  | draft |  |
| — | **Label-scale PLU push**: placement depends on the review decision (MVP, or after the first pilot) | ADR-008 (label scale) | ? |  |  | open |  |

After sprint 8: **MVP acceptance scenario** ([[MVP Scope]]) on real hardware, then the pilot (Roadmap phase 3, after the accountant's answer).

## Suivi (dated log)
- 2026-12-03: plan drafted after the vault review. Waiting for capacity, demo date and method validation.
