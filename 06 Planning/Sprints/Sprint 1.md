---
type: sprint
status: in progress
start: 2026-12-07
end: 2026-12-20
---
# Sprint 1: sell a ticket, saved append-only

*Drafted by the lead on 2026-12-07, after ADR-013 and ADR-014 were accepted; reworked the same day after two reviewer passes (tests by name, `Authorization` kept, flow steps, estimate, the true reason for moving the refund, spike kept out of the migration chain). **Gate 1 answered 2026-12-07: yes to all.***

## 1. Goal and scope
- **Goal (one sentence):** a sale is built, priced, settled in cash or card and saved append-only in a real SQLite file, in one transaction, entirely from tests, with every fiscal rule it touches tested first.
- **In Sprint 1:**
  - **Sale:** lines, weighed lines (BR-006), line discounts, ticket discount spread (BR-009), VAT per code with the rate resolved at commit on the local date (BR-007, [[ADR-013 Shop fiscal settings]] §4), totals.
  - **Payment:** `CashSettlement` and the `CashRounding` row (BR-014, [[ADR-014 Cash rounding]]), card, mixed.
  - **`Authorization` (ADR-012 §2, the part the fiscal writer needs):** the value with its `internal` constructor, the finalise re-check ("every protected change carries an `Authorization` for its action", an `Id` used once), `ApprovedById` copied onto the row. The tests create it through `InternalsVisibleTo` for **both** `Pos.Domain.Tests` and `Pos.Data.Tests` (task 7 finalises approved changes); `PermissionService` comes in Sprint 3.
  - **Register:** `OpenSession` as production code with no screen: the BR-012 check runs in the `SessionOpened` insert, in the same transaction as the one-open-session guard. A test builder calls it; it does not replace it.
  - **Persistence:** `Pos.Data` (EF Core, SQLite). Tables: `Store`, `Till`, `User` (all Data Model columns; the tests fill `PinHash` with a fixture value, since creating users and PINs is Sprint 3/8), `StoreFiscalProfile`, `VatRate` with its seed, `Product` (the Data Model columns a sale needs: name, price, `SoldBy` for weighed lines, required VAT code; barcodes are Sprint 3), `SessionOpened`, `Ticket`, `TicketLine`, `TicketVatLine`, `Payment`, `StockMovement`. The CHECK constraints (ticket kind and sign, the two `Payment` checks, `StockMovement`) and the append-only triggers, in the same migration. Connections open with ADR-009's `WAL`, `synchronous=FULL` and `foreign_keys=ON`.
  - **Finalise transaction** ([[Sale finalisation]]): `BEGIN IMMEDIATE`; the open session read inside the transaction; the gap-free ticket number assigned inside it (BR-004); GUID v7 IDs (BR-005); ticket, lines, VAT lines, payments **and stock movements** written together; a failed commit leaves no row and uses no number.
- **Flows:** [[Sale finalisation]] has its sequence diagram (updated 2026-12-07): the "diagram before code" rule is met.
- **Spec:** none needed (no screen, no device: [[Sprint Plan]], Rules).
- **Accountant:** Q14 and Q15 are not answered, so the tests name the assumptions they rest on: A1, A2, A3 (ADR-010), A4 (cash rounding), A7, A8, A10 (ADR-013).
- **Definition of Done** (CLAUDE.md): merged through a green PR · tests cover the new behaviour · FR + EN texts in resource files (none expected: no screen) · docs updated (vault, `docs/`) · change-log entry from the commit message.

### Moved out of Sprint 1 (proposed, gate 1 question 1)
The Sprint Plan row for Sprint 1 comes to about **26.5 h**: the 14 h planned below plus 12.5 h moved (table), against 14 h planned. Risk first: the sale's fiscal core and its storage stay; these move.

