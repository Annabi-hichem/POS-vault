---
status: accepted
date: 2026-12-05
accepted: 2026-12-07
---
# ADR-013 Shop fiscal settings

## Context
A till must know a few facts about its shop before it sells:
- what to print at the top of each receipt;
- whether the shop is registered for VAT;
- the VAT rates in force;
- how its printer lays out a receipt.

Some of these differ per shop. Others are rules of law that only look like settings. Several are still unknown:
- the mandatory mentions on a till receipt: not found ([[Legal & Fiscal Compliance]], "Receipts, invoices, numbering, retention" and R4: no official list for non-NACEF retail), asked in [[Questions for the accountant]] Q5;
- whether retail is subject to NACEF (Q1), which could add mentions;
- the VAT regime (Q19);
- the VAT method, assumptions A1 and A3 ([[ADR-010 Money VAT rounding and Z report]] §2 and §5; Q14, Q15).

Team review decision 13: **keep the VAT engine whatever the regime**, and wait for the accountant on the regime setting.

Three forces shape the design:
- **Correctness of fiscal records.** Tickets are append-only ([[ADR-005 Data ownership and sync]], [[ADR-011 Ticket lifecycle numbering refunds and data folder]]). A reprint must show what the original showed.
- **Offline tills.** A Finance Law rate change must take effect on its date, even if the till hasn't been updated.
- **Installers make mistakes.** A setting that can silently break the Z or the perpetual totals is a defect, not a feature.

