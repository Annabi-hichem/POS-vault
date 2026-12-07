---
status: accepted
updated: 2026-12-03
---
# Sprint Plan

> **Method accepted by the product owner on 2026-12-03** ([[Team review 2026-12-03]], decision 1).
> Sprint = **2 weeks**. Plan at most **70 % of the available hours**.
> Capacity: **2–4 hours a day, not fixed** (home project, product owner, 2026-12-03). **Planning basis: the low end**, 2 h × 5 days = 10 h/week, so **20 h per sprint, of which at most 14 h are planned** (70 %). Hours beyond that pull work forward; they're never planned in advance.
> Estimates and actuals in **hours**, not days, because a day can mean 2 h or 4 h *(accepted 2026-12-03)*.
> Target demo date: set at the **end of Sprint 1**, from the measured pace (decision 2).
> Update this note **and [[Progress]]** at every sprint event (start, gate 1, gate 2, end), not only the journal.

## Rules
- Each sprint has a note in `06 Planning/Sprints/` (template **Sprint**): goal, scope IDs, kickoff brief, **gate 1** (decisions before code), **gate 2** (screen checklist + CI green + review before merge), bilan and retro.
- **No feature before Sprint 0 is done.** No screen is coded before its mockup is **validated** ([[UI-UX Principles]], screen inventory).
- Order = **risk first**: fiscal core, then devices (printer, scanner, scales), then the screens that use them.
- A **v0.1 module spec** (template **Module Spec**, numbered requirements) is written only for sprints that have screens or devices (Sprint 2 onward), before that sprint starts. No separate traceability note: requirement and BR IDs go in the sprint note and the test names.
- **Fiscal, scope or business ADRs** are accepted only after an overnight wait and a second opinion (reviewer), never the day they're written (decision 3).
- **Every sprint that adds a flow** (sale, refund, Z close, restore…) adds or updates its **sequence diagram** (Mermaid) in `04 Architecture/Flows/` before the code, the same way a screen needs a validated mockup *(accepted 2026-12-03)*.

