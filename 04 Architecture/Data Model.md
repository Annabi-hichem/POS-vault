---
status: draft
version: 3
updated: 2026-12-06
---
# Data Model (second draft, MVP)

> Aligned with [[ADR-005 Data ownership and sync]], [[ADR-009 Local database and backup]], [[ADR-010 Money VAT rounding and Z report]], [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (accepted 2026-12-06) and [[ADR-012 Users roles and permissions]] (accepted 2026-12-06). Replaces the first draft (Team review #16).
> Scope: the MVP till, one shop, one till, no server ([[Architecture Overview]]). Flows that write these tables: [[Sale finalisation]], [[Refund]].
> *Change 2026-12-06 (v3), product owner decision ("item 4"):* the **VAT code** is stored next to the rate on `TicketLine`, `TicketVatLine` and `ZReportVatLine`, so two codes with the same rate (exempt `EXEMPT` and a true 0 %) never merge. Why now: the exempt Z line promised under `VatRate` (Team review #28) can't be built from `RateBp` alone, and these rows are append-only (ADR-005, ADR-009 §3), so adding the column later would mean migrating fiscal history that can't change. Exempt is a legal category a grocery sells ([[Legal & Fiscal Compliance]] l.101); the 2026-12-06 research round finds that an exempt sale is not a 0 % sale and that retail food sales are largely exempt (being verified by the compliance researcher). Whether a true 0 % also exists is accountant Q5c; the column is right either way. Dated notes: [[ADR-010 Money VAT rounding and Z report]] §5 and §9, [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4. Tests: "VAT code tests" under `VatRate`.

## Conventions
| Topic | Rule | Why |
|---|---|---|
| Ids | GUID v7 (`Guid.CreateVersion7()`), created where the record is created, stored as `TEXT`, `ValueGeneratedNever()` | BR-005; Team review #9 |
| Ordering | **Never sort by Id.** GUID v7 is not strictly ordered inside one millisecond. Sort by `Seq` (tickets, Z, audit) or by time + Id for display | Team review #9 |
| Money | `long` millimes (`INTEGER`), signed | BR-003; ADR-010 §1 |
| Quantities | `long`: units for unit items, **grams** for weighed items | BR-006 |
| VAT rates | `int` basis points (19 % = 1900). Every stored VAT figure (line, ticket VAT line, Z VAT line) also carries its **VAT code** (`STD`, `EXEMPT`…), because two codes can share a rate | ADR-010 §1; product owner, 2026-12-06 |
| Times | UTC `DateTime` (`...AtUtc`); business date as `DateOnly` | The SQLite provider can't order `DateTimeOffset` (Team review #9) |
| Enums | Stored as text (`Sale`, `Refund`, `Cash`…) | Readable in a DB viewer; reordering an enum can't silently change history |
| **Refund sign** | A refund line **mirrors its original line, negated**: `Quantity` and every amount (`GrossAmount`, `LineDiscount`, `TicketDiscountShare`, `NetAmount`) flipped; `UnitPrice`, `VatCode` and `VatRateBp` unchanged. Refund tickets' totals, VAT lines and payments are negative, with `Kind = Refund`. **The Z report and the two perpetual totals hold refunds as positive numbers** | Product owner, 2026-12-03 (ADR-011 §4). `SUM` over a session's tickets gives the net, so a forgotten filter can't count a refund as a sale |
| Kind and sign | SQLite **CHECK constraints** tie each kind to its sign (Ticket, CashMovement, StockMovement; see the entities). Created by EF Core (`HasCheckConstraint`) in the same migration as the table's append-only triggers | D1 review m8; a bug can't store a refund with a positive total |
| Store and till | Every till-owned record carries `TillId`; the store follows from the till | ADR-002 l.20 |
| Users on records | Every fiscal record carries the **user who did it**; where a Manager override can apply, also **`ApprovedById`** (nullable). Child rows (lines, VAT lines, payments) inherit the user from their parent; a line has its own `ApprovedById` for line-level overrides | ADR-012 §7 |

## Append-only or mutable
| Append-only (SQLite triggers reject `UPDATE` and `DELETE`, ADR-009 §3) | Mutable (catalogue, users, settings; changes are audited, ADR-012) |
|---|---|
| SessionOpened, ZReport, ZReportVatLine, ZReportPaymentLine, Ticket, TicketLine, TicketVatLine, Payment, CashMovement, StockMovement, GoodsReceipt, GoodsReceiptLine, AuditLog | Store, Till, User, PinLockout, Product, Barcode, VatRate (insert-only by convention), StoreSettings, TillSettings |

New in the append-only list compared with ADR-009 §3: the VAT and payment lines of tickets and Z reports (parts of an append-only parent) and goods receipts (their lines produce stock movements; a wrong receipt is corrected by an adjustment, not an edit). Same rule, more tables; no exception added. Recorded by a dated note on ADR-009 §3.

## Diagram
```mermaid
erDiagram
  STORE ||--o{ TILL : has
  STORE ||--|| STORE_SETTINGS : configured_by
  TILL ||--|| TILL_SETTINGS : configured_by
  TILL ||--o{ SESSION_OPENED : opens
  SESSION_OPENED ||--o| Z_REPORT : closed_by
  Z_REPORT ||--o{ Z_REPORT_VAT_LINE : per_code_and_rate
  Z_REPORT ||--o{ Z_REPORT_PAYMENT_LINE : per_method
  SESSION_OPENED ||--o{ TICKET : contains
  SESSION_OPENED ||--o{ CASH_MOVEMENT : contains
  TICKET ||--|{ TICKET_LINE : has
  TICKET ||--|{ TICKET_VAT_LINE : per_vat_code
  TICKET ||--|{ PAYMENT : paid_by
  TICKET |o--o{ TICKET : "refund of (OriginalTicketId)"
  TICKET_LINE |o--o| TICKET_LINE : "refunded by (OriginalLineId, unique)"
  PRODUCT ||--o{ BARCODE : identified_by
  VAT_RATE ||--o{ PRODUCT : "rate by VatCode, dated"
  PRODUCT ||--o{ TICKET_LINE : "sold as (snapshot)"
  PRODUCT ||--o{ STOCK_MOVEMENT : moves
  TICKET_LINE ||--o| STOCK_MOVEMENT : "sale or refund"
  GOODS_RECEIPT ||--|{ GOODS_RECEIPT_LINE : has
  GOODS_RECEIPT_LINE ||--|| STOCK_MOVEMENT : receipt
  APP_USER ||--o{ TICKET : "cashier or approver"
  APP_USER ||--o{ SESSION_OPENED : opened_by
  APP_USER ||--o{ AUDIT_LOG : "actor or approver"
  APP_USER ||--o| PIN_LOCKOUT : "lockout state"
  TILL ||--o{ AUDIT_LOG : writes

  TICKET {
    guid Id PK "= cart Id"
    guid TillId FK
    guid SessionId FK
    long Seq "gap-free per till, UK with TillId"
    string Number "S01-T01-00000042, UK"
    string Kind "Sale or Refund"
    guid OriginalTicketId FK "refunds only"
    guid CashierId FK "user logged in at payment"
    guid ApprovedById FK "nullable"
    long Total "millimes, signed"
  }
  TICKET_LINE {
    guid Id PK
    guid TicketId FK
    guid ProductId FK
    guid OriginalLineId FK "refunds only, UK"
    string ProductName "snapshot"
    string VatCode "snapshot"
    int VatRateBp "snapshot"
    long Quantity "units or grams, negative on a refund"
    long NetAmount "after discount and share, negative on a refund"
  }
  AUDIT_LOG {
    guid Id PK
    guid TillId FK
    long Seq "gap-free per till"
    string Action
    guid ActorUserId FK "nullable"
    guid ApprovedById FK "nullable"
    string Details "JSON"
  }
```

## Entities

### Shop and till
**Store** (mutable; owned by the till in the MVP, by the server later, ADR-005)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Code | text | `S01`; printed in ticket numbers; set at first-run setup, then not editable |
| Name, Address, Phone | text | receipt header |
| TaxId | text | *matricule fiscal*; receipt mentions still unknown (accountant Q5) |

**Till** (mutable)
| Field | Type | Notes |
|---|---|---|
| Id | guid | also in `till.json`; startup refuses a DB whose till Id differs. **Exception:** restoring a backup onto a new PC at first-run setup writes `till.json` from the backup's `Till` and `Store` rows, so there is nothing to compare (open point, designed with restore in Sprint 8, ADR-012 §8) |
| StoreId | guid | |
| Code | text | `T01`; set at setup, then not editable |
| Name | text | |

**StoreSettings** (one row per store, mutable, audited): receipt language, cash rounding step (off by default), ticket stamp amount (off by default), `ScaleLabelFormat` list (prefix, code digits, value digits, value type weight/price). VAT-registered flag waits for the accountant (Q19).
**TillSettings** (one row per till, mutable, audited): printer (type, transport, port/IP, paper width), scanner mode, checkout scale (port, protocol), second backup location.

*Not in the database:* `till.json` in `%LocalAppData%\PosData\` holds what's needed before the DB opens: TillId, store and till codes, data path ([[Architecture Overview]]; Team review #8). If the recovery-code recommendation in ADR-012 §8 is adopted, its hash lives there too.

### Users
**User** (mutable; never deleted, only deactivated, USER-005)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| DisplayName | text | unique among active users (USER-004) |
| Role | text | `Cashier` or `Manager` (ADR-012 §1) |
| PinHash | text | `pbkdf2-sha512$<iterations>$<salt>$<hash>` (ADR-012 §4) |
| MustChangePin | bool | set when a Manager sets or resets the PIN (USER-013) |
| IsActive | bool | |
| CreatedAtUtc | datetime | |

**PinLockout** (till-owned, mutable, not fiscal; ADR-012 §5): UserId (key), FailedCount, LockedUntilUtc. Kept apart from `User` because a lockout is per-till state and is never synced, while `User` rows will sync in the multi-store phase (ADR-005). The write that sets `LockedUntilUtc` also sets `FailedCount` to 0, so the count starts again when the lock ends.

### Register session and Z
**SessionOpened** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| BusinessDate | date | **no unique index on (TillId, BusinessDate)**: a new session may open after a Z on the same day (product owner, 2026-12-03, ADR-011 §1) |
| OpenedAtUtc | datetime | |
| OpenedById | guid | user. No `ApprovedById`: `OpenSession` is yes for every role, so no override can apply |
| OpeningFloat | long | millimes |

"At most one open session per till" (a `SessionOpened` with no `ZReport`) is checked by the domain inside the write transaction that inserts the new session. The same lookup ("a `SessionOpened` with no Z for this till") gives the session a ticket belongs to, read inside the finalisation transaction. What happens to a session left open from a past business day is open, decided at Sprint 6.

**ZReport** (append-only; written in one transaction with its lines)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| SessionId | guid | unique: one Z per session |
| Seq | long | per-till Z sequence (BR-010), unique with TillId |
| ClosedAtUtc | datetime | |
| ClosedById | guid | No `ApprovedById`: `ZReport` is yes for every role. Added only if the Sprint 6 decision on a cashier closing the Z makes it override |
| FirstTicketSeq, LastTicketSeq | long? | null for a Z with no ticket (allowed, ADR-011 §1) |
| SaleCount, RefundCount | int | |
| GrossSales, Discounts, Refunds, NetSales | long | TTC; Refunds stored as a positive amount on the Z |
| CashIn, CashOut, CashExpected, CashCounted, CashDifference | long | blind count (Team review #56) |
| **SalesGrandTotal**, **RefundsGrandTotal** | long | **perpetual, never decreasing** (ADR-011 §3): previous Z's value + this session's sales (resp. refunds). Net = difference, shown on the Z |

**ZReportVatLine**: ZReportId, VatCode, RateBp, Ttc, Vat, Ht. **One row per (VatCode, RateBp) found in the session's `TicketVatLine` rows, each the sum of those rows, never recomputed** (ADR-010 §5). Unique on `(ZReportId, VatCode, RateBp)`. The exempt sales are the `EXEMPT` row.
- **Why `RateBp` is in the key:** one code can carry two rates in one session, and they must stay two lines.
  - A refund copies its original line's rate (ADR-011 §4). Refunding a ticket sold before a rate change puts the old rate into a session that sells at the new one. This happens on any day after a change, not only on the night of it.
  - A session open across the effective date holds tickets at both rates (ADR-013 §4, edge case).
  - One merged line would have a `Vat` that matches no single rate: the accountant couldn't check it, and the Z would hide which rate was charged.
- A row can be negative: a (code, rate) pair that has only refunds in the session (e.g. the old rate after a change). It is the net VAT at that rate for the session, consistent with the refund sign rule.

**ZReportPaymentLine**: ZReportId, Method, Amount.
Other Z content (voids, discounts and overrides per user, stamp) is decided in the Cash Register spec (Sprint 6); additive columns or lines.

**CashMovement** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TillId, SessionId | guid | |
| Kind | text | `In` or `Out` |
| Amount | long | positive in, negative out. CHECK `(Kind = 'In' AND Amount > 0) OR (Kind = 'Out' AND Amount < 0)` |
| Reason | text | free text |
| UserId, ApprovedById | guid, guid? | `CashInOut` is override for a Cashier |
| AtUtc | datetime | |

### Tickets
**Ticket** (append-only; written only by `TicketFinalisation`)
| Field | Type | Notes |
|---|---|---|
| Id | guid | = the cart Id, so a second `Finalise` of the same cart can't write a second ticket |
| TillId | guid | |
| SessionId | guid | the open session at payment; a refund counts where it is made (ADR-011 §1) |
| Seq | long | gap-free per till, sales and refunds together; unique `(TillId, Seq)` (ADR-011 §2) |
| Number | text | `{Store}-{Till}-{Seq:D8}`, stored as printed; unique |
| Kind | text | `Sale` or `Refund` |
| OriginalTicketId | guid? | refunds only |
| CashierId | guid | user logged in at payment (USER-016) |
| ApprovedById | guid? | Manager who approved a ticket discount (sale) or the refund; copied from the stored `Authorization` (ADR-012 §2) |
| CreatedAtUtc | datetime | commit time |
| GrossTotal | long | sum of line gross amounts |
| DiscountTotal | long | line discounts + ticket discount |
| TicketDiscount | long | the ticket-level discount before spreading (BR-009); on a refund, the sum of its lines' negated shares |
| Total | long | TTC to pay; `GrossTotal − DiscountTotal`. Negative for a refund |

CHECK on Ticket: `(Kind = 'Sale' AND OriginalTicketId IS NULL AND Total >= 0) OR (Kind = 'Refund' AND OriginalTicketId IS NOT NULL AND Total <= 0)`. Zero is allowed on both sides (a fully discounted sale, a refund of a zero line). The line signs can't be a CHECK (they depend on the parent's `Kind`); a domain test per kind covers them.

**TicketLine** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TicketId | guid | |
| LineNo | int | display order |
| ProductId | guid | |
| OriginalLineId | guid? | refunds only; **unique** (each line refunded at most once, ADR-011 §4) |
| ProductName | text | snapshot (ADR-005) |
| ScannedCode | text? | barcode or full scale label as read |
| SoldBy | text | `Unit` or `Weight` |
| UnitPrice | long | snapshot: per unit, or per kg. Positive, also on a refund line |
| Quantity | long | units, or grams. **Negative on a refund line** (the original's, negated) |
| WeightSource | text? | `Scale`, `Label`, `Manual` (weighed lines only) |
| VatCode | text | snapshot of the product's `VatCode` at sale time (`STD`, `EXEMPT`…); groups the line into its `TicketVatLine` |
| VatRateBp | int | snapshot: the rate of `VatCode` (resolved at commit under ADR-013 §4, proposed) |
| GrossAmount | long | ADR-010 §3 (label price for embedded-price labels) |
| LineDiscount | long | |
| TicketDiscountShare | long | BR-009 share; **needed by refunds** |
| NetAmount | long | Gross − LineDiscount − Share |
| ApprovedById | guid? | Manager who approved a line discount or manual weight, copied from the stored `Authorization`; each approval also has its audit entry, written when it happened |

On a refund line, `Quantity`, `GrossAmount`, `LineDiscount`, `TicketDiscountShare` and `NetAmount` are the original line's values negated (ADR-011 §4); the identity `NetAmount = Gross − LineDiscount − Share` still holds. `VatCode` and `VatRateBp` are copied from the original line, never re-resolved.

**TicketVatLine** (append-only): Id, TicketId, VatCode, RateBp, Ttc, Vat, Ht. One row per VAT code on the ticket, computed once at finalisation (BR-007) and printed. Stored rather than recomputed so a later fix to the VAT function can never change a printed ticket's figures.
- **Unique on `(TicketId, VatCode)`.** A ticket has one rate per code: a sale resolves every line's rate at one commit date (ADR-013 §4), and a refund copies the lines of one original ticket, which had one rate per code (ADR-011 §4). `RateBp` = the `VatRateBp` of every line with that code.
- `TicketFinalisation` refuses a ticket whose lines carry two rates for one code (a bug, not a business case); the unique index is the backstop.
- **Depends on the rate being resolved at commit** (ADR-013 §4, proposed). With the add-time snapshot still drawn in [[Sale finalisation]], a cart open across a rate-change midnight would hit this refusal; ADR-013's commit-time resolution removes the case.

**Payment** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TicketId | guid | |
| Method | text | `Cash`, `Card`, `CashRounding` (ADR-010 §8) |
| Amount | long | signed |
| Tendered, Change | long? | cash only, for the receipt |

### Catalogue (mutable, audited under `ProductEdit`)
**Product**
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Name | text | |
| SoldBy | text | `Unit` or `Weight` |
| Price | long | per unit or per kg, TTC (ADR-010 §2) |
| VatCode | text | points to a `VatRate` code; the rate in force at sale time is snapshotted on the line |
| MinStock | long? | low-stock alert threshold |
| QuickKeyOrder | int? | position on the quick-key pad (MVP checkout) |
| IsActive | bool | products are deactivated, never deleted (lines reference them) |

**Barcode**: Id, ProductId, Code (unique). Several per product.

**VatRate** (dated; insert-only by convention)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Code | text | e.g. `STD`, `R13`, `R7`, `EXEMPT` |
| RateBp | int | 1900, 1300, 700, 0 |
| ValidFrom | date | the rate for a code at a date = the row with the latest `ValidFrom` ≤ that date |

A rate change = a new row with a new `ValidFrom`; products don't change. Tickets keep their snapshot code and bp. Exempt is its own code (`EXEMPT`, 0 bp), and its own Z line (Team review #28) comes from `VatCode`: lines, ticket VAT lines and Z VAT lines are grouped by code, never by rate alone, so exempt sales and any other 0 bp code (a true 0 %, if accountant Q5c confirms one) stay separate rows. *(Reworded 2026-12-06: before, nothing stored the code, so the two would have merged on `RateBp = 0`.)*

**VAT code tests** (2026-12-06; Sprint 1 unless marked, xUnit; the two index tests on a real SQLite file):
| Behaviour | Test |
|---|---|
| Exempt and a 0 bp code on one ticket give two VAT lines | `BR007_Exempt_and_zero_rate_stay_separate_lines` |
| A sale line snapshots the product's code and that code's rate (the timing test is ADR-013's `BR007_VatRate_resolved_at_finalisation_local_date`) | `BR007_Line_snapshots_vat_code_and_rate` |
| A ticket has one VAT line per code | `BR007_Ticket_vat_lines_one_per_vat_code` |
| Two rates for one code on a ticket are refused | `BR007_Two_rates_for_one_vat_code_on_a_ticket_refused` |
| A refund line copies code and rate from its original | `BR011_Refund_line_copies_vat_code_and_rate` |
| DB rejects a second VAT line for the same ticket and code | `ADR009_TicketVatLine_unique_per_ticket_and_vat_code` |
| Z keeps exempt apart from a 0 bp code *(when the Z is built)* | `BR010_Z_exempt_and_zero_rate_stay_separate_lines` |
| Z: a refund of a pre-change ticket gives a second line for the same code at the old rate *(when the Z is built)* | `BR010_Z_vat_line_per_code_and_rate_after_rate_change` |
| DB rejects a second Z VAT line for the same Z, code and rate *(when the Z is built)* | `ADR009_ZReportVatLine_unique_per_z_code_and_rate` |

### Stock
**StockMovement** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TillId, ProductId | guid | |
| Kind | text | `Sale`, `Refund`, `Receipt`, `Adjustment` (ADR-005 l.16; transfer comes with multi-store) |
| Quantity | long | signed: sale −, refund +, receipt +, adjustment ±. For sale and refund it is **minus the ticket line's quantity**. CHECK `(Kind = 'Sale' AND Quantity < 0) OR (Kind IN ('Refund', 'Receipt') AND Quantity > 0) OR (Kind = 'Adjustment' AND Quantity <> 0)` |
| TicketLineId | guid? | sale and refund |
| GoodsReceiptLineId | guid? | receipt |
| Reason | text? | adjustment: opening stock, count, damage |
| UserId | guid | No `ApprovedById`: adjustments and receipts are Manager only, and sale and refund movements follow their ticket |
| AtUtc | datetime | |

Current stock = `SUM(Quantity)` per product, computed on read. At MVP volume (≈ 500 lines a day, ≈ 180 000 movements a year) an indexed sum is fast in SQLite. ADR-005's "cached" is added only when a measurement on a real catalogue shows the need; a cache would be a mutable table that has to stay consistent. Recorded by a dated note on ADR-005.

**GoodsReceipt** (append-only): Id, TillId, UserId, ReceivedAtUtc, Reference (delivery note number, optional).
**GoodsReceiptLine** (append-only): Id, GoodsReceiptId, ProductId, Quantity, UnitCost (optional, millimes). Each line has exactly one `Receipt` stock movement, written in the same transaction.

### Audit
**AuditLog** (append-only; format in ADR-012 §6)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| Seq | long | gap-free per till, assigned in the write transaction; ordering and a visible gap if a row disappears |
| AtUtc | datetime | |
| SessionId | guid? | if one is open |
| Action | text | matrix action name (`RemoveLine`, `Refund`…) or system event (`Login`, `Logout`, `UserSwitched`, `LockedOut`, `RecoveryCodeUsed`, `BackupRestored`) |
| ActorUserId | guid? | the acting user; null only when nobody is logged in (a lockout at the login screen, a restore authorised by the recovery code). For `LockedOut`, the actor is the logged-in user and the locked user is the target |
| ApprovedById | guid? | Manager who approved an override |
| TargetType, TargetId | text?, guid? | `Ticket`, `TicketLine`, `Product`, `User`, `Setting`…. Checkout entries target the **cart Id** (= the future Ticket Id), written when the action happens; if the cart is never paid, no ticket has that Id (ADR-012 §6) |
| Details | text | JSON; values in millimes and grams, old and new values for edits; never used to compute totals |

### No table for
- **Backups:** the backup folder is the source of truth (file names carry the time); "last backup older than 24 h" reads the folder. Backup runs go to the log file; restores go to the audit log.
- **Roles and permissions:** two fixed roles and the matrix live in code (ADR-012 §1, §2).
- **Open cart:** in memory only (ADR-011 §1; the `CartDraft` table was rejected).
- **Sync state / outbox:** no sync in the MVP.

## Removed from the first draft
| Removed | Why |
|---|---|
| Variant | Grocery has no size/colour variants (ADR-006) |
| Category | Not in the MVP product fields ([[MVP Scope]] l.11) |
| Price (separate table) | Price on Product; history in audit entries (old and new values) |
| Discount (separate table) | Discount fields on the ticket and lines |
| Shift / Session (open → close) | Replaced by `SessionOpened` + `ZReport`, never updated (ADR-011 §1) |
| Register | Renamed **Till** |
| Customer, LoyaltyAccount | Out of the MVP (*carnet* pending interviews) |
| Supplier, PurchaseOrder | Out of the MVP; goods receipt keeps an optional reference only |

## Open points
1. Z content beyond ADR-010 §9 (voids, discounts per user, stamp): Cash Register spec, Sprint 6. *(The exempt line is settled 2026-12-06: the `EXEMPT` row of `ZReportVatLine`.)*
2. VAT-registered flag on StoreSettings: after the accountant (Q19).
3. Session left open from a past business day, and the end of the business day past midnight: Sprint 6 (ADR-011 §1).
4. Restore onto a new PC (till Id taken from the backup): Sprint 8, with the restore flow (ADR-012 §8).

*Settled 2026-12-03:* refund sign (ADR-011 §4); `ScaleLabelFormat` is per store (dated note on ADR-008 §5).
