---
updated: 2026-12-08
---
# Progress

> One page to follow the project. Updated at every sprint event, like the [[Sprint Plan]] (start, gate 1, gate 2, end), and when an item below changes.
> Dates after Sprint 0 are **indicative**: 2-week sprints back to back. The real dates follow the measured pace; the demo date is set at the end of Sprint 1.

## Sprint 1 (2026-12-07 → 2026-12-20)
Gate 1 passed 2026-12-07 (yes to all): the sale end to end, saved append-only in one transaction; 14 h; refund first in Sprint 2. Plan and tests by name: [[Sprint 1]].

**Checkpoint 2026-12-08: tasks 2–5 done and merged** (PRs #10–#13; `main` at 5081169, 557 tests green).
- Tasks 2–3, `feat/data-spike`: 3 commits (41f3f77, 8be6105, ce2e5ed). The append-only triggers now commit inside the rebuild's own transaction, also on indexed tables; the reviewer found the indexed case and a probe confirmed it. 328 tests green. **Merged 2026-12-08** as PR #10 (squash, main at c15ade1). Its squash title came out as "Feat/data spike (#10)", not a Conventional Commit, so release-please will skip it. Lesson: set the PR title to a `feat: …` line before merging, since it becomes the squash commit message (done for #11–#13).
- Task 4: 72 failing test methods (207 cases) written first.
- Task 5: domain code, `/code-review high` (4 bugs fixed test-first), 541 tests green, split into 3 PRs, all merged 2026-12-08: #11 VAT rates (9a06329), #12 cash settlement (c100ca9), #13 cart and finalisation (5081169, after main was merged into it: 8622dbe).
- **Task 6 (schema) started 2026-12-08** on `feat/data-schema`: structure validated by the product owner (row classes `…Row`, folders, new Domain enums, converters, two PRs; [[Sprint 1]] Log). **PR 1 merged 2026-12-09: #14, `main` at `bad41b1`** (tree identical to the pushed `796f80a`; 658 tests). Data Model v8, ADR-007 note, ADR-014 note (test covers four CHECKs, product owner OK) and Architecture Overview `Users/` line done (architect). **PR 2 pushed 2026-12-09 (`feat/data-migration-rules`, `c616f49`, 680 tests; PR to open by the product owner):** the CI walk `ADR009_No_destructive_operation_on_append_only_tables` with self-tests, `ADR009_Append_only_tables_match_last_migration` (EF's differ confirmed blind to the mark), `ADR009_Model_has_no_pending_changes`, the spike's rebuild switched to `AddCheckConstraint` with `ADR009_Check_constraints_hold_after_table_rebuild`; 677 tests green; `/code-review high` fixes with the test-engineer. **For the product owner, 2026-12-10 or later** (after the reviewer): confirm the two checks stricter than the accepted text (`DropKey`, `ADR009_Every_migration_class_is_discoverable`; recommended: in the same acceptance); accept the ADR-009 §3 proposed rules: renaming an append-only table (already in the code), a computed or SQL-default column, and raw `Sql(…)` naming an append-only table **or one of its trigger names** (architect's addition: `TR_Ticket_NoUpdate` isn't a whole-word match of `Ticket`; recommended yes) (both coded after acceptance, one small PR: `ADR009_Walk_fails_on_a_computed_column_on_an_append_only_table`, `ADR009_Walk_fails_on_sql_naming_an_append_only_table`). Open: Sprint 2 refund branch refuses a refund of a refund (code review #7); installer ADR input: a rollback restores the pre-update database, so old code never reads a newer one (code review #3).

## Waiting on the product owner
Only you can do these. Oldest first.
- [x] ~~**Merge the PRs (2026-12-07)**~~ **done 2026-12-08:** #10 data spike, #11 VAT rates, #12 cash settlement, #13 cart and finalisation.
- [ ] **Decide on 2026-12-08** (fiscal items: overnight wait done; the reviewer's final recheck of the ADR notes and Login V1.2 first, paused tonight by the usage limit). In this order: ~~(1) RC or RNE~~ **decided 2026-12-08: (b), no register field** anywhere (shop settings, setup step 3, receipt, `StoreFiscalProfile`); the shop is identified by its matricule fiscal; a release adds a nullable column back if the accountant's Q5d (i)/(ii) says a ticket needs it, so Q5d (i)–(ii) move to before the pilot ([[Legal & Fiscal Compliance]]); ~~(2) VAT code storage~~ **decided 2026-12-08: stored as `STD`/`R13`/`R7`/`EXEMPT`** through one value converter (Data Model, test `ADR013_VatCode_stored_as_documented_code`, task 6). Applied 2026-12-08 by the architect (ADR-013 §2a note, A8, C6; Data Model v7) and the product analyst (Receipts & Printing v0.7, sign-up checklist); designer (Login V1.3 step 3, Receipt V1.4) and compliance (BR-012, accountant Q5d order) running. To route to the product analyst's next round: Feature Backlog items "Register number on the receipt" (ADR-013 C6, trigger: a Q5d "yes") and "One answer to every PIN while the audit log fails" (ADR-012 C6, residual risk 1). **Reviewer final recheck 2026-12-08.** **Accepted 2026-12-08 (product owner):** ADR-009 §1, §3, §4 notes, ADR-012 §5 note, Login Q1, Q2, Q4–Q9 and Q10's direction; the « Redémarrer Millime » host restart moved to Sprint 2's startup task. Fix round done 2026-12-08 (architect: ADR-009 §2 probe note, ADR-012 §6 + C6, Overview, Sale finalisation l.324; designer: Login V1.3, Receipt V1.4 without « RC : »); reviewer rechecked twice; last fixes (PinLockout write at every PIN check, pre-migration backup copied off-site, second-location copy failure never blocks startup) closed; last two one-line fixes done (ADR-009 §4 l.169 failed second-location copy warning, after login in the background; l.26 marked proposed with S6; text `Backup.SecondCopyFailed` in Login.md l.579, FR wording to approve). **Ready for 2026-12-09:** (1) ADR-009 §2 startup-probe note; (2) ADR-009 §2 `recursive_triggers` note (or confirm today's "§2" meant it); (3) ADR-012 §6 note + C6; (4) Login V1.3 S6 and S17, with `Setup.Code.Restarted` and the ADR-009 l.26 signal line; (5) validate Receipt V1.4. Also open from the architect: the 24 h backup reading (a, recommended) and C6's second backlog item (keep on backlog, recommended). Originally held to 2026-12-09: ADR-009 §2 note (read-only folder, free-space threshold), ADR-012 §6 note and C6 (unstored right PIN at all four checks), Login S1/S17 and S6. Still open: (3) the ADR-009 notes (marker, restore with WAL files, startup probe with free-space check, append-only migration rules, pilot gate), ADR-012 §5/§6 (a right PIN also locks when the login can't be recorded; 100 MB margin), ADR-008 §4 scanner rule; (4) the ADR-013 §4 PROD-022 note and the Data Model v5 parts; (5) Login V1.2 Q1–Q10 ([[Login]]). Items 1–2 must land before Sprint 1 task 6's migration.
- [x] ~~**Decide ADR-014 (cash rounding) and ADR-013**~~ **accepted 2026-12-07** ("yes to all" on the acceptance sheet, after the overnight wait and the reviewer's recheck). Sprint 1 is unblocked. Change lists applied 2026-12-07 (architect: BR-012/013/014, Data Model v4, flows, dated notes; product analyst: Receipts & Printing v0.6, PROD-001, Users & Roles v0.4, Payments, Feature Backlog C1–C5, Cash Register inputs for Sprint 6; designer: Receipt, Checkout, Directions notes); reviewer: ready for Sprint 1 planning; its fixes applied the same day. **Open:** the designer's edit adding the Shop settings and First-run setup screens (Sprint 3) to UI-UX Principles was refused by a permission check: you add the two rows, or allow a narrower edit. *ADR-011 accepted 2026-12-06 (BR-004, BR-010 rewritten, BR-011 added); ADR-012 accepted 2026-12-06.*
- [x] ~~**GitHub settings (Sprint 0 task 8)**~~ done 2026-12-06: squash merging only, PR title + description as the default message, automatically delete head branches, Dependabot alerts and security updates on.
- [x] ~~**Sprint 0 actual hours**~~ ≈ 15 h in total vs 14.25 estimated (+5 %), 2026-12-06. Sprint 1 keeps the 14 h planned per sprint.
- [ ] **Hardware:** purchase date open (product owner, 2026-12-05: not known yet). Development runs on the simulators; nothing depends on the purchase before the Sprint 2 kickoff. Also: does the PC have a free network port for the Ethernet printer? ([[Hardware market options (Tunisia)]])
- [ ] **Cash drawer back in the MVP:** proposed 2026-12-05 in [[MVP Scope]]. Accept after a night and the review.
- [x] ~~Checkout decisions 1 and 4, Receipt spec first~~ decided 2026-12-05: one-tap weighing; no confirm for one-tap tenders (a typed amount keeps it); the Receipt spec comes before the Receipt mockup is validated.
- [x] ~~Validate Checkout V2.3~~ validated 2026-12-06 (8 decisions + new texts; cash-rounding parts final with ADR-014).
- [x] ~~Pick a visual direction~~ decided 2026-12-06: **G3** (G2 + sky ground, blue logo tile and avatar pill). Brand-blue line for CLAUDE.md Design agreed but **not yet written** (the edit was refused by a permission check; you add it, or allow it); tabular figures on numbers only; pay slot empty during payment. Cash rounding agreed in principle (ADR-014 being written, proposed).
- [x] ~~**Receipt spec decisions**~~ **decided 2026-12-06, all six as recommended** (DUPLICATA on every reprint; barcode if `GS k` works; « TOTAL TTC -8,114 DT »; « Servi par : »; indented « Remise » row; EN format = FR). Also decided: **fixed set of VAT codes** shipped with the release (ADR-013 §4, still proposed). Revisit only if the research check or the accountant finds a rule against one. Next: Receipt mockup V1.2 (designer).
- [x] ~~**Before Sprint 1, data model:** store the VAT code~~ **decided yes 2026-12-06**; done the same day: [[Data Model]] v3 (`VatCode` on TicketLine, TicketVatLine unique per code, ZReportVatLine unique per code and rate), dated notes on ADR-010 §5/§9, ADR-011 §4, BR-007, BR-011; ADR-013 revised in place; 9 tests listed (Data Model l.267–277). Waits on you: fixed set of VAT codes (see below). Reviewer check to come with the compliance results. Original question: store the VAT code (not only `RateBp`) on `TicketVatLine` and `ZReportVatLine`? Today two 0 % codes (exempt and a true 0 %) would merge into one line, and Data Model l.253 already promises exempt "its own Z line". Recommended: yes (one column now vs a migration of append-only fiscal history later); architect then updates the Data Model. Accountant Q5c tells whether a true 0 % exists.
- [x] ~~**Research decisions**~~ **decided 2026-12-06, all six as recommended after review:** (1) invoice on request: paper invoice book for the pilot, "invoice from a ticket" before the first shop after the pilot; (2) no "invoiced" flag on tickets now; (3) receipt adds matricule fiscal, sale/refund, VAT per code, paid and change (proposal, Q29); (4) ADR-014 kept, fallback to customer-favour rounding if Q16f says no; (5) no default VAT code, required choice per product; (6) ADR-006 note: no on-site consumption, sign-up checklist question. Architect, compliance and product analyst applying the review fixes and these decisions (one round).
- [x] ~~**Second-review decisions A–G**~~ **decided 2026-12-06, all as recommended:** (A) ADR-014 fallback refunds round away from zero; (B) receipt row « Opération : Vente / Remboursement »; (C) reprint keeps its number, « DUPLICATA », until Q5a; (D) sign-up: on-site consumption, present or planned, out until Q1b and Q2; (E) sign-up: DGE/DME or foreign franchise out until Q6; (F) Q11 is a pilot gate; (G) Q2 before the pilot, Q29(e) both names. Architect, compliance and product analyst applying them with the review fixes (one round).
- [x] ~~**Gate 2 manual checks**~~ all six passed 2026-12-06. **Sprint 0 closed**; bilan in [[Sprint 0]] §5. Dependabot alerts and security updates confirmed on (2026-12-06).
- [x] ~~**Decisions H and I**~~ **decided 2026-12-06:** (H) a product whose VAT code a release hides keeps it until a user changes it; a hidden code is never offered for a new choice (PROD-001; the list of such products is specified in Sprint 3); (I) one colon style on every receipt ticket-block row (« Ticket : », « Origine : », « Opération : », « Date : », « Servi par : »). Written 2026-12-06: PROD-001 decided; Receipts & Printing v0.5 (decision 9, 32-column check passed for fixed rows). ADR-014 receipt changes still applied after acceptance.
- [x] ~~**2026-12-07:** accept ADR-013 and ADR-014 together and confirm the paper invoice book~~ **done 2026-12-07, yes to all; paper invoice book for the pilot confirmed.** From one page: [[Acceptance 2026-12-07 - ADR-013 and ADR-014]]. Reviewer recheck done 2026-12-06: both ready. Section 4 of the same page **decided 2026-12-06: yes to V.1 and V.2**: the receipt VAT block groups by rate (« Exonéré » its own row; a grouped row is the sum of the stored per-code rows; storage, computation and Z stay per code); VAT code labels from the law (« Taux général », « Taux de l'art. 7-3 », « Taux du tableau B », « Exonéré »), rate first in the product picker. **Receipt V1.3 validated 2026-12-07** (VAT block grouped by rate; now the Sprint 2 reference); spec v0.6 (RCPT-040, 053, PROD-001) and a dated BR-007 note go in tomorrow's round.
- [x] ~~**Decision J**~~ **decided 2026-12-06: (a)**, a cashier's name longer than the « Servi par : » row wraps under its label like a product name (word boundaries, never truncated); no length limit on display names. Spec update (Receipts & Printing decision 10, RCPT-012 criterion, RCPT-073 snapshot case) goes in the product analyst's round after tomorrow's acceptance, with the ADR-014 receipt changes.
- [x] ~~**Receipt mockup V1.2**~~ **validated 2026-12-06 with its texts** (VAT code labels excepted: compliance check; ADR-014 rows reference once ADR-014 is accepted). History: designer started 2026-12-06 at your request, before ADR-014's acceptance; the ADR-014 rows are tagged « en attente ADR-014 ». Reviewer round 1 done (amounts all correct; 10 fixes applied, new `bigrefund` case). **Decided 2026-12-06 (K–N):** (K) subtotal rows only with a ticket discount; (L) no header word over the VAT label column; (M) a wrapped cashier name continues indented under the value; (N) « Arrondi » printed signed (« Arrondi +0,003 »; ADR-014 §8 aligned, acceptance sheet item 14.7). VAT code labels (« Taux général » …) wait on the compliance researcher's next round. Next: reviewer final check, then your validation.
- [ ] **Call the accountant in the note's « Ordre de l'appel »** (Q14, Q15, Q18 first; then Q5a–c, Q19, Q21, Q22; Q1/Q4 before the pilot). New 2026-12-05: Q5a–c, Q20–Q23.
- [x] ~~**Sale finalisation decisions**~~ **decided yes to all three 2026-12-06** (weight re-read exactly at the tap; wrong method = refund + new sale for the MVP; « Carte » after terminal approval with hint). Original (flow note, 2026-12-05): the weight added is the one shown, re-read as stable at the tap; payment-method mis-tap = refund + new sale for the MVP, correction record on the backlog.
- [ ] **Install Node.js** before the mockup work, for Playwright MCP.

## Teams (daily standup)
*Checkpoint 2026-12-07 (evening). The table below is from 2026-12-05 except where noted.*
- **Code:** `main` at 5081169 (PRs #10–#13 merged 2026-12-08); no open feature branch on GitHub; one worktree, `D:\Dev\POS` (local `feat/sale-cart` and `feat/sale-domain` to delete; switch to `main` first) (`D:\Dev\POS.data-spike` and its branch removed 2026-12-08).
- **Today's agent rounds (all reported, reviewed):**
  - product analyst: the 11 Products & Inventory decisions recorded (spec, MVP Scope, Feature Backlog, RCPT-002);
  - architect: three rounds on the ADR-009 notes (marker, restore, startup probe, migration rules), Data Model v5–v6, Sale finalisation failure cases, ADR-013 §4, ADR-007, ADR-008 §4, ADR-012 §5/§6, Architecture Overview startup sequence;
  - designer: Login V1.1 → V1.2 after two reviews (52 states);
  - compliance: RC or RNE (law 2018-52), grades corrected after review, accountant Q5d;
  - reviewer: six reviews; the final recheck stopped on the usage limit and resumes after the reset.
- **Waiting on the lead:** analyst round (Login spec gaps S1–S17, PROD-003 scale code, backlog items) after the 2026-12-08 decisions; one line in Sale finalisation l.324 (architect).

| Team | Owner | Writes to | Current work | Status | Next |
|---|---|---|---|---|---|
| Product owner | you | decisions, merges | see "Waiting on the product owner" | — | accept ADR-011/012/013; validate mockups |
| Lead (PM, tech lead) | main session | shared notes: Sprint Plan, Progress, Home, Open Questions; code with test-engineer | PR checks, review fixes, this round | running | — |
| Design | ux-designer | `05 Design/` | **direction rounds 1–2**: 8 visual directions A–H on Checkout and Payment, `05 Design/Directions/`; no violet; Fluent 2 digest in `05 Design/References/` | done 2026-12-06; designer recommends F « Affiche » | your pick (+ font, after-sale placement, fixed banknote keys, inert pay slot); reviewer on the full set in the chosen direction | your pick, then every screen of the inventory in that direction |
| Product | product-analyst | `01 Vision/`, `02 Product/`, `08 Meetings/` | Receipts & Printing spec **v0.2** (30 requirements, review fixes in); backlog "Payment-method correction" and "Card two-step confirmation"; Payments « To specify » list | done 2026-12-05 | your 6 receipt decisions; next: align Users & Roles with accepted ADR-012 (`ProductEdit` rename, audit when the action happens, manual weight (a) for Sprint 1) and the remaining "ADR-012 (proposed)" mentions in Receipts & Printing (l.107, l.141, l.155, l.239); interview guide receipt questions and cash-handling questions (how the shop settles millimes, which direction, whether it has 10-millime coins for change; ADR-014 review M4), backlog "Arabic receipt as raster image", Payments spec; Receipts & Printing l.76 "VAT detail per rate" → per VAT code, M6 cites Data Model l.265 (was l.253), the VAT row label comes from the code (« Exonéré » for `EXEMPT`) |
| Architecture | architect | `04 Architecture/`, `09 Brainstorm/` | Sale finalisation flow: decisions 1 and 4, then review fixes (double tap, printing, mis-taps, card rule) | done 2026-12-05 | your 3 flow decisions (weight at the tap, wrong method, card) |
| Compliance | compliance-researcher | `03 Domain/`, accountant questions | accountant questions: Q5a–c, Q19 extended, Q20–Q23, call order; Legal & Fiscal Compliance sources | done 2026-12-05 | after the call: record answers (expert opinion unless he cites a text); Legal & Fiscal Compliance l.77 (no-op `IFiscalRecorder` replaced, ADR-012 accepted) |
| Dev | lead + test-engineer | `src/`, `tests/`, on a branch | task 7 merged (PR #7); CLAUDE.md team model (#6) and no-violet merged; `main` = `35d4bea`, no open branch | idle | task 9 learning notes; Sprint 0 bilan |
| DevOps | devops | `.github/`, `build/` | idle | — | — |
| QA | reviewer | nothing (read-only) | waiting for deliveries | — | review each delivery |

## Timeline
```mermaid
gantt
  title Millime: design block and sprints
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  section Design
  D1 users, architecture, flows       :done,   d1, 2026-12-03, 1d
  section Build
  Sprint 0 walking skeleton           :active, s0, 2026-12-03, 14d
  Sprint 1 sell a ticket (domain)     :        s1, after s0, 14d
  Sprint 2 receipt printer            :        s2, after s1, 14d
  Sprint 3 scanner and products       :        s3, after s2, 14d
  Sprint 4 scales                     :        s4, after s3, 14d
  Sprint 5 checkout and payment       :        s5, after s4, 14d
  Sprint 6 register session and Z     :        s6, after s5, 14d
  Sprint 7 stock                      :        s7, after s6, 14d
  Sprint 8 users, PIN, backup         :        s8, after s7, 14d
```

## Status by area
### Current sprint: Sprint 1 (sell a ticket, saved append-only)
| # | Task | Status |
|---|---|---|
| 1 | Gate 1 | done 2026-12-07 |
| 2–3 | EF Core packages; data spike | done; merged 2026-12-08 (PR #10, c15ade1) |
| 4 | Failing tests, sale and payment | done |
| 5 | Domain code | done; merged 2026-12-08 (PR #11–#13) |
| 6 | Schema | to do, after the 2026-12-08 decisions |
| 7 | Transactions | to do (cut line: moves to Sprint 2 if late) |
| 8 | README fixes | to do |

### Previous sprint: Sprint 0 (walking skeleton)
**Closed 2026-12-06: tasks 9 of 9, Gate 2 passed, ≈ 15 h actual vs 14.25 estimated.** Details in [[Sprint 0]].

| # | Task | Status |
|---|---|---|
| 1 | Agent team, `.gitignore` | done (PR #1) |
| 2–4 | Build config, solution, CI | done (PR #2, #3); `Pos.Ui` and `Pos.Till` moved to task 7 |
| 5–6 | Fiscal tests and value types | done (PR #4, #5), 309 tests |
| 7 | Till window "Millime" | done (PR #7, 2026-12-06) |
| 8 | GitHub settings | done 2026-12-06 (product owner) |
| 9 | Learning notes | done 2026-12-06: `10 Learning/` GitHub Actions, MinVer, NuGet Audit, dotnet format, Microsoft Testing Platform |

### Sprints
| Sprint | Status |
|---|---|
| D1 design block | done 2026-12-03 |
| 0 | done 2026-12-06 |
| 1 | in progress (2026-12-07 → 2026-12-20), 14 h |
| 2–8 | planned, not estimated; pilot gate (5 restore and migration tests) in the [[Sprint Plan]] |

### ADRs ([[ADR Index]])
| Status | ADRs |
|---|---|
| Accepted | 001–014 (013 and 014 on 2026-12-07) |
| Proposed dated notes | ADR-007 (`Users/` folder, OK given), ADR-008 §4, ADR-009 §1–§4, ADR-012 §5/§6, ADR-013 §4 (PROD-022): decide 2026-12-08 |

### Mockups ([[UI-UX Principles]] screen inventory)
| Screen | Sprint | Status |
|---|---|---|
| Visual direction (all screens) | — | G3 chosen 2026-12-06 |
| Receipt | 2 | **V1.3 validated 2026-12-07** (V1.2 validated 2026-12-06); spec v0.5 → v0.6 after ADR-014 acceptance (decision 10, K–M, VAT fallback, quantity-1 refund line, hyphen minus, V1.2 mismatch table) |
| Checkout and Payment | 5 | **V2.3 validated 2026-12-06**; the next version records Login Q8a/Q8b |
| Device settings | 2–4 | to do |
| Product management | 3 | to do |
| Payment | 5 | to do |
| Register / Z | 6 | to do |
| Goods receipt, Low stock | 7 | to do |
| Login and users | 8 | **V1.2** (2026-12-07, after two reviews); final recheck pending; Q1–Q10 for you on 2026-12-08 |
| Backup, Startup failure | 8 | to do (Startup failure gets a "can't write to the disk" cause, ADR-009 §2 note) |

### Outside actions
| Action | Status | Needed by |
|---|---|---|
| Accountant (Q1, Q14, Q15, Q18, Q19; new Q5d on RC/RNE) | to do | Q14/Q15 (tests ship on the named assumption until then); Q1, Q5d (iii), and (i)–(ii) if the register field is removed, before the pilot |
| Return visit to shop 01 | to do; no date yet | the Sprint 2 kickoff (printer), the Sprint 4 kickoff (scale labels) |
| Hardware purchase | models chosen in the brainstorm; timing to decide | the Sprint 2 kickoff (recommended) |
| Name checks for "Millime" (INNORPI, domains) | to do | before any public use |
