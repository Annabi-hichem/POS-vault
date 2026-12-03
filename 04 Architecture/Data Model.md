---
status: draft
version: 2
updated: 2026-12-03
---
# Data Model (second draft, MVP)

> Aligned with [[ADR-005 Data ownership and sync]], [[ADR-009 Local database and backup]], [[ADR-010 Money VAT rounding and Z report]], [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (proposed) and [[ADR-012 Users roles and permissions]] (proposed). Replaces the first draft (Team review #16).
> Scope: the MVP till, one shop, one till, no server ([[Architecture Overview]]). Flows that write these tables: [[Sale finalisation]], [[Refund]].

## Conventions
| Topic | Rule | Why |
|---|---|---|
| Ids | GUID v7 (`Guid.CreateVersion7()`), created where the record is created, stored as `TEXT`, `ValueGeneratedNever()` | BR-005; Team review #9 |
| Ordering | **Never sort by Id.** GUID v7 is not strictly ordered inside one millisecond. Sort by `Seq` (tickets, Z, audit) or by time + Id for display | Team review #9 |
| Money | `long` millimes (`INTEGER`), signed | BR-003; ADR-010 §1 |
| Quantities | `long`: units for unit items, **grams** for weighed items | BR-006 |
| VAT rates | `int` basis points (19 % = 1900) | ADR-010 §1 |
| Times | UTC `DateTime` (`...AtUtc`); business date as `DateOnly` | The SQLite provider can't order `DateTimeOffset` (Team review #9) |
| Enums | Stored as text (`Sale`, `Refund`, `Cash`…) | Readable in a DB viewer; reordering an enum can't silently change history |
| **Refund sign** | Refund tickets store **negative** amounts (lines, VAT lines, payments, total), with `Kind = Refund` | `SUM` over all tickets gives the net, so a forgotten filter can't double-count; the perpetual refunds total (ADR-011 §3) is the absolute value. *Proposed; see the D1 report.* |
| Store and till | Every till-owned record carries `TillId`; the store follows from the till | ADR-002 l.20 |
| Users on records | Every fiscal record carries the **user who did it**; where a Manager override applies, also **`ApprovedById`** (nullable). Child rows (lines, VAT lines, payments) inherit the user from their parent; a line has its own `ApprovedById` for line-level overrides | ADR-012 §7 |

## Append-only or mutable
| Append-only (SQLite triggers reject `UPDATE` and `DELETE`, ADR-009 §3) | Mutable (catalogue, users, settings; changes are audited, ADR-012) |
|---|---|
| SessionOpened, ZReport, ZReportVatLine, ZReportPaymentLine, Ticket, TicketLine, TicketVatLine, Payment, CashMovement, StockMovement, GoodsReceipt, GoodsReceiptLine, AuditLog | Store, Till, User, PinLockout, Product, Barcode, VatRate (insert-only by convention), StoreSettings, TillSettings |

New in the append-only list compared with ADR-009 §3: the VAT and payment lines of tickets and Z reports (parts of an append-only parent) and goods receipts (their lines produce stock movements; a wrong receipt is corrected by an adjustment, not an edit). Same rule, more tables; no exception added.

## Diagram
```mermaid
erDiagram
  STORE ||--o{ TILL : has
  STORE ||--|| STORE_SETTINGS : configured_by
  TILL ||--|| TILL_SETTINGS : configured_by
  TILL ||--o{ SESSION_OPENED : opens
  SESSION_OPENED ||--o| Z_REPORT : closed_by
  Z_REPORT ||--|{ Z_REPORT_VAT_LINE : per_rate
  Z_REPORT ||--o{ Z_REPORT_PAYMENT_LINE : per_method
  SESSION_OPENED ||--o{ TICKET : contains
  SESSION_OPENED ||--o{ CASH_MOVEMENT : contains
  TICKET ||--|{ TICKET_LINE : has
  TICKET ||--|{ TICKET_VAT_LINE : per_rate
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
    int VatRateBp "snapshot"
    long Quantity "units or grams"
    long NetAmount "after discount and share"
  }
  AUDIT_LOG {
    guid Id PK
    guid TillId FK
    long Seq "gap-free per till"
    string Action
    guid ActorUserId FK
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
| Id | guid | also in `till.json`; startup refuses a DB whose till Id differs |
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

**PinLockout** (till-owned, mutable, not fiscal; ADR-012 §5): UserId (key), FailedCount, LockedUntilUtc. Kept apart from `User` because `User` becomes server-owned in the multi-store phase (ADR-005) and the lockout state stays the till's.

### Register session and Z
**SessionOpened** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| BusinessDate | date | **no unique index on (TillId, BusinessDate)**, so a new session can open after a Z on the same day if the product owner decides so (D1 report) |
| OpenedAtUtc | datetime | |
| OpenedById | guid | user |
| ApprovedById | guid? | if `OpenSession` needed an override |
| OpeningFloat | long | millimes |

"At most one open session per till" (a `SessionOpened` with no `ZReport`) is checked by the domain inside the write transaction that inserts the new session.

**ZReport** (append-only; written in one transaction with its lines)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| SessionId | guid | unique: one Z per session |
| Seq | long | per-till Z sequence (BR-010), unique with TillId |
| ClosedAtUtc | datetime | |
| ClosedById, ApprovedById | guid, guid? | |
| FirstTicketSeq, LastTicketSeq | long? | null for a Z with no ticket (allowed, ADR-011 §1) |
| SaleCount, RefundCount | int | |
| GrossSales, Discounts, Refunds, NetSales | long | TTC; Refunds stored as a positive amount on the Z |
| CashIn, CashOut, CashExpected, CashCounted, CashDifference | long | blind count (Team review #56) |
| **SalesGrandTotal**, **RefundsGrandTotal** | long | **perpetual, never decreasing** (ADR-011 §3): previous Z's value + this session's sales (resp. refunds). Net = difference, shown on the Z |

**ZReportVatLine**: ZReportId, RateBp, Ttc, Vat, Ht. **Sum of the tickets' `TicketVatLine` rows, never recomputed** (ADR-010 §5).
**ZReportPaymentLine**: ZReportId, Method, Amount.
Other Z content (voids, discounts and overrides per user, stamp, exempt line) is decided in the Cash Register spec (Sprint 6); additive columns or lines.

**CashMovement** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TillId, SessionId | guid | |
| Kind | text | `In` or `Out` |
| Amount | long | positive in, negative out |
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
| ApprovedById | guid? | Manager who approved a ticket discount (sale) or the refund |
| CreatedAtUtc | datetime | commit time |
| GrossTotal | long | sum of line gross amounts |
| DiscountTotal | long | line discounts + ticket discount |
| TicketDiscount | long | the ticket-level discount before spreading (BR-009) |
| Total | long | TTC to pay (negative for a refund) |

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
| UnitPrice | long | snapshot: per unit, or per kg |
| Quantity | long | units, or grams |
| WeightSource | text? | `Scale`, `Label`, `Manual` (weighed lines only) |
| VatRateBp | int | snapshot |
| GrossAmount | long | ADR-010 §3 (label price for embedded-price labels) |
| LineDiscount | long | |
| TicketDiscountShare | long | BR-009 share; **needed by refunds** |
| NetAmount | long | Gross − LineDiscount − Share; a refund line = −(original NetAmount) |
| ApprovedById | guid? | Manager who approved a line discount or manual weight; each approval also has its audit entry (with the action) |

**TicketVatLine** (append-only): Id, TicketId, RateBp, Ttc, Vat, Ht. The per-rate VAT computed once at finalisation (BR-007) and printed. Stored rather than recomputed so a later fix to the VAT function can never change a printed ticket's figures.

**Payment** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TicketId | guid | |
| Method | text | `Cash`, `Card`, `CashRounding` (ADR-010 §8) |
| Amount | long | signed |
| Tendered, Change | long? | cash only, for the receipt |

### Catalogue (mutable, audited under `ProductPriceEdit`)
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

A rate change = a new row with a new `ValidFrom`; products don't change. Tickets keep their snapshot bp. Exempt is its own code with 0 bp and its own Z line (Team review #28).

### Stock
**StockMovement** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TillId, ProductId | guid | |
| Kind | text | `Sale`, `Refund`, `Receipt`, `Adjustment` (ADR-005 l.16; transfer comes with multi-store) |
| Quantity | long | signed: sale −, refund +, receipt +, adjustment ± |
| TicketLineId | guid? | sale and refund |
| GoodsReceiptLineId | guid? | receipt |
| Reason | text? | adjustment: opening stock, count, damage |
| UserId, ApprovedById | guid, guid? | |
| AtUtc | datetime | |

Current stock = `SUM(Quantity)` per product, computed on read. At MVP volume (≈ 500 lines a day, ≈ 180 000 movements a year) an indexed sum is fast in SQLite. ADR-005's "cached" is added only when a measurement on a real catalogue shows the need; a cache would be a mutable table that has to stay consistent.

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
| Action | text | matrix action name (`RemoveLine`, `Refund`…) or system event (`Login`, `Logout`, `UserSwitched`, `LockedOut`, `RecoveryCodeUsed`, `BackupRestored`, `ManualWeightAllowanceOn`/`Off`) |
| ActorUserId | guid? | the acting user; for `LockedOut`, the user locked out; null only for system events with nobody logged in (e.g. a restore authorised by the recovery code) |
| ApprovedById | guid? | Manager who approved an override |
| TargetType, TargetId | text?, guid? | `Ticket`, `TicketLine`, `Product`, `User`, `Setting`… |
| Details | text | JSON; values in millimes and grams, old and new values for edits; never used to compute totals |

### No table for
- **Backups:** the backup folder is the source of truth (file names carry the time); "last backup older than 24 h" reads the folder. Backup runs go to the log file; restores go to the audit log.
- **Manual-weight allowance** (only if USER-027 is adopted): derived from the latest `ManualWeightAllowanceOn`/`Off` audit entry in the current session (ADR-012 §3).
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
1. Refund sign convention (negative amounts): product owner to confirm before Sprint 1 tests.
2. Z content beyond ADR-010 §9 (voids, discounts per user, exempt line, stamp): Cash Register spec, Sprint 6.
3. `ScaleLabelFormat` is per store here (labels come from the shop's scales, ADR-008 §2), but ADR-008 §5 lists "label format" in the till's device settings. Lead to settle by a dated note on ADR-008.
4. VAT-registered flag on StoreSettings: after the accountant (Q19).