| Item | Est. (h) | Moves to | Why there |
|---|---|---|---|
| **Refund** (domain, `RefundBuilder`, its branch in `TicketFinalisation`, reading the original ticket) | 3.5 | **Sprint 2, first** | A refund is written by the same `TicketFinalisation` as a sale ([[Refund]]; ADR-007: the only writer of ticket rows), so Sprint 2 **does reopen the fiscal writer**: it adds the refund branch (`Kind = Refund`, `OriginalTicketId`, refund-only checks, refund stock movements). The cost is small and guarded: Sprint 1's sale tests fail if the sale branch changes. It stays the first fiscal work of Sprint 2, before any hardware. |
| ADR-012 in code beyond `Authorization`: `PermissionService`, the matrix, the Manager PIN check (PBKDF2, USER-029), the audit log | 3–4 | **Sprint 3** | Nothing asks for a permission before the first screens (products, Sprint 3). The fiscal writer's API is already final in Sprint 1, because `Authorization` stays. |
| VAT rate entry by a Manager, with its guardrails | 1 | **Sprint 3** | It comes with the Shop settings screen (ADR-013 follow-up 10). Sprint 1 only reads rates and seeds them. |
| `till.json` (replaces `--culture`), logging and a crash log (Team review #8; Sprint 0 compromises) | 2 | **Sprint 2** | The till first needs settings (printer profile) and a log in Sprint 2. |
| Backup before migration, restore on failure (CLAUDE.md Data; ADR-009) | 1.5 | **Sprint 2** | In Sprint 1 the database runs only in tests: `Pos.Till` does not reference `Pos.Data` (gate 2, check 5). The first till start that migrates a real database is Sprint 2, and the backup ships with it. |
| Invariant money formatter and parser with the signed format (RCPT-002, v0.6) | 1 | **Sprint 2** | Its first user is the receipt. |

**What this does to the next sprints (named, not hidden):** Sprint 2 takes on about 8 h before any printer work (refund 3.5, `till.json` and logging 2, backup 1.5, formatter 1), so its printer work will not fit in one sprint. Sprint 3 takes on 4–5 h (ADR-012, rate entry) plus the Shop settings and first-run screens. **The MVP plan very likely grows by one sprint**; the demo date set at the end of Sprint 1 (Sprint Plan decision 2) will include it. Dated notes go on Sprint Plan rows 2 and 3 after gate 1.

## 2. Tasks
Capacity: 20 h, **14 h planned** ([[Sprint Plan]]). Sprint 0 came in at ≈ 15 h for 14.25 h estimated. Owners follow the team table: the test-engineer writes tests only, the lead writes the code, devops owns root config.

| # | Task | PR (branch) | Owner | Est. (h) | Actual (h) |
|---|---|---|---|---|---|
| 1 | **Gate 1** answers; the Sprint 1 structure validated by the product owner (§3) | — | lead + you | 0.5 |  |
| 2 | **Packages:** EF Core SQLite and design packages in `Directory.Packages.props`; `dotnet-ef` in a local tool manifest | `feat/data-spike` *(2026-12-07: joined to task 3's branch, the product owner's go; packages only, nothing uses them before the spike)* | devops | 0.25 | done 2026-12-07: EF Core 10.0.15, `.config/dotnet-tools.json` |
| 3 | **Spike first, the one unknown:** `Pos.Data` and `Pos.Data.Tests` created; one append-only table with its trigger; a second migration that alters it; the test that the trigger is still there after both (EF Core's SQLite provider rebuilds tables for many changes, and a rebuild drops triggers: Team review #7); the real-file test harness with ADR-009's pragmas. Decides how every later migration keeps its triggers. **The spike's table and its two migrations live in a test-only `DbContext` in `Pos.Data.Tests`**, never in `Pos.Data`'s migration chain (a dummy append-only table would otherwise ship in every till's database); only the mechanism moves into `Pos.Data`. | `feat/data-spike` | lead (code) + test-engineer (test) | 1 | code done 2026-12-07; after `/code-review` 13 tests green (`recursive_triggers` pragma, `MissingTriggers` startup check added); commit `41f3f77` pushed, PR to open. *2026-12-07: second commit `8be6105`: the triggers now commit in the rebuild's transaction (before EF's closing `PRAGMA foreign_keys = 1`); test TR7_Triggers_commit_in_the_same_transaction_as_the_rebuild, red before the fix; 326 tests green.* The spike caught a real bug: the triggers were written before EF's table rebuild, so the rebuild dropped them; fixed by generating them after it. Mechanism (`IsAppendOnly()` + every migration recreates the triggers) proposed as a dated note on ADR-009 §3 |
| 4 | **Failing tests, sale and payment** (tests by name, §2.1, task 4) | `feat/sale-domain` | test-engineer | 2 | done 2026-12-07: 72 test methods, 207 cases, written red against the lead's contract stubs (two rounds: the test-engineer's contract gaps fixed in the stubs' docs) |
| 5 | **Domain code** until task 4 is green: cart, lines, discounts, VAT per code and rate resolution (`TimeProvider`, Africa/Tunis), `CashSettlement`, `Authorization` re-check, `OpenSession` rules | same feature; a second PR if over 400 lines | lead | 3 | code done 2026-12-07, 519 tests green, not committed; ≈ 730 lines of code + 1,290 of tests, so split into PRs. `OpenSession` rules moved to task 7 (no task-4 test needs them). New folder `Users/` (`Authorization`, `PermissionAction`) to confirm. *2026-12-07: `Users/` OK (product owner; ADR-007 note). `/code-review high`: 4 fixed with a failing test first (a discount bringing the total to 0 left the cart stuck; a weighed line rounding to 0; `FiscalClock` failing without ICU on Windows 10 1809; an Exempt row above 0 %), plus the `Check` assertion in `Settlement` tests; architect's notes: `PermissionAction` in its own file, `Authorization.AtUtc` a UTC `DateTime`. 541 tests green. Split into 3 PRs, pushed: `feat/sale-vat-rates` (f71d210), `feat/cash-settlement` (d9799ae), `feat/sale-cart` (95121d7, contains the other two: merge them first). **Backlog (Sprint 3, `PermissionService`):** bind an `Authorization` to its cart Id; today one object can be applied to two carts (ADR-012 scopes "used once" to the cart; the audit entry already targets the cart Id).* |
| 6 | **Schema:** the tables, CHECKs, triggers and pragmas listed in §1; value converters that build through the constructors (`VatRate`, `VatCode` with no default value, `Money`, `Weight`); the seed; tests on real files (§2.1, task 6). *Added 2026-12-07 (architect, after the spike): a test that a CHECK still holds after a table rebuild; every migration's Designer file keeps the `Pos:AppendOnly` mark (code-review checklist)* | `feat/data-schema` (+ `feat/data-triggers` if over 400 lines) | test-engineer (tests) + lead (code) | 3.5 |  |
| 7 | **Transactions:** `OpenSession` and finalise as in §1, with stock movements; tests on real files (§2.1, task 7) | `feat/finalise-transaction` | test-engineer (tests) + lead (code) | 3 |  |
| 8 | `docs/README.md`: `Strings.resx`, the real target framework, `Pos.Data` (carried over from Sprint 0) | `docs/readme-fixes` | lead | 0.25 |  |
| 9 | **Learning notes** in `10 Learning/`: EF Core migrations on SQLite, SQLite triggers, `TimeProvider`, the `sqlite3` tool (gate 2, check 2) | — | lead | 0.5 |  |
|  | **Total** |  |  | **14** |  |

**Order:** 2 and 3 first (the spike settles the only unknown before anything depends on it), then 4–5, then 6, then 7.
**Cut line, if the sprint runs late:** task 7 moves whole to Sprint 2, after the refund; tasks 1–6 stay (the domain and the schema, tested). Nothing fiscal is half-done. **Its cost, named:** the goal ("saved in one transaction") is then not met, gate 2 checks 2 and 4 can't run (the reference sale is saved in task 7), and Sprint 2 carries 3 h more on top of its 8 h.

### 2.1 Tests by name
Names already set by the Business Rules, ADR-013, ADR-014 and the Data Model. The test-engineer names the others after their rule (BR-004, 005, 009, `Authorization`) the same way.

| Task | Tests |
|---|---|
| 4 (domain) | `BR007_Two_codes_at_same_rate_stay_separate_lines`, `BR007_Line_snapshots_vat_code_and_rate`, `BR007_Ticket_vat_lines_one_per_vat_code`, `BR007_Two_rates_for_one_vat_code_on_a_ticket_refused`, `BR007_VatRate_resolved_at_finalisation_local_date`, `BR007_Cart_started_before_change_paid_after_uses_new_rate`, `BR007_Line_with_unknown_vat_code_refused_at_add`, `ADR013_VatRate_same_code_and_date_later_row_wins`, `PROD001_ADR013_Product_requires_explicit_vat_code`; BR-014: `A4_Note_keeps_nearest_payable_amount`, `Midpoint_rounds_cash_kept_away_from_zero`, `Nearest_payable_never_zero_for_nonzero_due`, `Exact_keys_are_payable_amounts_around_due`, `Exact_keys_record_rounding_either_way`, `Tender_below_nearest_payable_stays_partial`, `Tender_at_or_above_nearest_keeps_nearest`, `Cash_handed_over_is_cumulative`, `Typed_exact_due_recorded_without_rounding`, `Typed_cash_must_be_multiple_of_10_or_exact_due`, `Card_part_is_never_rounded`, `Rounding_changes_neither_total_nor_vat`, `Payments_sum_to_ticket_total`, `Finalise_refuses_inconsistent_settlement`, `At_most_one_rounding_row_only_with_cash` (15, each prefixed `BR014_`). **Four of them have refund cases in ADR-014's Tests table** (`Midpoint_…`, `Nearest_payable_never_zero_…`, `Payments_sum_…`, `Finalise_refuses_inconsistent_settlement`): their sale cases, and refund cases that only test `CashSettlement` with a negative amount due, are written in Sprint 1; the cases that need the refund branch of finalisation are written in Sprint 2 (row below). BR-009 spread; `Authorization` re-check, one use per `Id`, `ApprovedById` copied |
| 6 (schema) | `BR001_Append_only_triggers_exist_after_all_migrations` (**its expected list comes from the Data Model's append-only list**, not from the `DbContext`, so a forgotten table fails), `ADR013_StoreFiscalProfile_append_only_after_all_migrations`, `BR007_TicketVatLine_unique_per_ticket_and_vat_code`, `BR014_Payment_checks_reject_bad_cash_rows`, `ADR013_VatRate_seed_is_only_guardrail_exception` (**Sprint 1 part:** the `CreatedById` / `LawReference LIKE 'seed v%'` CHECK; completed in Sprint 3 with the guardrails), `ADR013_VatRate_seed_inserts_new_release_code_on_existing_till` |
| 7 (transactions) | `BR012_A8_Session_refused_until_mandatory_receipt_fields_set`, `BR013_Receipt_details_change_applies_from_next_session` (**Sprint 1 part:** `SessionOpened.FiscalProfileId`; the printed part in Sprint 2); BR-004 gap-free and "a failed commit uses no number"; BR-005 GUID v7; one open session per till; the reference sale (17,427, « 20 DT ») saved and read back |
| **Sprint 2** (with the refund, the formatter, the receipt) | the refund cases of the four BR-014 tests above that need the refund branch; `BR014_Refund_cash_rounds_to_nearest`, `BR011_Refund_line_copies_vat_code_and_rate`, `BR007_Refund_after_rate_change_keeps_original_rate`, the second refund of one line refused (unique `OriginalLineId`), `BR014_Rounding_printed_as_received_minus_sold`, `BR013_Not_registered_receipt_hides_VAT_but_lines_stored`, `BR013_Reprint_uses_profile_of_ticket_session`, `BR013_A10_Refund_after_regime_change_uses_current_profile` |
| **Sprint 3** (Shop settings, products, ADR-012) | `ADR013_First_run_requires_explicit_regime`, `ADR013_VatRate_unknown_code_refused`, `ADR013_VatRate_exempt_rate_fixed_at_zero`, `ADR013_VatRate_zero_rate_on_taxed_code_refused`, `ADR013_VatRate_past_or_today_ValidFrom_refused`, `ADR013_VatRate_law_reference_required`, `ADR013_VatRate_insert_audited`, `ADR013_VatCode_offered_only_once_rate_in_force`, `PROD001_Hidden_vat_code_kept_but_not_offered`, `PROD001_Vat_picker_shows_todays_rate_then_code_label`, `PROD001_New_product_form_has_no_vat_code_selected`; the rest of `ADR013_VatRate_seed_is_only_guardrail_exception` |
| **Sprint 6** (Z) | `BR013_Regime_change_applies_to_session_after_Z`, `BR014_Z_rounding_line_and_identity`, `ADR010_Z_two_codes_at_same_rate_stay_separate_lines`, `ADR010_Z_vat_line_per_code_and_rate_after_rate_change`, `ADR010_ZReportVatLine_unique_per_z_code_and_rate`, `ADR010_Z_session_across_rate_change_one_line_per_code_and_rate` |

## 3. Gate 1: before code
| # | Question | Options | Recommendation | Answer (product owner, date) |
|---|---|---|---|---|
| 1 | **Scope:** Sprint 1 = the sale end to end (§1); the refund moves to the start of Sprint 2; ADR-012 beyond `Authorization` and VAT rate entry to Sprint 3; `till.json`, logging, backup before migration and the formatter to Sprint 2 | (a) as proposed; (b) keep the refund and plan ≈ 17.5 h; (c) keep the refund, drop the stock movements to Sprint 7 | **(a)**: the sale is the riskiest path and every later sprint builds on it. Sprint 2 reopens `TicketFinalisation` to add the refund branch, but the sale branch is then fully guarded by Sprint 1's tests, so the reopening is cheap. (b) breaks your 70 % rule. (c) saves about 1 h only and reopens the fiscal transaction in Sprint 7. Cost of (a), named: the MVP plan very likely grows by one sprint. | **(a)** (2026-12-07) |
| 2 | **Structure** (agreed before code): new `src/Pos.Data` (`net10.0`, references `Pos.Domain` only) and `tests/Pos.Data.Tests`. Feature folders, flat inside (ADR-007, note 2026-12-04), the same names in `Pos.Domain` and `Pos.Data`: `Fiscal/` (existing `Money`, `VatRate`… plus `VatCode` and the dated rate), `Sales/` (cart, ticket, lines, discounts, VAT lines, finalisation; the refund joins it in Sprint 2, split into `Sales/Refunds/` only past about 10 files), `Payments/` (`CashSettlement`, payment rows), `Register/` (session, `OpenSession`; the same name as `Pos.Ui`'s `Register/`), `Shop/` (store, till, fiscal profile), `Products/` (product; the name `Pos.Ui` will use); `Pos.Data/Migrations/`. **Name clash:** `Fiscal/VatRate` is already the basis-point value type, so the dated row of the `VatRate` table becomes the class **`DatedVatRate`** (table name unchanged) | (a) as listed; (b) rename the value type instead | **(a)**: it follows ADR-007's own example (`Sales/Refunds/`), keeps the session where Sprint 6 and the UI expect it, and leaves 300+ tests on `VatRate` untouched. | **(a)** (2026-12-07) |
| 3 | **PR size:** do EF Core's generated files (migration `.Designer.cs`, model snapshot) count toward the 400-line limit? | (a) excluded, each PR description gives both counts; (b) counted, so task 6 splits into more PRs | **(a)**: the limit is there to keep a review readable, and nobody reviews generated code line by line. Tests and code may still be two PRs when one would pass 400. | **(a)** (2026-12-07) |
| 4 | **Dates:** 2 weeks from your answer | — | **2026-12-07 to 2026-12-20** if you answer today. | 2026-12-07 to 2026-12-20 (2026-12-07) |

**Product-owner items during Sprint 1 (no hours planned):** the return visit to shop 01 and the printer purchase after it, both before the Sprint 2 kickoff ([[Sprint Plan]], dependencies; [[Hardware market options (Tunisia)]]).

**After gate 1 (lead and owners, dated notes):** Sprint Plan rows 1–3; [[Users & Roles]] (Sprint 1 keeps only `Authorization`; the matrix, PIN and audit log are Sprint 3; product analyst); [[Architecture Overview]], "Bootstrap file… Sprint 1 scope" (architect); [[Data Model]]: the `DatedVatRate` class name for the `VatRate` table (architect); Sprint 0's named compromises that say "Sprint 1".

## Log
- 2026-12-07: **Gate 1 passed**, "yes to all" (scope (a), structure (a), generated EF files excluded from the 400-line count, 2026-12-07 to 2026-12-20). Sprint 1 started. Dated notes after gate 1 sent to the architect and the product analyst; Sprint Plan rows 1–3 and Sprint 0's compromises updated by the lead.

## 4. Gate 2
- **Every PR, before merge:** CI green; `/code-review` done, then your review; the PR's last commit is the one the lead announced.
- **Once, at sprint end** (the lead runs them and shows the evidence; you confirm):

| # | Action | Expected result | OK? |
|---|---|---|---|
| 1 | Full test suite on CI and locally | green; every test of §2.1 tasks 4, 6 and 7 present by name (rules BR-001, 003–009, 012–014) | |
| 2 | Run the reference-sale test with `POS_TEST_KEEP_DB=1` so it keeps its database file; with `sqlite3`, try an `UPDATE` and a `DELETE` on `Ticket`, `Payment` and `TicketVatLine` | each refused by its trigger (ADR-009 §3: the triggers hold against a hand-written query, not only through EF Core) | |
| 3 | Compare the expected list in `BR001_Append_only_triggers_exist_after_all_migrations` with the Data Model's append-only list | the Sprint 1 tables of that list are all there; the test fails if one is removed | |
| 4 | Read the stored reference sale | `Ticket` total 17,427; its `TicketVatLine` rows as in Receipts & Printing's reference ticket; `Payment` cash `Tendered` 20,000, `Amount` 17,430, `Change` 2,570, and a `CashRounding` row −3 | |
| 5 | `Pos.Till`'s project references | no reference to `Pos.Data`: Sprint 1 never migrates a real database, so moving the backup to Sprint 2 is safe | |

## 5. Bilan
*At sprint end, also:* set the **target demo date** (Sprint Plan decision 2); record the hours of design work done beside the sprint, which Sprint 0 left uncounted.

## 6. Team retro
*Due at the end of Sprint 1 (CLAUDE.md): what each agent got wrong or did well, which instructions to adjust.*

## 7. Retro
- 👍 
- 👎 
- 🔧 