The product owner chose this direction (relayed by the lead, 2026-12-05; confirmed in the lead's session). It is a fiscal ADR, so the overnight wait and a review apply (Team review decision 3).

## Options considered

### What may be a setting
1. **Make every uncertain fiscal rule a setting** (VAT method, rounding, mandatory fields), so the accountant's answer needs no release. Rejected:
   - an installer can pick a wrong method silently;
   - every combination needs tests;
   - two shops under the same law would compute differently.
2. **A setting only for what differs per shop. Dated legal values are dated data. Methods and rules live in code, tested, and change through a release.** *(chosen)*

### How a ticket keeps the receipt details and regime it was issued under
1. **Mutable `StoreSettings`, no history.** Rejected: a reprint after a change shows the new details, which makes the change retroactive.
2. **A copy of the fields on each ticket** (name, address, matricule fiscal, ~~RC,~~ phone, regime: about 150–250 bytes). *(RC struck 2026-12-08: no register field, §2a note.)*
   - Self-contained: a reprint needs no join, and a synced ticket carries everything.
   - Storage is not the issue: at 50 tickets a day it is about 4 MB a year.
   - But the copy must also go on the `ZReport`, which is printed with the same header and also depends on the regime.
   - And "from the next session" becomes a rule checked in code, not a property of the data.
3. **Versioned, insert-only profile rows, referenced by the ticket's version Id.** One place for the facts. But a ticket and a Z of the same session could point to different versions unless code forbids it.
4. **Versioned, insert-only profile rows, referenced once by `SessionOpened`.** *(chosen)*
   - Tickets (sales and refunds) and the Z reach their version through `SessionId`, which is already on every one of them and never changes.

## Decision

### 1. The rule
- **A setting exists only for what differs per shop, never for a rule of law.**
- **Dated legal values (rates, amounts) are dated data. Methods and rules are code.**
  - Dated data: rows with a `ValidFrom`, entered in advance, never updated (§4). Examples: VAT rates, and the ticket stamp amount once Q6 is answered.
  - Code: tested, and changed through a release. Examples: the VAT method, rounding, numbering, the mandatory receipt fields, the Z content.
- Where the law is still unknown, the code holds a named assumption (🅰️), and its test names it.

### 2. Three settings
**a. Receipt details** (shop name, address, matricule fiscal, ~~RC,~~ phone).
- The values are a Manager setting.
- **The list of mandatory fields is code.** 🅰️ **A8:** name, address and matricule fiscal are mandatory; ~~RC and phone are optional~~ phone is optional *(amended 2026-12-08, note below)*. This holds until the accountant answers Q5, and Q1 if retail falls under NACEF.
- **The till refuses to open a session, and so any sale, until the mandatory fields are filled.** There is no sale without an open session (Team review #56).
- A release that adds a mandatory field makes the next session open ask for it.
- *Decided 2026-12-08 (product owner): no register field (RC/RNE option (b)).* There is no « registre de commerce » or RNE field in the shop settings, first-run setup step 3, the receipt or `StoreFiscalProfile`; the receipt identifies the shop by its matricule fiscal only. Passed the overnight wait and the reviewer's second opinion.
  - **Why:** nothing ever backed the field (no mention list read for a ticket or an invoice names a register number), and law 2018-52 replaced the « registre de commerce » with the RNE, so an « RC » field invites an obsolete number. Under §1 a setting earns its place only when a rule asks for it on our documents ([[Legal & Fiscal Compliance]], "Trade register: RC or RNE (added 2026-12-07)", options and reasons).
  - **Add-back path:** if the accountant's answer to Q5d (i) or (ii) says a ticket needs a separate register line, a release adds a **nullable** column to `StoreFiscalProfile` (allowed on an append-only table: [[ADR-009 Local database and backup]] §3 note 2026-12-07; [[Data Model]], Conventions, "Migrations on append-only tables"), its FR + EN labels, and the receipt line. The shop enters the number in a new profile version, which applies from the next session (§5). Compromise C6.

**b. Tax regime: VAT-registered or not** (Q19).
- **The VAT engine always computes** (decision 13): `TicketVatLine` and `ZReportVatLine` are written for every ticket and Z.
- The regime only changes what the receipt and the Z **show**: the per-rate VAT breakdown, and any mention the accountant requires (Q19).
- **No default.** There is no evidence either way, so first-run setup forces the choice. *(A9 withdrawn, 2026-12-05 review.)*

**c. Printer profile, including paper width.**
- It is a **till device setting** ([[ADR-008 Hardware abstraction]] §5).
- Its fields are to be defined in the Sprint 2 v0.1 spec ([[Hardware market options (Tunisia)]], "Gaps for sprint kickoffs"): columns per line, code page and its `ESC t` value, cutter. There are no drawer fields, because the drawer is out of the MVP ([[MVP Scope]], "Out of scope (later)", cash drawer).
- It is not fiscal, so it has no lock and no versioning. A change applies at once; it is audited like other `TillSettings`.
- A reprint uses the current profile for **layout**, and the original's data for **content**.

**Unchanged:** the ticket stamp opt-in stays in `StoreSettings` ([[Data Model]], `StoreSettings`), as today, until Q6 is answered. This ADR adds no new setting for it. The stamp amount stays a free value until Q6, against the §1 rule: compromise C5.

**Cash rounding:** not a setting. It is a rule in code, always on, with a 10-millime step ([[ADR-014 Cash rounding]] §6, ~~proposed~~ accepted 2026-12-07), which follows this ADR's §1 rule. *(Amended 2026-12-06 to match ADR-014: it read "the ticket stamp and cash-rounding opt-ins stay in `StoreSettings` … until Q6 and Q16 are answered".)*
- **If ADR-014 is rejected,** cash rounding stays the `StoreSettings` opt-in of [[ADR-010 Money VAT rounding and Z report]] §8, off by default, until Q16 is answered, and follow-up 4 keeps it. This goes against §1, like the stamp (C5); ADR-013 then gets a compromise row before acceptance.

### 3. Not a setting: the VAT calculation method
- The method (TTC extraction per rate on the ticket total, A1/A3) is law, and the same for every shop.
- A per-shop choice would let an installer pick a wrong method silently. That would break the agreement between tickets, the Z (which sums the tickets' VAT, ADR-010 §5) and the perpetual totals (ADR-011 §3).
- The method is isolated in `VatExtraction` and the per-rate summing in Pos.Domain. If the accountant answers differently, the fix is one release.
- The tests name the assumption: `BR007_A1_A3_…`.
- The same rule covers rounding (A2, BR-008), numbering (BR-004), discount spreading (BR-009) and the Z content (A6).

### 4. VAT rate values are dated data
- This confirms [[ADR-010 Money VAT rounding and Z report]] §1 and the [[Data Model]]: `VatRate` rows (`Code`, `RateBp`, `ValidFrom`) are insert-only. A change is a new row; products keep their `VatCode`.
- **The set of VAT codes is fixed and ships with the release** (product owner, 2026-12-06): `STD`, `R13`, `R7`, `EXEMPT`. No 0 % rate exists (VAT Code art. 7, [[Legal & Fiscal Compliance]] R3). A Manager adds dated rates to an existing code, never a new code. Why: a new VAT category comes from a Finance Law, and its receipt and Z label must be in the FR + EN resource files and reviewed; a Manager-typed label would print untranslated, unreviewed text on fiscal documents.
  - **Rules of the set** (added 2026-12-06 after the review; the product owner validates them at acceptance):
    - **A release never removes a code.** A code that leaves the law is only hidden from product editing: refunds and reprints of old tickets still need the code and its FR + EN labels.
    - **A hidden code stays on its products** (product owner, 2026-12-06): a product keeps a code hidden by a release, and is sold with it, until a user changes it. A hidden code is never offered for a new choice, on creation or on a change. Test: `PROD001_Hidden_vat_code_kept_but_not_offered`.
      - *Note 2026-12-07 (~~proposed~~ **accepted 2026-12-20 by the product owner**; records decision 7 (b) of [[Products & Inventory]], product owner 2026-12-07):* **a release that hides a VAT code ships PROD-022**, the notice and filter listing the active products still on a hidden code (the real fix of PROD-001's named gap). **Trigger, concretely:** the pull request that hides the first code. No shipped code is hidden today, and the code set has no "hidden" property yet (`Pos.Domain/Fiscal/VatCode.cs` is a plain enum), so hiding a code is a code change made in one PR. That PR adds the hidden property **and** PROD-022 with its test `PROD022_Products_on_hidden_vat_code_listed`, or it doesn't merge (a review check; CLAUDE.md, Pull requests). Later PRs that hide a code reuse PROD-022 and add a test case for that code. Why here: decision 7 (b) holds only once this trigger is written in ADR-013 §4; without it, PROD-022 is built in Sprint 3 (decision 7, fallback (a)).
    - **A code is offered for products only once it has a rate in force** (local date ≥ its earliest `ValidFrom`); until then it is hidden like a code that left the law. Why: the cart refuses a product whose code has no rate in force at add time (below, "The rate is resolved at finalisation"), so offering it only lets a Manager build a product that can't be sold yet. *(Added 2026-12-06 after the final review; **new proposed text, the product owner validates it at acceptance**.)*
    - **A rollback below the release that introduced a code is blocked** (added 2026-12-06 after the second review). The older release has no labels for that code, and the seed has already given it a row, so its reprints, refunds and Z lines would print an unknown code. The check (the target release's code set must hold every code in the `VatRate` table) belongs to the installer and update ADR (follow-up 14). **Cost:** once a release that adds a code has run on a till, a faulty release there is fixed only by a newer release, never by going back.
    - **`EXEMPT` is fixed at 0 bp.** The rate entry refuses any row for it. A product that becomes taxable changes code (a `ProductEdit`, audited); exempt never becomes a taxed code.
    - **A taxed code never gets 0 bp.** The rate entry refuses 0 on `STD`, `R13`, `R7` and any later taxed code: the VAT Code has no 0 % rate (art. 7, [[Legal & Fiscal Compliance]] R3), and exempt is its own code. *(Added 2026-12-06 after the final review; **new proposed text, the product owner validates it at acceptance**.)*
    - **A code outside the shipped set is refused**, on a product and on a rate entry.
    - **Each code has a label in the FR + EN resource files, shipped and reviewed with the release** (shown in the product picker with today's rate, PROD-001, and on receipt and Z rows as RCPT-040 says). **Each taxed code also has a short tag** there. The tag prints only when two VAT rows of one ticket or one Z share a bp, so the reader can tell them apart ([[Receipts & Printing]] RCPT-040). `EXEMPT` has no tag: it is the only 0 bp code (a taxed code never gets 0 bp, above), so its tag could never print. *(Added 2026-12-06 after the second review, from RCPT-040; tag limited to taxed codes the same day.)*
      - *Note 2026-12-07 (decision V.1, product owner 2026-12-06; [[Receipts & Printing]] RCPT-040, v0.6):* the receipt's VAT block groups by rate (each row the sum of the stored per-code rows, « Exonéré » its own row), so **no tag ever prints on a receipt**: "of one ticket or one Z" now reads **of one Z**. Labels still show in the product picker (PROD-001) and on the Z rows.
    - **The codes have a fixed display order: `STD`, `R13`, `R7`, `EXEMPT`.** It sorts VAT rows that share a rate, on the receipt and on the Z; the rows themselves follow RCPT-040's rule (`EXEMPT` first, then ascending rate). A code added by a later release gets its place in this order in that release. Why: a fixed order, not the insert order, prints the same ticket the same way on every reprint. *(Added 2026-12-06 after the second review, from RCPT-040.)*
      - *Note 2026-12-07 (decision V.1, product owner 2026-12-06; [[Receipts & Printing]] RCPT-040, v0.6):* on the receipt, rows that share a rate merge into one row (the sum of the stored per-code rows), so this order now sorts rows **on the Z only**. Receipt rows follow RCPT-040's rate order, with « Exonéré » its own row.
    - **No default code** (product owner, 2026-12-06). A product's VAT code is a required choice when the product is created; nothing is pre-filled. Why: the MVP has no categories to derive it from, and where "food" (exempt at retail) ends is open ([[Legal & Fiscal Compliance]] R3, Q24). A pre-filled code would be a silent guess on a fiscal field.
- **A Finance Law change is entered in advance** by a Manager with its effective date. An offline till switches on that date, with no release.
- **Why a Manager screen, not a release** (product owner, 2026-12-05): a Finance Law is often published in late December for 1 January. That is too short to wait for a release and an update. **Guardrails on rate entry:**
  - **Manager screen only** (`Settings`), never a Cashier.
  - **Future effective date only:** `ValidFrom` must be after today's local date. Today and past dates are refused (C4).
  - **Insert-only:** it never edits an existing row. A correction is a new row (below).
  - **The law reference is required** (e.g. "LF 2027 art. x"). It is stored on the `VatRate` row in a new field, `LawReference`.
  - **Audited:** the insert and its `Settings` audit entry are written in one transaction (ADR-012 §6).
  - **Confirmation before saving:** the screen shows the code, the old rate, the new rate and « prend effet le {date} à 00:00 », and asks the Manager to confirm.
  - **The seed is the only exception** (below): its rows are inserted at startup, not by a Manager, with past dates and `LawReference` = "seed vX, unverified (Q11)".
- **The rate is resolved at finalisation** (lead's decision for this proposal):
  - The rate used is the row with the latest `ValidFrom` ≤ the **local date (Africa/Tunis) at commit**.
  - **Why:** prices are TTC (A1), so the amount the customer pays doesn't depend on the rate. Only the VAT split does, and it must use the rate in force at the moment of sale, which is the commit.
  - **Sale lines only:** `TicketFinalisation` resolves the bp of each sale line's VAT code inside its transaction, snapshots it on the line, and **computes the per-rate totals from those bp, not from the cart's figures**. The cart may preview VAT; the stored and printed figures come from the commit.
  - **Refund lines copy the original line's `VatCode` and `VatRateBp`** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4). So a refund after a rate change reverses VAT at the rate originally charged, not at the new rate.
  - **When a line is added, the cart refuses a product whose VAT code has no rate in force** at that local date ([[Sale finalisation]], "Failure cases"); its bp is resolved at commit. Why this holds: rate rows are never removed and the date only moves forward, so a rate in force at add time is still in force at commit. Checking only that the code exists would accept a code with only a future-dated rate and fail at payment, with the customer waiting.
- **Two rows with the same code and the same `ValidFrom`:** the later-inserted row wins. This is how a wrong future row is corrected without an `UPDATE`.
  - "Later" is an insert sequence, `Seq`, assigned in the insert transaction. It is not `CreatedAtUtc`, which depends on the clock.
  - It is not the GUID v7 Id either: the [[Data Model]] (Conventions, "Ordering") says never to sort by Id, because GUID v7 is not strictly ordered within a millisecond.
- **Why no back-dating:** past tickets keep their snapshot, so a back-dated row would only mislead the reader (compromise C4).
- **Tickets keep their snapshot `VatRateBp`** (ADR-005).
- **Edge case: a session open across the effective date.** Tickets committed before midnight carry the old rate and tickets after carry the new one. The Z groups by the snapshot `VatCode` and `RateBp` ([[Data Model]], `ZReportVatLine`), so it shows one line per code and rate actually charged. It never recomputes. The same holds for a refund of a ticket sold before the change.
  - **One rate per code on a ticket** follows from resolving the rate once, at commit: the [[Data Model]] makes `TicketVatLine` unique on `(TicketId, VatCode)`. If commit-time resolution is not accepted, the Data Model's named fallback applies (`TicketVatLine`: unique on `(TicketId, VatCode, RateBp)`, like the Z).
- **Seed:** the release ships a first row for each of its codes: `STD` 1900, `R13` 1300, `R7` 700, `EXEMPT` 0, each with **`ValidFrom` = 2023-01-01**, the date the rates were read as of (below). A code added by a later release ships with the effective date of the law that created it.
  - It runs at startup, after the migrations, and inserts a code's first row **only if that code has no row yet**. First-run setup gets all four; a release that adds a code gives that code to an existing till without touching the others. *(Changed 2026-12-06: it ran only when the `VatRate` table was empty, which would have left a code added by a later release with no rate on existing tills.)*
  - It never adds a row to a code that already has one: a Finance Law rate on an existing code is the Manager's dated entry (above).
  - The seed is **the only path that bypasses the entry guardrails**: past dates, no Manager confirmation, and `LawReference` = "seed vX, unverified (Q11)", where vX is the release version.
  - These values are ⚠️ **read as of 1/1/2023** (VAT Code art. 7, DGELF consolidation, [[Legal & Fiscal Compliance]] R3); LF 2024–2026 unchecked (Q11).
  - 13 % may be phased out (Team review #28).
  - **Pilot gate (product owner, 2026-12-06): Q11 is answered before the first real sale**, like Q16 ([[ADR-014 Cash rounding]] §6). Why: **tickets sold at a wrong seed rate can't be corrected.** The rate itself can be: a Manager enters the right rate as a dated row, which applies from the next day (C4). But every ticket sold until then keeps the wrong rate in its append-only VAT lines, and every Z sums them. If Q11 finds a change, the release before the pilot corrects the seed's values and `ValidFrom`. The seed never adds a row to a code that already has one, so a till installed before that release starts the pilot from an empty database. **This is allowed only because no real sale exists before the gate.** Once a till has made a real sale, its database is never reset (ADR-005): a wrong rate is then corrected by a dated row, and the tickets already sold stay as they are (C4).
- **Gap: no screen holds this today.** The [[UI-UX Principles]] screen inventory has no place to enter a rate, the receipt details or the regime. **Proposal:** a **Shop settings** screen (« Paramètres du magasin »), Manager, **Sprint 3**, next to Product management. A product's VAT code needs its rates, and the same screen holds the receipt details and the regime. First-run setup reuses its form. Follow-up for the ux-designer and the product-analyst.

### 5. Guardrails
- **Who:** Manager only, never a Cashier. The action is **`Settings`** ([[ADR-012 Users roles and permissions]] §2). Its scope in [[Users & Roles]] (Permission matrix, `Settings` row) already reads "Store, VAT, receipt, device and backup settings", so **no new action is needed**.
  - "Installer" means the first Manager during first-run setup. There is no hidden technician account ([[Users & Roles]], Open questions, item 1).
  - Follow-up on ADR-012: state the `Settings` scope in the ADR text, not only in the spec.
- **Receipt details can change** (a shop moves, a typo in the matricule). A lock would be wrong.
  - A change inserts a new profile version and its `Settings` audit entry in one transaction, with the old and new values (ADR-012 §6).
  - **It takes effect from the next session** and is never retroactive.
  - A Manager who needs it now closes a Z and opens a new session (ADR-011 §1 allows this).
- **The tax regime** follows the same mechanism: a new version, audited, used **from the next session, which can only open after a Z**. It is never retroactive.
- **"From the next session" can be delayed** by a session left open for days. That case is the Sprint 6 open point on sessions left open from a past business day (ADR-011 §1); whatever Sprint 6 decides bounds this delay.
  - The settings screen says so: « S'applique à partir de la prochaine session. La session en cours a été ouverte le {date}. »
- **Every ticket records the receipt details and the regime it was issued under:**
  - **`StoreFiscalProfile`**: insert-only rows, protected by the ADR-009 §3 triggers like any fiscal table. Each row holds `Version` (gap-free per store), the receipt fields, `TaxRegime`, `CreatedAtUtc` and `CreatedById`.
  - **`SessionOpened.FiscalProfileId`** (not null) is written when the session opens: the latest version at that moment. The `SessionOpened` insert checks that its mandatory fields are complete, in the same transaction as the one-open-session guard.
  - Tickets, refunds and the Z reach the profile through `SessionId`. **A reprint of a ticket or a Z prints its session's profile.**
  - **Why this option** (options 2–4 above):
    - *Append-only:* nothing is ever updated; a change is a new row. This matches ADR-005 and ADR-011.
    - *One reference serves three record types:* sale, refund and Z. The "from the next session" rule is a property of the data, not a check someone can forget.
    - *Reprint:* one join, ticket → session → profile.
    - *Sync:* `SessionOpened` already syncs with its tickets. Profile versions sync as their own records, deduped by Id (ADR-005).
    - *Storage:* negligible either way, so it decided nothing.
  - **The cost against a copy:** a synced ticket is not self-contained; the server needs the profile rows too. Accepted, because the server needs `SessionOpened` already.
- 🅰️ **A10: a refund across a regime change prints under the current profile.** A refund made today is a new ticket, issued now, so it uses today's session profile. VAT lines are stored either way. Asked in Q21.
- **Backup and restore:** profile rows live in the same database as the tickets, so a restore stays consistent. Restoring an older backup can lose profile versions created after it. That is the same gap as ADR-011's restore guard, and it is fixed with it.

### 6. Business rules and tests
**Business rules to add on acceptance** (follow-up 9; BR-012 and BR-013 are reserved for this ADR in [[Business Rules]] since 2026-12-06):
| ID | Rule |
|---|---|
| BR-012 | A receipt's mandatory fields (A8) must be filled; no session opens without them. |
| BR-013 | Each session records the store fiscal profile (receipt details, tax regime) in force when it opens. Tickets and the Z use it; a change applies from the next session and is never retroactive. |

**Tests:**
| Behaviour | Test |
|---|---|
| No session until the mandatory fields are filled (A8) | `BR012_A8_Session_refused_until_mandatory_receipt_fields_set` |
| Details change applies from the next session only | `BR013_Receipt_details_change_applies_from_next_session` |
| Regime change applies only after a Z | `BR013_Regime_change_applies_to_session_after_Z` |
| Not registered: VAT lines stored, breakdown not printed | `BR013_Not_registered_receipt_hides_VAT_but_lines_stored` |
| Reprint shows the original's details and regime | `BR013_Reprint_uses_profile_of_ticket_session` |
| A refund across a regime change prints under the current profile (A10) | `BR013_A10_Refund_after_regime_change_uses_current_profile` |
| First-run setup can't finish without a regime choice | `ADR013_First_run_requires_explicit_regime` |
| Profile rows reject `UPDATE` and `DELETE`, after all migrations | `ADR013_StoreFiscalProfile_append_only_after_all_migrations` (with Team review #7) |
| Rate resolved at commit; switches on its date with no release (`TimeProvider`) | `BR007_VatRate_resolved_at_finalisation_local_date` |
| A cart paid after midnight on a change date uses the new rate | `BR007_Cart_started_before_change_paid_after_uses_new_rate` |
| A VAT code with no rate in force at add time is refused: a missing code, and a code with only a future-dated rate | `BR007_Line_with_unknown_vat_code_refused_at_add` |
| A refund after a rate change reverses VAT at the original line's rate | `BR007_Refund_after_rate_change_keeps_original_rate` |
| The seed inserts rows with `ValidFrom` 2023-01-01, tagged "seed vX, unverified (Q11)", only for a code with no row yet | `ADR013_VatRate_seed_is_only_guardrail_exception` |
| A release that adds a code seeds it on an existing till; codes that have rows are untouched | `ADR013_VatRate_seed_inserts_new_release_code_on_existing_till` |
| A rate entry or a product with a code outside the shipped set is refused | `ADR013_VatRate_unknown_code_refused` |
| A rate entry for `EXEMPT` is refused (fixed at 0 bp) | `ADR013_VatRate_exempt_rate_fixed_at_zero` |
| A 0 bp rate entry on a taxed code is refused (proposed) | `ADR013_VatRate_zero_rate_on_taxed_code_refused` |
| A product keeps a code hidden by a release and is sold with it; a hidden code is never offered on creation or change (product owner, 2026-12-06) | `PROD001_Hidden_vat_code_kept_but_not_offered` |
| A code whose earliest `ValidFrom` is after today is not offered for products; it is offered from that date (proposed, `TimeProvider`) | `ADR013_VatCode_offered_only_once_rate_in_force` |
| A product can't be saved without an explicit VAT code; none is pre-filled (one domain test for both IDs; the same name in [[Products & Inventory]] PROD-001) | `PROD001_ADR013_Product_requires_explicit_vat_code` |
| Same code and date: the later row wins | `ADR013_VatRate_same_code_and_date_later_row_wins` |
| A past or same-day `ValidFrom` is refused | `ADR013_VatRate_past_or_today_ValidFrom_refused` |
| A rate without a law reference is refused | `ADR013_VatRate_law_reference_required` |
| A rate insert writes its audit entry in the same transaction | `ADR013_VatRate_insert_audited` |
| Session across a rate change: one Z line per snapshot code and rate | `ADR010_Z_session_across_rate_change_one_line_per_code_and_rate` |
| A Cashier can't change fiscal settings | covered by the `Settings` row of `RolePermissions` (USER-026) |
| VAT method is not configurable | `BR007_A1_A3_…` (existing); no settings path reaches `VatExtraction` |

## Consequences
- ✅ No setting can silently change how VAT, rounding, numbering or the Z are computed.
- ✅ A rate change from a Finance Law reaches an offline till on its date.
- ✅ Reprints of tickets and Zs match the originals; changes are audited and never retroactive.
- ✅ The accountant's answers to Q5, Q14, Q15 and Q19 each change one place: the mandatory-field list, `VatExtraction`, or the regime's printing rules.
- ⚠️ A typo fix in the receipt details waits for the next session, unless the Manager closes a Z.
- ⚠️ After a release that adds a mandatory field, the next session can't open until a Manager fills it. The release notes must say so.
- ⚠️ **The Data Model must change before Sprint 1 builds `SessionOpened` and `Ticket`** (Sprint 1 writes tickets with a `SessionId`). So this ADR must be decided before Sprint 1.

### Follow-ups (other owners; not edited here)
1. **[[Data Model]]:** add the `StoreFiscalProfile` table (insert-only, triggers, in the append-only list). Remove Name, Address, Phone and TaxId from `Store`, which keeps Id and Code. Add `STORE_FISCAL_PROFILE ||--o{ SESSION_OPENED` to the diagram.
2. **[[Data Model]]:** add `SessionOpened.FiscalProfileId` (not null).
3. **[[Data Model]]:** `VatRate` gets `Seq` (insert sequence), `CreatedAtUtc`, `CreatedById` and **`LawReference`** (text, required), and moves from "insert-only by convention" to the trigger-protected append-only list.
4. **[[Data Model]] `StoreSettings`:**
   - drop the "VAT-registered flag waits" line (the regime now lives in the profile) and close Open point 2;
   - **the ticket stamp field stays as today** (off by default) until Q6 is answered (C5). Then it becomes an on/off opt-in, and the amount moves to dated data like `VatRate`;
   - cash rounding: removed from `StoreSettings` under [[ADR-014 Cash rounding]] (its Changes, item 5); it stays only if ADR-014 is rejected (§2). *(Amended 2026-12-06: it read "the cash-rounding step stays as today until Q16 is answered".)*
5. **[[Data Model]] `TillSettings`:** replace "paper width" with the printer-profile fields from the Sprint 2 spec.
6. **[[Sale finalisation]]:**
   - diagram, step "add line with snapshot": snapshot only the VAT **code** at add time;
   - diagram, step "TTC per VAT code": the cart's per-code totals are a preview only;
   - at commit, `TicketFinalisation` resolves the bp of **sale lines** and computes the stored per-code totals;
   - "Failure cases", missing VAT rate: a VAT code with no rate in force is refused at add time (done 2026-12-06);
   - **[[Refund]]:** refund lines copy the original line's bp (ADR-011 §4) and are never re-resolved.
7. **[[ADR-010 Money VAT rounding and Z report]] §8, narrow dated note:** the stamp amount stays a free value in `StoreSettings` until Q6 is answered (ADR-013 C5). It then becomes dated data (ADR-013 §1), and only the opt-in stays per shop. This matches follow-up 4.
8. **[[ADR-012 Users roles and permissions]]:** state the `Settings` scope (store, VAT rates, receipt details, regime, device, backup) in the ADR text.
9. **[[Business Rules]]:** on acceptance, write the text of the reserved BR-012 and BR-013 rows (§6).
10. **[[UI-UX Principles]]:** add a Shop settings screen (Sprint 3) and a first-run setup screen (ux-designer and product-analyst). The rate entry on the Shop settings screen carries the §4 guardrails:
    - Manager only;
    - future effective date only;
    - insert-only, with no edit of existing rows;
    - law reference required;
    - audited;
    - a confirmation showing the code, the old rate, the new rate and « prend effet le {date} à 00:00 » before saving.
11. **[[Questions for the accountant]]** (compliance-researcher):
    - extend **Q19**: « … doit-il imprimer un ticket sans détail de TVA, et avec quelle mention (par exemple « TVA non applicable ») ? »;
    - add **Q20**: « Le passage de non assujetti à assujetti à la TVA (ou l'inverse) prend effet à quelle date, et faut-il le signaler sur les tickets ou le rapport Z ? »;
    - add **Q21**: « Un retour d'un ticket émis avant un changement d'assujettissement à la TVA doit-il reprendre la TVA du ticket d'origine, ou suivre le régime en vigueur au moment du retour ? » (A10).
12. **[[Feature Backlog]]:** the items named in the compromises below.
13. **Product editing** (product-analyst, ux-designer; added 2026-12-06): the VAT code is a required field with no pre-filled value, offering only the shipped codes that are neither hidden by the release nor without a rate in force (§4, "Rules of the set" and "No default code"); each code shows its FR + EN label with today's rate. A product whose code is hidden keeps it until a user picks another; the hidden code is never offered again (product owner, 2026-12-06; `PROD001_Hidden_vat_code_kept_but_not_offered`).
14. **Installer and update ADR** (architect, before the first install on another PC; added 2026-12-06): refuse a rollback to a release whose VAT code set lacks a code present in the `VatRate` table (§4, "Rules of the set"). It states the cost: once a release that adds a code has run on a till, a faulty release there is fixed only by a newer release.
15. **Pilot gate** (lead: [[Roadmap]] or the pilot checklist; compliance-researcher: [[Questions for the accountant]] priorities): Q11 answered before the first real sale, next to Q16 (§4, seed). **Every till used before the gate starts the pilot from an empty database**, so test tickets, Z numbers and perpetual totals don't carry into the pilot.
16. **No register field** (added 2026-12-08, §2a note; lead routes): remove the register field and the « RC : {0} » line from [[Receipts & Printing]] (RCPT-010 and the mentions table), [[Shop sign-up checklist]] row 6 and [[Cash Register & Shifts]] (product-analyst); `Receipt.Header.TradeRegister` and the « RC » line from [[Receipt]], the register field and `Setup.Shop.TradeRegister` from [[Login]] step 3 (ux-designer); « RC and phone are optional » in [[Business Rules]] BR-012 (lead or compliance-researcher). Keep Q5d (i) and (ii) before the pilot ([[Questions for the accountant]], already so for option (b)).

## Compromises (each with its real fix)
| # | Compromise | Why accepted now | Real fix → Feature Backlog (lead to add) | Trigger |
|---|---|---|---|---|
| C1 | **A law change other than a dated value needs a release:** mandatory fields, VAT method. A till that is never updated keeps the old rule. | Rules of law in code are tested and identical for every shop | The installer and update ADR (Team review #11, #12), with an update check visible to the Manager | Before the first install on another PC (already planned) |
| C2 | **Profile versions are till-owned in the MVP.** ADR-005 (Decision, "Catalogue & prices" row) makes store settings server-owned in multi-store. | No server in the MVP; the till plays the server (ADR-005, Rules that follow, "Single shop with no server") | **"Store fiscal profile ownership in multi-store":** the server creates versions; the till's existing versions are uploaded once | The sync phase starts |
| C3 | **The receipt language stays a mutable setting.** A reprint after a language change has the same figures, in the other language. | Language is not a fiscal fact; versioning it adds rows for nothing | Move the language into the profile | The accountant or a shop says a reprint must match the language |
| C4 | **No back-dated or same-day rates.** A Finance Law published after its effective date (e.g. after 1 January) leaves the tickets of the gap at the old rate, and they can't be changed (append-only). A law learned **on** its effective day, or a wrong row found on that day, can't take effect or be fixed until the next day. | Rewriting or re-reporting past tickets is an accounting decision we can't make alone. A same-day row would claim a rate for tickets already sold that day at the old rate. | **"Back-dated VAT rate report":** the Manager enters the law's real date; a report lists, for the gap, the VAT difference per rate for the accountant, without touching any ticket | A Finance Law changes a rate after its effective date, or the accountant asks how to handle it |
| C5 | **The ticket stamp amount stays a free value in `StoreSettings`** (off by default) until Q6 is answered. This goes against §1, which makes legal amounts dated data. | Its amount, scope and printing are unknown (Q6); designing a dated table for an unknown rule would guess its shape | **"Ticket stamp as dated data":** an on/off opt-in per shop, with the amount in dated rows (`ValidFrom`, `LawReference`) and the same guardrails as `VatRate` | Q6 is answered |
| C6 | **No register line on the receipt** (added 2026-12-08, §2a note). If the accountant says a ticket needs one, every ticket printed before the release that adds it lacks the line and can't be corrected (append-only). | Nothing we read asks for it on a ticket, and an « RC » field invited an obsolete number; Q5d (i) and (ii) are asked before the pilot, so no real ticket should exist when the answer arrives | **"Register number on the receipt":** a nullable `StoreFiscalProfile` column, the setting and setup field, the receipt line and its FR + EN labels, with the label and format the accountant gives | The accountant answers Q5d (i) or (ii) that a ticket needs a separate register line |

## Conflicts and notes on other notes
- **[[ADR-010 Money VAT rounding and Z report]] §8 (accepted):** "a configurable fixed amount per ticket" for the stamp. Under §1 the amount is dated data, not a free setting. Narrow dated note: follow-up 7.
- **[[Data Model]] `Store` and `StoreSettings`:** `Store` holds the receipt fields as mutable columns, and the regime "waits" on `StoreSettings`. This conflicts with §5. Fix: follow-ups 1–4.
- **[[Data Model]] "Append-only or mutable":** `VatRate` is "insert-only by convention". §4 proposes trigger protection (follow-up 3).
- **[[Sale finalisation]], diagram steps "add line with snapshot" and "TTC per VAT code":** they snapshot the bp at add time and compute VAT on the cart. §4 resolves the bp at commit (follow-up 6).
- **[[ADR-008 Hardware abstraction]] §5:** consistent. The printer profile is a till device setting, as its row in ADR-005 says.
- **[[UI-UX Principles]] screen inventory:** no Shop settings screen and no first-run setup screen (§4 gap).

## Status
**Accepted 2026-12-07 by the product owner** ("yes to all", from [[Acceptance 2026-12-07 - ADR-013 and ADR-014]], items 13.1–13.6), after the overnight wait and the reviewer's recheck. Every rule written as proposed below, including §4 "Rules of the set", is accepted as written. Label wording and the receipt's VAT grouping were decided separately (V.1, V.2, 2026-12-06; [[Receipts & Printing]] RCPT-040).

History: proposed (2026-12-05; revised the same day after the review). Direction chosen by the product owner, relayed by the lead. A fiscal ADR: accept after the overnight wait and a review (Team review decision 3), and before Sprint 1.
*Revised 2026-12-06:* §4 refund bullet and rate-change edge case now name `VatCode` with the rate (product owner decision, [[Data Model]] v3). §4 fixed VAT code set added 2026-12-06 (product owner decision); the overnight wait restarts for §4 (earliest acceptance 2026-12-07).
*Revised 2026-12-06, after the review (architect):*
- §4 code set: `ZERO` dropped, because the VAT Code has no 0 % rate (art. 7, [[Legal & Fiscal Compliance]] R3).
- §4 "Rules of the set" added: no code removed by a release, `EXEMPT` fixed at 0 bp, unknown codes refused. **New proposed text; the product owner validates it at acceptance.**
- §4 "No default code": product owner decision, 2026-12-06.
- §4 seed: per code, only when the code has no row (was: only into an empty table); its rates read as of 1/1/2023 (was: not read).
- §6 tests: four added (seed of a new code, unknown code, `EXEMPT` fixed, no default code); the Z test renamed to `ADR010_…` (BR-010 is the Z sequence and totals, not its VAT lines).
- Cross-note references now cite sections, not line numbers.
All §4 changes fall under the restarted overnight wait above.
*Revised 2026-12-06, after the second review (architect):*
- **Decided with or after [[ADR-014 Cash rounding]].** §2 "Unchanged" and follow-up 4 (the cash-rounding opt-in in `StoreSettings`) are amended to match ADR-014 first: cash rounding is code; if ADR-014 is rejected, the opt-in stays (§2).
- §4 "Rules of the set": a rollback below the release that introduced a code is blocked; the installer ADR checks it (follow-up 14). **New proposed text; the product owner validates it at acceptance, with the other rules of the set.**
- §4 "Rules of the set", from [[Receipts & Printing]] RCPT-040 (v0.4, product analyst): each code has a label and a short tag in the FR + EN resource files (the tag prints only when two rows of one ticket or one Z share a bp); the codes have a fixed display order, `STD`, `R13`, `R7`, `EXEMPT`, which sorts VAT rows sharing a rate on the receipt and the Z. **Both new proposed text, validated at acceptance.**
- §4 seed: `ValidFrom` = 2023-01-01, the date the rates were read as of.
- **§4 seed, pilot gate: Q11 (LF 2024–2026 rate changes) is answered before the first real sale, like Q16** (product owner decision, 2026-12-06; follow-up 15). Reason: tickets sold at a wrong seed rate can't be corrected (append-only); the rate itself is corrected for future sales by a dated row (C4).
- §6: BR-012 and BR-013 are reserved in [[Business Rules]]; the test for a product without a VAT code is `PROD001_ADR013_Product_requires_explicit_vat_code`, shared with PROD-001; the seed test names its `ValidFrom`.
- Follow-ups 9 (reserved rows), 14 (rollback check) and 15 (pilot gate) added or reworded.
- References to [[Users & Roles]], [[MVP Scope]], [[Hardware market options (Tunisia)]] and ADR-005 now cite sections.
These changes restart nothing beyond the §4 overnight wait above (earliest acceptance 2026-12-07); the reviewer checks them before acceptance.
*Revised 2026-12-06, after the final review (architect):*
- §2: cash rounding has its own paragraph, out of "Unchanged"; the "if ADR-014 is rejected" clause names the conflict with §1 (like C5) and the compromise row it would need.
- §4 pilot gate reworded: what can't be corrected is the tickets sold at a wrong seed rate (append-only), not the rate, which a dated row corrects for future sales (C4). The empty-database start is allowed only because no real sale exists before the gate; after one, a database is never reset (ADR-005). Status reason and follow-up 15 aligned; follow-up 15 adds that every till used before the gate starts the pilot from an empty database.
- §4 "Rules of the set":
  - **"A hidden code stays on its products": product owner decision, 2026-12-06** (decision H), with `PROD001_Hidden_vat_code_kept_but_not_offered`; follow-up 13 aligned.
  - **"A code is offered for products only once it has a rate in force": new proposed text, the product owner validates it at acceptance**; test `ADR013_VatCode_offered_only_once_rate_in_force`.
  - *Reviewer recheck:* §4, the add-time check is now "no rate in force" (was: "code doesn't exist", which let a code with only a future-dated rate into the cart and failed at payment); m5's reason points to it; follow-up 6 aligned (done in [[Sale finalisation]], "Failure cases"); `BR007_Line_with_unknown_vat_code_refused_at_add` also covers a code with only a future-dated rate.
  - **"A taxed code never gets 0 bp": new proposed text, the product owner validates it at acceptance**; test `ADR013_VatRate_zero_rate_on_taxed_code_refused`.
  - Label: where it shows (product picker with today's rate, PROD-001; receipt and Z rows per RCPT-040); the tag rule covers one ticket or one Z.
  - Rollback rule: its cost is named (a faulty release after one that added a code is fixed only by a newer release); follow-up 14 states it too.
*Revised 2026-12-06 (architect):* §4 "Rules of the set": only taxed codes have a short tag ("each code has a label and a short tag" → each code has a label, each taxed code also a short tag). `EXEMPT` keeps its label; its tag could never print, since it is the only 0 bp code and the tag prints only when two rows share a bp. The second-review line above keeps its original wording as history.
*Revised 2026-12-08 (architect), recording a product-owner decision taken after the overnight wait and the reviewer's second opinion:* no register field (RC/RNE option (b)). §2a and A8 amended by strikes and a dated note; option 2's field list struck; compromise C6 and follow-up 16 added. Status unchanged (accepted).
*2026-12-20:* **the §4 PROD-022 note of 2026-12-07 is accepted by the product owner**, so Products decision 7 (b) holds: PROD-022 ships with the first PR that hides a VAT code.
**Depends on ADR-011 (session model) and ADR-012 (`Settings` action), both accepted 2026-12-06. Revisit if the ADR-011 session model changes.**