## Sprints
| # | Goal (one sentence) | Scope (IDs) | Estimate (h) | Actual (h) | ± h | Status | Bilan |
|---|---|---|---|---|---|---|---|
| 0 | **Walking skeleton:** repo structure, CI green on a Windows runner, fiscal value types tested, an empty till window that starts | ADR-007; BR-003, BR-006, BR-007, BR-008 tests; Team review #17 (integer `DivRound`), #63 (PR-title check), #64 (NuGet Audit), #66–#69 (line endings, hook setup, `.gitignore`, build pins); tasks in [[Sprint 0]] | 14.25 |  |  | done 2026-12-06 (≈ 15 h; [[Sprint 0]] §5) |  |
| D1 | **Design before Sprint 1:** Users & Roles note with a permission matrix (role × action) + ADR-012 "Users, roles and permissions" (proposed) · Architecture Overview v1 (context and container diagrams; server and sync shown as later) · sequence diagrams for **sale finalisation** and **refund** · Data Model updated to ADR-009/010/011 | Team review #16, #51; R1 (recovery code) in ADR-012 | 6.5 |  |  | done 2026-12-03 (reviewed, fixes applied); ADR-011 and ADR-012 wait for the overnight re-read |  |
| 1 | Sell a ticket in the domain: lines, weighed lines, discounts, VAT per rate, refund; saved append-only in SQLite with backups | BR-001, BR-004, BR-005, BR-009; ADR-009, **ADR-011, ADR-012 and ADR-013 accepted first** (ADR-013 after the other two: it depends on them, and it changes the Data Model that Sprint 1 builds); from ADR-012: `PermissionService` + `Authorization`, the checkout matrix rows, audit entries written when they happen, the Manager PIN check (PBKDF2, USER-029); Team review #7 (triggers survive all migrations), #8 (`till.json`, logging); an EF value converter (int ↔ `VatRate`) that builds through the constructor, so rates loaded from the database are validated too (2026-12-04); a product's VAT rate is **required** (NOT NULL, set explicitly), because `default(VatRate)` is 0 %, a valid rate, so the type alone can't tell "unset" from "exempt" (code review 2026-12-04). *Note 2026-12-06: a product now holds a **VAT code**, not a rate ([[Data Model]] v3, [[ADR-013 Shop fiscal settings]] §4). Same rule: the code is required with no default, and an enum's default value must not mean a real code (PROD-001; test `PROD001_ADR013_Product_requires_explicit_vat_code`);* **one invariant money formatter and parser** in Pos.Domain (« 1 234,500 » with a plain space, never culture formatting: fr-FR under ICU uses U+202F, which no receipt code page holds), used by screen, receipt and Z (review 2026-12-05). *Note 2026-12-07: **ADR-013 and ADR-014 accepted**, so Sprint 1 is unblocked. Sprint 1 planning places ADR-014's domain part (`CashSettlement`, the `CashRounding` payment row, BR-014) and BR-012/013, and fixes the Sprint 1 estimate. A ticket needs a session, and a session needs a `StoreFiscalProfile` with its mandatory fields (BR-012), but the Shop settings and first-run screens come in Sprint 3 (ADR-013 follow-up 10): Sprint 1 creates the profile and the session through a domain-only builder used by the tests, with no screen (reviewer, 2026-12-07; decided at planning).* ***Gate 1, 2026-12-07 (product owner, yes to all):** scope = the sale end to end, saved append-only in one transaction, with `Authorization` (ADR-012 §2's part), `OpenSession` and stock movements; moved out: the refund (Sprint 2, first), ADR-012 beyond `Authorization` and VAT rate entry (Sprint 3), `till.json`, logging, backup before migration, the money formatter (Sprint 2). Details and tests by name: [[Sprint 1]].* | 14 |  |  | in progress (2026-12-07 → 2026-12-20) |  |
| 2 | Print a receipt on a real ESC/POS printer and on the simulator; reprint on failure | ADR-008 (printer); tools enter here: **Verify** (snapshots of receipt bytes, later Z reports), **bUnit** (first component tests, Sprint 2 or 5), Playwright MCP for mockups (2026-12-04). *Note 2026-12-07 (Sprint 1 gate 1): Sprint 2 also takes, **first**, the refund (BR-011, its `TicketFinalisation` branch, ≈ 3.5 h), then `till.json` and logging (≈ 2 h), backup before migration and restore on failure (≈ 1.5 h, ships with the first till start that migrates a real database) and the invariant money formatter (RCPT-002, ≈ 1 h): about 8 h before any printer work, so the printer work will not fit in one sprint and the plan likely gains a sprint (set with the demo date at the end of Sprint 1).* *Note 2026-12-07 (Sprint 1 spike, ADR-009 §3 note, proposed): the backup-before-migration task also wires `AppendOnly.MissingTriggers` into startup (the till refuses to sell if a trigger is missing) and adds a test for a migration re-run after a partial apply (the rebuild and the trigger block commit separately; a crash between them is the named compromise this closes).* | ? |  |  | draft |  |
| 3 | Scan products: keyboard wedge and serial; product and barcode management screen | ADR-008 (scanner); mockups: Product management. *Note 2026-12-07 (Sprint 1 gate 1): also ADR-012 in code beyond `Authorization` (`PermissionService`, the matrix, the Manager PIN check, the audit log; ≈ 3–4 h), VAT rate entry with its guardrails (≈ 1 h), and the Shop settings and first-run setup screens (ADR-013 follow-up 10; spec placeholder in [[Cash Register & Shifts]]). Tests listed in [[Sprint 1]] §2.1.* | ? |  |  | draft |  |
| 4 | Weigh: checkout scale (stable weight) and scale-label barcode parsing | ADR-008 (scales), BR-006 | ? |  |  | draft |  |
| 5 | Checkout and payment screens end to end (scan, weigh, pay, print) | Mockups: Checkout, Payment | ? |  |  | draft |  |
| 6 | Register session: open, cash in/out, X, close with Z report | BR-002, BR-010, **BR-014** (signed « Arrondi espèces » Z line, the Z cash identity, ADR-014 §8–§9), BR-012/013 (session open checks the fiscal profile); mockup: Close; inputs listed in [[Cash Register & Shifts]] (2026-12-07) | ? |  |  | draft |  |
| 7 | Stock: goods receipt, stock adjustment (opening stock, counts), low-stock alerts, negative stock warning | ADR-005; mockups: Goods receipt, Stock alerts | ? |  |  | draft |  |
| 8 | Users and PIN login screens, PIN rules and lockout, user management; backup settings and restore (recovery code, restore on a new PC) | ADR-009, ADR-011 §5; mockup: Login | ? |  |  | draft |  |

**Label-scale PLU push:** after the first pilot ([[Feature Backlog]], decision 5).

**Dependencies:** Sprints 2 and 4 need the return visit to shop 01 (printer and scale plates, a scale label). Sprint 1 needs the accountant's answer on A1/A3 (Q14, Q15), or the VAT tests stay on the assumption.

After sprint 8: **MVP acceptance scenario** ([[MVP Scope]]) on real hardware, then the pilot (Roadmap phase 3, after the accountant's answer).

## Suivi (dated log)
- 2026-12-03: plan drafted after the vault review. Waiting for capacity, demo date and method validation.
- 2026-12-03: Team review decisions 1–15 accepted. Method accepted; Sprint 0 and 1 scope extended; PLU push moved after the pilot.
- 2026-12-03: capacity given: 2–4 h a day, not fixed. Planned at the low end (14 h of work per sprint).
- 2026-12-03: D1 reviewed (reviewer: no critical findings, every note "fix first"). Product owner decided:
  - at most one **open** session per till; a new session may open after a Z on the same day;
  - refund lines store quantity and every amount **negated** (`Kind = Refund`); the Z and the perpetual totals show refunds as positive numbers;
  - cashiers remove lines, lower quantities and abandon tickets **without a PIN**, each audited when it happens;
  - **one till per shop** in the MVP (named compromise in [[MVP Scope]]).
  - Manual weight: Sprint 1 uses the accepted ADR-008 rule (Manager override); final choice by the Sprint 4 kickoff, after the return visit.
  - The reviewer's fixes go back to the architect and the product-analyst. ADR-011 and ADR-012 are accepted after the overnight re-read, before Sprint 1.
- 2026-12-03: pre-Sprint 0 check (review session). Added design block D1 (6.5 h) between Sprint 0 and Sprint 1; adopted the flow-diagram rule; estimates in hours accepted. Session/Z diagram goes with Sprint 6, restore with Sprint 8 (its design isn't decided yet).
