---
status: draft
version: 8
updated: 2026-12-08
---
# Data Model (second draft, MVP)

> Aligned with [[ADR-005 Data ownership and sync]], [[ADR-009 Local database and backup]], [[ADR-010 Money VAT rounding and Z report]], [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (accepted 2026-12-06), [[ADR-012 Users roles and permissions]] (accepted 2026-12-06), [[ADR-013 Shop fiscal settings]] and [[ADR-014 Cash rounding]] (both accepted 2026-12-07). Replaces the first draft (Team review #16).
> Scope: the MVP till, one shop, one till, no server ([[Architecture Overview]]). Flows that write these tables: [[Sale finalisation]], [[Refund]].
> *Change 2026-12-06 (v3), product owner decision ("item 4"; reasons reworded after the review):* the **VAT code** is stored next to the rate on `TicketLine`, `TicketVatLine` and `ZReportVatLine`, so two codes never merge, even at the same rate. Why: (1) exempt is a legal category of its own, with its own label, and likely the main code of a grocery (VAT Code art. 1 §II 11, reading 🟡, Q24); it is not a 0 % rate, and the Code has none (art. 7) ([[Legal & Fiscal Compliance]] R3); (2) two codes can reach the same bp after a dated change (e.g. `R13` raised to 1900, Team review #28) and must stay separate, which `RateBp` alone can't do; (3) the daily global invoice (VAT Code art. 18 II) and the purchase-ratio method (art. 6 I 11)) may need figures per code ([[Legal & Fiscal Compliance]] R8; open Q26, Q27). These rows are append-only (ADR-005, ADR-009 §3), so adding the column later would mean migrating fiscal history that can't change. Dated notes: [[ADR-010 Money VAT rounding and Z report]] §5 and §9, [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4. Tests: "VAT code tests" under `VatRate`.
> *Change 2026-12-07 (v4), ADR-013 and ADR-014 accepted:*
> - **ADR-014** (its "Changes to accepted text", item 5): cash rounding leaves `StoreSettings` (a rule in code, BR-014); `Payment.Method` cites ADR-014 / BR-014, and `Payment` gets two CHECK constraints; the refund sign convention gains the `CashRounding` row; `ZReport.CashExpected` and `ZReportPaymentLine` are defined.
> - **ADR-013** (follow-ups 1–5): new insert-only `StoreFiscalProfile`, referenced by `SessionOpened.FiscalProfileId`; `Store` keeps only `Id` and `Code`; `VatRate` gets `Seq`, `LawReference`, `CreatedAtUtc`, `CreatedById` and moves to the trigger-protected list; `StoreSettings` loses the VAT-registered line (open point 2 closed); `TillSettings` holds the printer profile. The `TicketVatLine` fallback key is withdrawn (ADR-013 §4 accepted).
> - **Decision V.1** (product owner, 2026-12-06): `TicketVatLine` rows stay one per code; the receipt prints them per rate, as sums.
> *Change 2026-12-07 (v5), [[Products & Inventory]] v0.1 decisions (product owner, 2026-12-07) and the ADR-009 §3 note review; proposed:*
> - **`StockMovement`:** an `Adjustment` may be 0 (decision 3, STOCK-021); `Reason` is a closed code list from STOCK-023, required on an adjustment and only there. **Must land before [[Sprint 1]] task 6 (schema) merges**; after it, one generated migration.
> - **`Product`:** new `ScaleItemCode` (PROD-006; Sprint 4 needs it); `QuickKeyOrder` unique (PROD-008).
> - **`GoodsReceiptLine.UnitCost`:** per unit or per kg (STOCK-010); HT or TTC waits on decision 4.
> - **Conventions:** a row for migrations on append-only tables ([[ADR-009 Local database and backup]] §3 note).
> - **`AuditLog`:** system event `AppendOnlyRepaired`; an automatic restore or repair at startup has no actor.
> *Change 2026-12-07 (v6), review of v5 (m8, m9) and the ADR-009 round-2 notes; proposed:*
> - **`StockMovement.Reason`:** the CHECK also refuses an empty string (m8).
> - **`Product.QuickKeyOrder`:** moving a key to a taken position is tested on a real SQLite file (m8, PROD-008).
> - **Conventions:** the migrations row gains the destructive-operation rule (ADR-009 §3 note, M3); the enums row gains the `VatCode` storage proposal (m9, **to settle before [[Sprint 1]] task 6's first migration**) and the rename rule.
> - **`AuditLog`:** `BackupRestored` after an automatic restore is a deferred entry, written once the database is migrated; new system event `IntegrityNoticeAcknowledged` (the Manager notice after a trigger repair).
> - **`till.json`:** written last by first-run setup; with `till.json` present and no database, the till refuses to sell (ADR-009 §1 note, M5).
> *Change 2026-12-08 (v7), two product-owner decisions (after the overnight wait and the reviewer's second opinion), both before [[Sprint 1]] task 6's first migration:*
> - **`StoreFiscalProfile`:** `TradeRegister` removed; no register field (RC/RNE option (b), [[ADR-013 Shop fiscal settings]] §2a note 2026-12-08). Four receipt fields remain.
> - **`VatCode` storage decided:** one value converter stores `STD`, `R13`, `R7`, `EXEMPT` (Conventions, enums row; `VatRate` note); test `ADR013_VatCode_stored_as_documented_code` with task 6.
> *Change 2026-12-08 (v8), [[Sprint 1]] task 6 (schema, branch `feat/data-schema`); decided by the product owner on 2026-12-08 ("OK to go as proposed", Sprint 1 Log, and "yes" to the CHECKs below), so the model matches the code:*
> - **Row classes:** each table is mapped by a class in `Pos.Data` with a `Row` suffix (`TicketRow` → table `Ticket`); **table and column names are unchanged**. Folders and the new Domain enums: [[ADR-007 Solution structure]], note 2026-12-08.
> - **Conventions:** value converters, strict for enums (Money, VAT rates, Times, Enums rows); new rows "Foreign keys" (all `ON DELETE RESTRICT`) and "Columns of the first migration".
> - **`Payment`:** two more CHECKs, `CK_Payment_TenderedCashOnly` and `CK_Payment_CashAddsUp` (the rules were already in the text; now four CHECKs).
> - **`StockMovement`:** CHECK `CK_StockMovement_TicketLine` (a ticket line on a sale or refund movement, and only there).
> - **`VatRate`:** the seed CHECK uses `GLOB 'seed v*'`, not `LIKE 'seed v%'`; the seed runs through `VatRateSeed.Apply(context, clock)`.
> - **Columns that come later**, with their first writer, by `AddColumn`: `TicketLine.ScannedCode`, `TicketLine.WeightSource`, `Product.MinStock`, `QuickKeyOrder`, `ScaleItemCode`, `IsActive`, `StockMovement.GoodsReceiptLineId` (its foreign key rebuilds `StockMovement` in Sprint 7, an allowed rebuild).
> - **Declined in review (lead's call, not a product-owner decision):** no CHECK on `RateBp`'s range or on the `VatCode` list; a refund of a refund is refused in code (`VatRate` and `Ticket` notes).

## Conventions
| Topic | Rule | Why |
|---|---|---|
| Ids | GUID v7 (`Guid.CreateVersion7()`), created where the record is created, stored as `TEXT`, `ValueGeneratedNever()` | BR-005; Team review #9 |
| Ordering | **Never sort by Id.** GUID v7 is not strictly ordered inside one millisecond. Sort by `Seq` (tickets, Z, audit) or by time + Id for display | Team review #9 |
| Money | `long` millimes (`INTEGER`), signed. *2026-12-08 (decided, product owner):* a row's `Money` property is stored as `INTEGER` millimes by one value converter registered for every `Money` property (`ConfigureConventions`) | BR-003; ADR-010 §1 |
| Quantities | `long`: units for unit items, **grams** for weighed items. *2026-12-08 (decided):* **no `Weight` converter**: no column holds only a weight (`TicketLine.Quantity` and `StockMovement.Quantity` are units or grams by `SoldBy`), so they stay plain `long` | BR-006 |
| VAT rates | `int` basis points (19 % = 1900). Every stored VAT figure (line, ticket VAT line, Z VAT line) also carries its **VAT code** (`STD`, `EXEMPT`…): exempt is its own legal category, and two codes can share a rate after a dated change (change line above). *2026-12-08 (decided):* `VatRate` is stored as `INTEGER` bp by one converter that **reads through the `VatRate` constructor**, so a stored value outside 0…10 000 fails to read instead of becoming a rate no ticket could have | ADR-010 §1; product owner, 2026-12-06 |
| Times | UTC `DateTime` (`...AtUtc`); business date as `DateOnly`. *2026-12-08 (decided, code review):* one converter for every `DateTime`: **writing a value whose `Kind` is not `Utc` throws** (SQLite keeps no zone, so a local time would be stored as if it were UTC), and every value is **read back as `Utc`** (EF returns `Unspecified`, which some conversions treat as local) | The SQLite provider can't order `DateTimeOffset` (Team review #9) |
| Enums | Stored as text (`Sale`, `Refund`, `Cash`…): the member name. *2026-12-07, proposed:* **renaming a member of an enum stored in an append-only table is a schema change**, refused in review: old rows keep the old text and would no longer read. **Exception (m9; ~~proposed~~ decided 2026-12-08, product owner): `VatCode`** is stored as its documented code (`STD`, `R13`, `R7`, `EXEMPT`) by one value converter, not as its member name (`Std`…); see `VatRate`. *2026-12-08 (decided, product owner; code review):* every other stored enum goes through **one strict converter**, registered per enum in `ConfigureConventions`: writing a value that is no member (e.g. `default` of an enum with no 0 member) throws, and reading anything but an exact, case-sensitive member name throws. EF's own enum-to-string converter writes `default` as `"0"`, reads `"0"` back as a number and ignores case. Stored enums have **no 0 member** (`TicketKind`, `StockMovementKind`, `StockAdjustmentReason`, `TaxRegime`, `UserRole`, and the existing `PaymentMethod`, `SoldBy`, `VatCode`), so an unset value can't pass for a real one. Test `DataModel_Every_enum_column_has_a_strict_converter` fails if any enum property of the model has neither the strict converter nor the `VatCode` converter (so a new enum left out of `ConfigureConventions`, which EF would store as a number, is caught) | Readable in a DB viewer; reordering an enum can't silently change history; append-only rows can't be corrected, so a wrong value must fail before it is stored |
| **Refund sign** | A refund line **mirrors its original line, negated**: `Quantity` and every amount (`GrossAmount`, `LineDiscount`, `TicketDiscountShare`, `NetAmount`) flipped; `UnitPrice`, `VatCode` and `VatRateBp` unchanged. Refund tickets' totals, VAT lines and payments are negative, with `Kind = Refund`; **a `CashRounding` payment row takes either sign, on a sale or a refund** (added 2026-12-07, ADR-014 §7). **The Z report and the two perpetual totals hold refunds as positive numbers** | Product owner, 2026-12-03 (ADR-011 §4). `SUM` over a session's tickets gives the net, so a forgotten filter can't count a refund as a sale |
| Kind and sign | SQLite **CHECK constraints** tie each kind to its sign (Ticket, CashMovement, StockMovement; see the entities). Created by EF Core (`HasCheckConstraint`) in the same migration as the table's append-only triggers. *2026-12-07, ~~proposed (product owner to accept)~~ accepted 2026-12-08 with the ADR-009 §3 note:* the triggers are recreated by **every** migration, not only the table's first ([[ADR-009 Local database and backup]] §3, note 2026-12-07) | D1 review m8; a bug can't store a refund with a positive total |
| Migrations on append-only tables | *2026-12-07, ~~proposed~~ accepted 2026-12-08 with the ADR-009 §3 note:* no backfill `UPDATE` or `DELETE` in a migration, no `HasData` on an append-only entity. A new column is nullable, or NOT NULL with one constant default; past rows never get computed values. A correction is a new row. **No `DropTable`, no `DropColumn`, no `AlterColumn` that changes a type or makes a column NOT NULL** on an append-only table; CI test `ADR009_No_destructive_operation_on_append_only_tables` (Sprint 1 task 6) | [[ADR-009 Local database and backup]] §3 note 2026-12-07: the triggers reject an `UPDATE`, and EF turns a changed `HasData` value into one. A table rebuild copies rows with `INSERT … SELECT`, which no trigger sees: a NOT NULL change copies them through `IFNULL` (rewriting past rows), a type change converts them |
| Columns of the first migration | *2026-12-08, decided (product owner):* the first migration ([[Sprint 1]] task 6) holds **every column that a CHECK or a unique index needs**. A **nullable column whose first writer comes later is not in it**; it arrives with its writer by a nullable `AddColumn`: `TicketLine.ScannedCode`, `TicketLine.WeightSource` (Sprints 3–4), `Product.MinStock`, `Product.QuickKeyOrder`, `Product.ScaleItemCode`, `Product.IsActive`, `StockMovement.GoodsReceiptLineId` (Sprint 7). `Product.IsActive` is a `bool`, so it comes NOT NULL with the constant default `1` (every earlier product is active); `Product` is mutable, so this row's append-only limits don't apply to it anyway. **Named exception:** `GoodsReceiptLineId` comes with its foreign key, and EF's SQLite provider rebuilds a table to add a foreign key, so Sprint 7 rebuilds `StockMovement`. That rebuild is allowed (a nullable column, no type or NOT NULL change; row above) and its triggers are recreated by the ADR-009 §3 mechanism | Adding a CHECK later rebuilds the table, and on an append-only table that copies fiscal rows through `INSERT … SELECT`, which no trigger sees; adding a nullable column without a foreign key is a plain `ALTER TABLE ADD COLUMN` (no rebuild), which the row above allows. So CHECK columns now; columns nobody writes yet wait, rather than sit empty with no rule |
| Foreign keys | *2026-12-08, decided (product owner):* every foreign key is **`ON DELETE RESTRICT`**, set once for the whole model (`PosDbContext.OnModelCreating`), not per relation | Nothing in the model is deleted: fiscal rows are append-only (triggers refuse `DELETE`), users and products are deactivated. A cascade or set-null could only act on a delete that is already a bug, and would hide it by removing or changing other rows |
| Store and till | Every till-owned record carries `TillId`; the store follows from the till | ADR-002, Consequences ("Every record … carries its store/till") |
| Users on records | Every fiscal record carries the **user who did it**; where a Manager override can apply, also **`ApprovedById`** (nullable). Child rows (lines, VAT lines, payments) inherit the user from their parent; a line has its own `ApprovedById` for line-level overrides | ADR-012 §7 |

## Append-only or mutable
| Append-only (SQLite triggers reject `UPDATE` and `DELETE`, ADR-009 §3) | Mutable (catalogue, users, settings; changes are audited, ADR-012) |
|---|---|
| StoreFiscalProfile, VatRate, SessionOpened, ZReport, ZReportVatLine, ZReportPaymentLine, Ticket, TicketLine, TicketVatLine, Payment, CashMovement, StockMovement, GoodsReceipt, GoodsReceiptLine, AuditLog | Store, Till, User, PinLockout, Product, Barcode, StoreSettings, TillSettings |

New in the append-only list compared with ADR-009 §3: the VAT and payment lines of tickets and Z reports (parts of an append-only parent) and goods receipts (their lines produce stock movements; a wrong receipt is corrected by an adjustment, not an edit). Same rule, more tables; no exception added. Recorded by a dated note on ADR-009 §3.
*2026-12-07 (ADR-013 §4, §5 accepted):* `StoreFiscalProfile` and `VatRate` join the list (`VatRate` was "insert-only by convention"). A change to either is a new row; the triggers make that the only way. The `Settings` audit entry of a new row is written in the same transaction (ADR-012 §6).

## Diagram
```mermaid
erDiagram
  STORE ||--o{ TILL : has
  STORE ||--|| STORE_SETTINGS : configured_by
  STORE ||--o{ STORE_FISCAL_PROFILE : "versions (insert-only)"
  STORE_FISCAL_PROFILE ||--o{ SESSION_OPENED : "in force at open"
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

*2026-12-08 (decided, product owner; Sprint 1 Log):* each table below is mapped in `Pos.Data` by a **row class** named after it with a `Row` suffix (`Ticket` → `TicketRow`, `StockMovement` → `StockMovementRow`); the Domain's records keep their own shape (no keys, values checked in constructors), and the finalisation maps them to rows. The table and column names in this note are the database's.

## Entities

### Shop and till
**Store** (mutable; owned by the till in the MVP, by the server later, ADR-005)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Code | text | `S01`; printed in ticket numbers; set at first-run setup, then not editable |

*2026-12-07 (ADR-013 follow-up 1):* `Name`, `Address`, `Phone` and `TaxId` moved to `StoreFiscalProfile`; `Store` keeps `Id` and `Code`.

**StoreFiscalProfile** (append-only, ADR-009 §3 triggers; [[ADR-013 Shop fiscal settings]] §5, BR-012, BR-013)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| StoreId | guid | |
| Version | long | gap-free per store, assigned in the insert transaction (`MAX + 1`); unique `(StoreId, Version)` |
| Name, Address | text? | receipt header; mandatory under 🅰️ A8, enforced only when a session opens (BR-012) |
| TaxId | text? | *matricule fiscal*; mandatory under A8, enforced only when a session opens (BR-012) |
| Phone | text? | optional under A8 |
| TaxRegime | text | `VatRegistered` or `NotVatRegistered`; no default, first-run setup forces the choice (ADR-013 §2b). Changes only what the receipt and the Z show; VAT lines are stored either way |
| CreatedAtUtc | datetime | |
| CreatedById | guid | the Manager (`Settings` action); at first run, the first Manager |

- **Which fields are mandatory is code (A8), not a column constraint**, so all ~~five~~ four receipt fields are nullable. BR-012's check when a session opens is the only enforcement; inserting a profile row doesn't check them. Why: the table is append-only and trigger-protected, and changing a NOT NULL in SQLite means rebuilding the table, which is a fiscal table, if Q5 changes the list. *(2026-12-07, after the review: Name, Address and TaxId were `text`.)*
- *Decided 2026-12-08 (product owner): no register field (RC/RNE option (b)).* The row `TradeRegister | text? | *RC* (registre de commerce); optional under A8` is removed; the receipt identifies the shop by `TaxId` (matricule fiscal) only. Why: nothing backed the field, and law 2018-52 replaced the « registre de commerce » with the RNE ([[ADR-013 Shop fiscal settings]] §2a note). **Add-back path:** if the accountant's Q5d (i) or (ii) asks for a separate register line on a ticket, a release adds a nullable column here (Conventions, "Migrations on append-only tables") and the shop enters it in a new profile version (ADR-013 C6).
- A change of details or regime = a new version + its `Settings` audit entry (old and new values) in one transaction. It applies from the next session (BR-013).
- The receipt language stays in `StoreSettings` (ADR-013 compromise C3).

**Till** (mutable)
| Field | Type | Notes |
|---|---|---|
| Id | guid | also in `till.json`; startup refuses a DB whose till Id differs. **Exception:** restoring a backup onto a new PC at first-run setup writes `till.json` from the backup's `Till` and `Store` rows, so there is nothing to compare (open point, designed with restore in Sprint 8, ADR-012 §8) |
| StoreId | guid | |
| Code | text | `T01`; set at setup, then not editable |
| Name | text | |

**StoreSettings** (one row per store, mutable, audited): receipt language, ticket stamp amount (off by default; a free value until Q6, ADR-013 compromise C5), `ScaleLabelFormat` list (prefix, code digits, value digits, value type weight/price).
*2026-12-07:* "cash rounding step (off by default)" removed: cash rounding is a rule in code, always on, 10 millimes (ADR-014 §6, BR-014). "VAT-registered flag waits for the accountant (Q19)" removed: the regime is `StoreFiscalProfile.TaxRegime` (ADR-013 follow-up 4).
**TillSettings** (one row per till, mutable, audited): printer profile (its field list is [[Receipts & Printing]] RCPT-080, not repeated here; ADR-013 §2c), scanner mode, checkout scale (port, protocol), second backup location. *(2026-12-07: "paper width" replaced by the printer profile, ADR-013 follow-up 5. Not fiscal: no versioning; a reprint uses it for layout only.)*

*Not in the database:* `till.json` in `%LocalAppData%\PosData\` holds what's needed before the DB opens: TillId, store and till codes, data path ([[Architecture Overview]]; Team review #8). If the recovery-code recommendation in ADR-012 §8 is adopted, its hash lives there too.
*2026-12-07, ~~proposed~~ accepted 2026-12-08 with the source note ([[ADR-009 Local database and backup]] §1 note, reviewer M5):* first-run setup writes `till.json` **last**, so "no `till.json`" is the only first run. With `till.json` present and no database at its data path, the till refuses to sell and offers a restore; it never creates a fresh database there, whose `Seq` would start again at 1 (BR-004). The marker `migration-in-progress.json` and the deferred entries `pending-audit.json` sit next to the database file (ADR-009 §3 note).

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
| FiscalProfileId | guid | not null: the latest `StoreFiscalProfile` version when the session opens. The insert checks its mandatory fields (BR-012) in the same transaction as the one-open-session guard. Tickets, refunds and the Z reach their profile through `SessionId` (BR-013). *(Added 2026-12-07, ADR-013 follow-up 2.)* |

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
| CashIn, CashOut, CashCounted, CashDifference | long | blind count (Team review #56) |
| CashExpected | long | opening float + Σ `Cash.Amount` (cash kept, sales and refunds) + Σ `CashMovement.Amount` (signed: in positive, out negative). `Cash.Amount` is what stayed in the drawer, so this matches it (ADR-014 §9; defined 2026-12-07) |
| **SalesGrandTotal**, **RefundsGrandTotal** | long | **perpetual, never decreasing** (ADR-011 §3): previous Z's value + this session's sales (resp. refunds). Net = difference, shown on the Z |

**ZReportVatLine**: ZReportId, VatCode, RateBp, Ttc, Vat, Ht. **One row per (VatCode, RateBp) found in the session's `TicketVatLine` rows, each the sum of those rows, never recomputed** (ADR-010 §5). Unique on `(ZReportId, VatCode, RateBp)`. The exempt sales are the `EXEMPT` row.
- **Why `RateBp` is in the key:** one code can carry two rates in one session, and they must stay two lines.
  - A refund copies its original line's rate (ADR-011 §4). Refunding a ticket sold before a rate change puts the old rate into a session that sells at the new one. This happens on any day after a change, not only on the night of it.
  - A session open across the effective date holds tickets at both rates (ADR-013 §4, edge case).
  - One merged line would have a `Vat` that matches no single rate: the accountant couldn't check it, and the Z would hide which rate was charged.
- A row can be negative: a (code, rate) pair that has only refunds in the session (e.g. the old rate after a change). It is the net VAT at that rate for the session, consistent with the refund sign rule.
- *Note 2026-12-06:* a net line, negative or not, mixes the VAT of sales and the VAT of refunds at that (code, rate). Whether the accountant needs them apart is added to Q17 (compliance-researcher). If yes, the split is computed at close from the tickets' `Kind`, as additive columns on future Z rows; past Z rows keep the net.

**ZReportPaymentLine**: ZReportId, Method, Amount. Each row is the sum of the session's `Payment` rows of that method (sales and refunds, signed). **Includes a `CashRounding` line whenever Σ `CashRounding.Amount` ≠ 0**, printed on the Z as « Arrondi espèces », −`Amount`, always signed (ADR-014 §8, §9). Identity on stored values: Σ per-method lines = `NetSales` (sales − refunds, TTC); test `BR014_Z_rounding_line_and_identity`. *(Defined 2026-12-07.)*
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
*Note 2026-12-08 (task 6 code review; the lead's call, not a product-owner decision):* **a refund whose `OriginalTicketId` names another refund is not refused by the schema.** A CHECK can't read another row, and a trigger for it would be logic in the database that nothing else needs. The Sprint 2 refund branch refuses it in code (the original must be a `Sale`), with its test there.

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
| VatRateBp | int | snapshot: the rate of `VatCode`, resolved at commit (ADR-013 §4, accepted 2026-12-07) |
| GrossAmount | long | ADR-010 §3 (label price for embedded-price labels) |
| LineDiscount | long | |
| TicketDiscountShare | long | BR-009 share; **needed by refunds** |
| NetAmount | long | Gross − LineDiscount − Share |
| ApprovedById | guid? | Manager who approved a line discount or manual weight, copied from the stored `Authorization`; each approval also has its audit entry, written when it happened |

*2026-12-08 (Conventions, "Columns of the first migration"):* `ScannedCode` and `WeightSource` are not in the first migration; they come by a nullable `AddColumn` with barcodes and the scale (Sprints 3–4).

On a refund line, `Quantity`, `GrossAmount`, `LineDiscount`, `TicketDiscountShare` and `NetAmount` are the original line's values negated (ADR-011 §4); the identity `NetAmount = Gross − LineDiscount − Share` still holds. `VatCode` and `VatRateBp` are copied from the original line, never re-resolved.

**TicketVatLine** (append-only): Id, TicketId, VatCode, RateBp, Ttc, Vat, Ht. One row per VAT code on the ticket, computed once at finalisation (BR-007), and printed per rate as sums (note below). Stored rather than recomputed so a later fix to the VAT function can never change a printed ticket's figures.
- *Note 2026-12-07 (decision V.1, product owner 2026-12-06):* **codes never merge in computation and storage; the receipt prints their sum per rate.** The receipt's VAT block has one row per rate, each the sum of the stored rows at that rate, with « Exonéré » always its own row ([[Receipts & Printing]] RCPT-040). Nothing is recomputed for print, so the printed VAT is the VAT charged. The Z stays per code and rate (`ZReportVatLine`).
- **Unique on `(TicketId, VatCode)`.** A ticket has one rate per code: a sale resolves every line's rate at one commit date (ADR-013 §4), and a refund copies the lines of one original ticket, which had one rate per code (ADR-011 §4). `RateBp` = the `VatRateBp` of every line with that code.
- `TicketFinalisation` refuses a ticket whose lines carry two rates for one code (a bug, not a business case); the unique index is the backstop.
- **Depends on the rate being resolved at commit** (ADR-013 §4, **accepted 2026-12-07**; [[Sale finalisation]] now draws it, 2026-12-07). A cart open across a rate-change midnight takes the new rate for all its lines.
- ~~**Fallback if ADR-013 §4 is not accepted**~~ *(withdrawn 2026-12-07: ADR-013 §4 is accepted; the key is `(TicketId, VatCode)`. Kept as history.)* (rate snapshotted at add time): `TicketVatLine` becomes unique on `(TicketId, VatCode, RateBp)`, like the Z; the refusal of two rates for one code goes, and a cart open across a rate-change midnight gets two VAT lines for that code. Same table and columns, one more column in the index, so the choice must be made before the Sprint 1 migration.

**Payment** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TicketId | guid | |
| Method | text | `Cash`, `Card`, `CashRounding` (ADR-014 / BR-014; was ADR-010 §8 until 2026-12-07) |
| Amount | long | signed. `Cash`: the cash kept (negative on a refund: the cash given back). `Card`: exact, negative on a refund. `CashRounding`: ticket total − Σ other payments, −9 to +9, never 0, either sign on a sale or a refund (ADR-014 §5) |
| Tendered, Change | long? | cash only, for the receipt: the sum handed over and the change. `Amount + Change = Tendered` on a sale; both null on a refund (ADR-014 §5) |

At most one `Cash` row and at most one `CashRounding` row per ticket; Σ `Amount` = `Ticket.Total`.

CHECK constraints on Payment (~~two,~~ added 2026-12-07, ADR-014 Changes item 5; **four since 2026-12-08**; created in the table's migration, with its triggers):
- `CK_Payment_CashMultipleOf10`: `Method <> 'Cash' OR (Amount % 10 = 0 AND COALESCE(Tendered, 0) % 10 = 0 AND COALESCE(Change, 0) % 10 = 0) OR (Tendered IS NOT NULL AND Tendered = Amount AND COALESCE(Change, 0) = 0)`. The second branch is the exact typed amount (ADR-014 §2). The `IS NOT NULL` matters: without it, a refund row with a null `Tendered` makes the last branch NULL, and SQLite passes a CHECK that is NULL.
- `CK_Payment_CashRounding`: `Method <> 'CashRounding' OR (Amount BETWEEN -9 AND 9 AND Amount <> 0 AND Tendered IS NULL AND Change IS NULL)`.
- *Added 2026-12-08, decided (product owner):* `CK_Payment_TenderedCashOnly`: `Method = 'Cash' OR (Tendered IS NULL AND Change IS NULL)`. The rule "cash only" was already in the table above; this makes the database hold it for `Card` (the rounding row already had it).
- *Added 2026-12-08, decided (product owner):* `CK_Payment_CashAddsUp`: `Method <> 'Cash' OR (Tendered IS NULL AND Change IS NULL) OR (Tendered IS NOT NULL AND Amount + COALESCE(Change, 0) = Tendered)`. The rule `Amount + Change = Tendered` (both null on a refund) was already in the table above. A null `Change` counts as 0, so the exact typed amount (`Tendered = Amount`, no change) passes.
  - **What it can't hold:** "both null on a refund, both set on a sale" depends on the parent ticket's `Kind`, which a CHECK can't read. A cash sale row with both null, or a refund row that adds up, passes the schema; the `Finalise` settlement and the Sprint 2 refund branch write the right shape, with their domain tests.
- *Why the two new ones now (2026-12-08):* one line each before the first migration merges; after it, each would rebuild an append-only table (Conventions, "Columns of the first migration").
- "At most one `CashRounding` row, only with a `Cash` row" spans rows, so it is not a CHECK: the `Finalise` settlement re-check (ADR-014 §5; [[Sale finalisation]], diagram, "validate" step) and `BR014_At_most_one_rounding_row_only_with_cash`. Test of the ~~two~~ **four** CHECKs on a real SQLite file: `BR014_Payment_checks_reject_bad_cash_rows` *(2026-12-08: it now covers the four)*.

### Catalogue (mutable, audited under `ProductEdit`)
**Product**
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Name | text | |
| SoldBy | text | `Unit` or `Weight` |
| Price | long | per unit or per kg, TTC (ADR-010 §2) |
| VatCode | text | points to a `VatRate` code; the rate in force at sale time is snapshotted on the line. **Required, no default:** chosen when the product is created, nothing pre-filled; only codes of the shipped set that have a rate in force and are not hidden by the release; a product keeps a hidden code until a user changes it (ADR-013 §4, accepted 2026-12-07) |
| ScaleItemCode | int? | *Added 2026-12-07, proposed ([[Products & Inventory]] PROD-006).* The article number the shop's label scale prints inside its EAN-13 labels (prefix `2x`, then the code digits, then the value digits, ADR-008 §2). Null for a product sold by unit, and for a weighed product with no scale label. Details below the table |
| MinStock | long? | low-stock alert threshold |
| QuickKeyOrder | int? | position on the quick-key pad (MVP checkout). **Unique** (*2026-12-07, PROD-008*): deactivating a product clears it (PROD-012), so a plain unique index means "one active product per position"; SQLite allows several NULLs in a unique index. *v6:* **moving a key to a position another product holds is tested on a real SQLite file** (proposed name `PROD008_Quick_key_moves_to_a_taken_position_on_sqlite`). Why: SQLite checks a unique index row by row at each `UPDATE`, never at commit, so the move works only if the other product's key is cleared (or moved) first; whether EF orders the two updates that way, and what it does with a swap (a cycle), is what the test proves |
| IsActive | bool | products are deactivated, never deleted (lines reference them) |

*2026-12-08 (Conventions, "Columns of the first migration"):* the first migration has `Id`, `Name`, `SoldBy`, `Price`, `VatCode`, what a Sprint 1 sale reads. `ScaleItemCode`, `MinStock`, `QuickKeyOrder` and `IsActive` come by `AddColumn` with their first writer. `Product` is mutable and has no triggers, so their CHECK and unique indexes can be added then (a rebuild of `Product`) without touching fiscal rows; `IsActive` (`bool`) arrives NOT NULL with the default `1`, every earlier product being active.

**`ScaleItemCode`** (2026-12-07, proposed):
- **Stored as a number** (`INTEGER`), not text. PROD-006 compares codes as numbers (« 0042 » = « 42 »); storing the number makes the unique index enforce exactly that rule, and the Sprint 4 label lookup is an integer match on the label's parsed code part. Leading zeros are a display matter (padded to the format's code digits if the designer wants it).
- **Unique** across active and deactivated products: a deactivated product keeps its code (PROD-012). A plain unique index; the NULLs don't collide.
- **CHECK** `ScaleItemCode IS NULL OR (SoldBy = 'Weight' AND ScaleItemCode >= 0)`: only a weighed product has one (PROD-006). So a sold-by change to `Unit` (allowed while the product has no movement, PROD-003) must clear it, as it clears the minimum stock; asked of the product analyst for PROD-003's text.
- **Not a CHECK:** the digit limit. It is the code digits of the store's `ScaleLabelFormat` (a setting that can change), checked in code at save. `int` holds every code of up to 9 digits. An EAN-13 label has 13 digits: at least 1 of prefix, 1 check digit and 4 or more of value (ADR-008 §2), so the code part has at most 7.
- `Product` is mutable and audited (`ProductEdit`), so this is an ordinary column: no trigger, no fiscal migration.
- **To confirm at the shop 01 visit** (label photo, [[Sprint Plan]] dependencies for Sprint 4):
  1. the code digits on the label, which bound the field;
  2. that the scale uses **one** item number per product whatever the label type (weight or price). If it uses two, one field is not enough;
  3. whether the scale also prints labels for items sold **by the piece**. If it does, PROD-006's "weighed only" and the CHECK above change.

**Barcode**: Id, ProductId, Code (unique). Several per product.

**VatRate** (dated; append-only, ADR-009 §3 triggers since 2026-12-07; [[ADR-013 Shop fiscal settings]] §4)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| Seq | long | insert sequence, assigned in the insert transaction (`MAX + 1`), unique. Breaks a tie on the same `Code` and `ValidFrom`: the higher `Seq` wins. Not `CreatedAtUtc` (clock) and not `Id` (Conventions, "Ordering") |
| Code | text | the fixed set shipped with the release: `STD`, `R13`, `R7`, `EXEMPT` (ADR-013 §4, accepted 2026-12-07); never removed by a release; a code outside the set is refused |
| RateBp | int | 1900, 1300, 700, 0 (seed, as of 1/1/2023, Q11). `EXEMPT` is always 0; a taxed code never gets 0 (rate entry refuses both) |
| ValidFrom | date | the rate for a code at a date = the row with the latest `ValidFrom` ≤ that date (ties: highest `Seq`). A Manager entry must be after today's local date; only the seed has past dates (2023-01-01) |
| LawReference | text | required, e.g. "LF 2027 art. x"; seed rows: "seed vX, unverified (Q11)" |
| CreatedAtUtc | datetime | |
| CreatedById | guid? | the Manager who entered it (`Settings`, audited in the same transaction); **null for seed rows**, which are inserted at startup, possibly before any user exists. CHECK ~~`CreatedById IS NOT NULL OR LawReference LIKE 'seed v%'`~~ `CK_VatRate_SeedOnlyWithoutUser`: `CreatedById IS NOT NULL OR LawReference GLOB 'seed v*'` (the seed's `LawReference` is "seed vX, unverified (Q11)"): only a seed row may have no user. *2026-12-08, decided (product owner):* `GLOB`, not `LIKE`, because SQLite's `LIKE` ignores case (ASCII), so a row with no user and the text « Seed v… » would pass; `GLOB` is case-sensitive |

*2026-12-07 (ADR-013 follow-up 3):* `Seq`, `LawReference`, `CreatedAtUtc` and `CreatedById` added; the table moved from "insert-only by convention" to the trigger-protected list. The seed runs at startup after the migrations and inserts a code's first row only if that code has no row yet. **Seed rows have no audit entry** (no user, no `Settings` action). So `ADR013_VatRate_insert_audited` covers Manager entries only; the seed is tested by `ADR013_VatRate_seed_is_only_guardrail_exception`.
*2026-12-08, decided (product owner; [[Sprint 1]] task 6):* **the seed is `VatRateSeed.Apply(context, clock)`, called after `Migrate()`**, never `HasData` (forbidden on an append-only table, Conventions). In one transaction of its own it reads the codes present and `MAX(Seq)`, then inserts the missing codes **in `VatCode` order** (`STD`, `R13`, `R7`, `EXEMPT`), so a fresh till gets `Seq` 1–4 in that order; `CreatedAtUtc` comes from the injected clock, `LawReference` is "seed v1, unverified (Q11)". Run twice, it inserts nothing the second time. **It refuses a context with an open transaction or pending changes**, because it commits its own transaction and would otherwise commit someone else's work with it.
*Note 2026-12-08 (task 6 code review; the lead's call, not a product-owner decision):* **no CHECK on `RateBp`'s range or on the list of codes.**
- Every application write goes through a validating converter: `VatRate` is built through its constructor (0…10 000 bp) and read back the same way, and the `VatCode` converter writes only the four codes and fails to read any other.
- A CHECK on the code list would turn each new VAT code (a release, ADR-013 §4) into a rebuild of four append-only tables (`VatRate`, `TicketLine`, `TicketVatLine`, `ZReportVatLine`): the same reasoning as the `StockMovement.Reason` list (STOCK-023, below).
- The business limits ("`EXEMPT` is always 0; a taxed code never gets 0") are checked at rate entry, Sprint 3.
*Note 2026-12-07 (Sprint 1 gate 1, question 2):* the domain class for this table is **`DatedVatRate`**; the table name stays `VatRate`. Reason: `Pos.Domain/Fiscal/VatRate` is already the basis-point value type, and renaming it would touch 300+ tests. *2026-12-08 (row classes, Conventions):* the table's row class is `Pos.Data/Fiscal/VatRateRow`; `DatedVatRate` stays the Domain record.
*Note 2026-12-07, v6 (reviewer m9; ~~proposed, product owner to decide **before [[Sprint 1]] task 6's first migration**~~ **decided 2026-12-08 by the product owner: the recommendation below**, after the overnight wait and the reviewer's second opinion; v7):* **how `VatCode` is stored.**
- **The gap:** the code's enum is `Std`, `R13`, `R7`, `Exempt` (`src/Pos.Domain/Fiscal/VatCode.cs`); this note, [[ADR-013 Shop fiscal settings]] §4 (accepted, l.91) and [[ADR-010 Money VAT rounding and Z report]] say `STD`, `R13`, `R7`, `EXEMPT`; the enums convention stores the member name. Left as is, the database would hold `Std` and `Exempt`, which no document names.
- **Decided (was the recommendation): one value converter** stores each member as its documented code (`Std` ↔ `STD`, `R13` ↔ `R13`, `R7` ↔ `R7`, `Exempt` ↔ `EXEMPT`), registered once for every `VatCode` property (`ConfigureConventions`); an unknown stored code fails to read. Why:
  1. the code is a fiscal identifier kept in append-only rows (`TicketLine`, `TicketVatLine`, `ZReportVatLine`, `VatRate`) that can never be rewritten (ADR-009 §3 note, M3). Pinning it to the documented code makes it independent of a C# name that a refactor can change;
  2. no accepted fiscal text changes: ADR-013 §4 keeps its codes, and the rules that cite `EXEMPT` (ADR-013 §4, ADR-010, the Z's exempt row here) stay literally true.
- **Alternative, not chosen (2026-12-08): the documents follow the code** (store `Std`, `Exempt`; no converter, the convention applies unchanged). Simpler by one small class, but it needs dated notes on accepted ADR-013 §4 (a fiscal ADR, so an overnight wait), and leaves the stored code tied to the member name.
- Test, on a real SQLite file, with task 6: `ADR013_VatCode_stored_as_documented_code` (every member round-trips and is stored as `STD`, `R13`, `R7` or `EXEMPT`).

A rate change = a new row with a new `ValidFrom`; products don't change. Tickets keep their snapshot code and bp. Exempt is its own code (`EXEMPT`, 0 bp), and its own Z line (Team review #28) comes from `VatCode`: lines, ticket VAT lines and Z VAT lines are grouped by code, never by rate alone. So two codes that reach the same bp after a dated change (e.g. `R13` raised to 1900 next to `STD` 1900) stay separate rows. There is no 0 % rate in the VAT Code (art. 7, [[Legal & Fiscal Compliance]] R3), so `EXEMPT` is the only 0 bp code. *(Reworded twice on 2026-12-06: before v3, nothing stored the code; the first v3 text gave a true 0 % as the reason, which the research round ruled out.)*

**VAT code tests** (2026-12-06; Sprint 1 unless marked, xUnit; the two index tests on a real SQLite file):
| Behaviour | Test |
|---|---|
| Two codes at the same bp after a dated change (`STD` 1900 and `R13` raised to 1900) on one ticket give two VAT lines | `BR007_Two_codes_at_same_rate_stay_separate_lines` |
| A sale line snapshots the product's code and that code's rate (the timing test is ADR-013's `BR007_VatRate_resolved_at_finalisation_local_date`) | `BR007_Line_snapshots_vat_code_and_rate` |
| A ticket has one VAT line per code | `BR007_Ticket_vat_lines_one_per_vat_code` |
| Two rates for one code on a ticket are refused | `BR007_Two_rates_for_one_vat_code_on_a_ticket_refused` |
| A refund line copies code and rate from its original | `BR011_Refund_line_copies_vat_code_and_rate` |
| DB rejects a second VAT line for the same ticket and code | `BR007_TicketVatLine_unique_per_ticket_and_vat_code` |
| Every `VatCode` member round-trips and is stored as `STD`, `R13`, `R7` or `EXEMPT`; an unknown stored code fails to read *(real SQLite file, task 6; added 2026-12-08, storage decided)* | `ADR013_VatCode_stored_as_documented_code` |
| Z: two codes at the same bp after a dated change (`STD` 1900 and `R13` 1900) stay separate lines *(when the Z is built)* | `ADR010_Z_two_codes_at_same_rate_stay_separate_lines` |
| Z: a refund of a pre-change ticket gives a second line for the same code at the old rate *(when the Z is built)* | `ADR010_Z_vat_line_per_code_and_rate_after_rate_change` |
| DB rejects a second Z VAT line for the same Z, code and rate *(when the Z is built)* | `ADR010_ZReportVatLine_unique_per_z_code_and_rate` |

*Renamed 2026-12-06 after the review:* the two "exempt and zero rate" tests now test two codes at the same bp (there is no 0 % rate); the ticket index test is `BR007_` (it backs BR-007's one line per code); the Z VAT-line tests are `ADR010_` (ADR-010 §9 note; BR-010 is the Z sequence and perpetual totals).

### Stock
**StockMovement** (append-only)
| Field | Type | Notes |
|---|---|---|
| Id, TillId, ProductId | guid | |
| Kind | text | `Sale`, `Refund`, `Receipt`, `Adjustment` (ADR-005, Decision, Stock row; transfer comes with multi-store) |
| Quantity | long | signed: sale −, refund +, receipt +, adjustment ± **or 0**. For sale and refund it is **minus the ticket line's quantity**. CHECK `(Kind = 'Sale' AND Quantity < 0) OR (Kind IN ('Refund', 'Receipt') AND Quantity > 0) OR Kind = 'Adjustment'` *(2026-12-07, proposed: was `Kind = 'Adjustment' AND Quantity <> 0`; note below)* |
| TicketLineId | guid? | sale and refund, **and only there**. CHECK `CK_StockMovement_TicketLine`: `(Kind IN ('Sale', 'Refund')) = (TicketLineId IS NOT NULL)` *(added 2026-12-08, decided by the product owner; note below)* |
| GoodsReceiptLineId | guid? | receipt. *2026-12-08:* not in the first migration; added in Sprint 7 with goods receipts (note below) |
| Reason | text? | **adjustment only, required there**: one code of a closed list (below). CHECK `(Kind = 'Adjustment' AND Reason IS NOT NULL AND Reason <> '') OR (Kind <> 'Adjustment' AND Reason IS NULL)` *(2026-12-07, proposed: was free text "opening stock, count, damage"; v6: `Reason <> ''` added, so an empty string can't pass for a reason)* |
| UserId | guid | No `ApprovedById`: adjustments and receipts are Manager only, and sale and refund movements follow their ticket |
| AtUtc | datetime | |

*2026-12-07, proposed ([[Products & Inventory]] decisions 2 and 3, product owner 2026-12-07):*
- **A 0 `Adjustment` is allowed.** A count equal to the calculated stock writes an `Adjustment` of 0 with its audit entry (STOCK-021). Why a row and not only the audit entry: a product's stock is **known** once it has been counted (STOCK-003), and audit details are never read to compute anything ([[ADR-012 Users roles and permissions]] §6). So "known" = **the product has at least one `Adjustment` row**; every adjustment comes from a count (STOCK-020). The 0 row leaves `SUM(Quantity)` unchanged. Sale, refund and receipt keep their strict sign.
- **When:** free if it lands before [[Sprint 1]] task 6 (schema) merges. After that it is one generated migration that rebuilds an append-only table; the ADR-009 §3 mechanism recreates its triggers. Deadline: the pilot (every till starts it from an empty database, [[ADR-013 Shop fiscal settings]] follow-up 15).
- **`Reason` codes** (STOCK-023, the spec's fixed list; resource keys `StockCount.Reason.{Code}`; stored as text, Conventions "Enums"):

| Code | FR | EN |
|---|---|---|
| `OpeningStock` | Stock initial | Opening stock |
| `Count` | Inventaire | Inventory count |
| `Damage` | Casse, perte ou périmé | Damaged, lost or expired |
| `ReceiptCorrection` | Correction d'une réception | Goods receipt correction |

  - **No CHECK on the list of codes**, only on its presence. The domain enum refuses an unknown code. Why: STOCK-023 makes a new reason a release, and a CHECK listing the codes would turn each new reason into a rebuild of this append-only table.
  - Codes outside the spec are not added here. Gaps are in "Open points" (7).

*2026-12-08, decided (product owner; [[Sprint 1]] task 6):*
- **`CK_StockMovement_TicketLine`** turns "sale and refund" in the `TicketLineId` row into a rule the database holds: a sale or refund movement always traces back to its ticket line, and a receipt or adjustment never names one. Both sides are never NULL (`Kind` is NOT NULL, `IS NOT NULL` is never NULL), so the CHECK can't pass by being NULL. Why now: one line before the first migration merges; after it, a rebuild of an append-only table. Tested by `STOCK021_STOCK023_StockMovement_checks_reject_bad_rows` and `STOCK021_STOCK023_StockMovement_checks_accept_valid_rows` (real SQLite file).
- **`GoodsReceiptLineId` is not in the first migration** (Conventions, "Columns of the first migration"): nothing writes a `Receipt` movement before Sprint 7. Sprint 7 adds the column with its foreign key, which **rebuilds `StockMovement`** (EF's SQLite provider rebuilds a table to add a foreign key). That rebuild is allowed (a nullable column; no type or NOT NULL change) and its triggers are recreated by the ADR-009 §3 mechanism. Since the table is rebuilt then anyway, a matching CHECK `(Kind = 'Receipt') = (GoodsReceiptLineId IS NOT NULL)` costs nothing extra in that migration; it is decided with the goods-receipt spec.

Current stock = `SUM(Quantity)` per product, computed on read. At MVP volume (≈ 500 lines a day, ≈ 180 000 movements a year) an indexed sum is fast in SQLite. ADR-005's "cached" is added only when a measurement on a real catalogue shows the need; a cache would be a mutable table that has to stay consistent. Recorded by a dated note on ADR-005.

**GoodsReceipt** (append-only): Id, TillId, UserId, ReceivedAtUtc, Reference (delivery note number, optional).
**GoodsReceiptLine** (append-only): Id, GoodsReceiptId, ProductId, Quantity, UnitCost (optional, millimes). Each line has exactly one `Receipt` stock movement, written in the same transaction.
*2026-12-07 (STOCK-010):* `UnitCost` is per unit, or **per kg** for a weighed product (its `Quantity` is in grams). Whether it is HT or TTC waits on decision 4 of [[Products & Inventory]] (after the shop 01 visit, **before Sprint 7**). The table is append-only, so the basis must be fixed before the first receipt is stored: a cost with no stated basis can't be read back later.

### Audit
**AuditLog** (append-only; format in ADR-012 §6)
| Field | Type | Notes |
|---|---|---|
| Id | guid | |
| TillId | guid | |
| Seq | long | gap-free per till, assigned in the write transaction; ordering and a visible gap if a row disappears |
| AtUtc | datetime | |
| SessionId | guid? | if one is open |
| Action | text | matrix action name (`RemoveLine`, `Refund`…) or system event (`Login`, `Logout`, `UserSwitched`, `LockedOut`, `RecoveryCodeUsed`, `BackupRestored`, `AppendOnlyRepaired`). *2026-12-07, proposed:* `AppendOnlyRepaired` = the startup check recreated missing or wrong append-only triggers, Details naming each and whether it was missing or wrong; `BackupRestored` also covers the automatic restore of the pre-migration backup, Details giving the cause ([[ADR-009 Local database and backup]] §3 note). *v6:* that `BackupRestored` is a **deferred** entry: kept in `pending-audit.json` and the log file, written at the first start that passes the audit-write probe (ADR-009 §2 note, i.e. after a successful migration step), with its `Id` and `AtUtc` fixed at the restore and `"deferred": true` in Details (so its `Seq` follows the writing, not `AtUtc`). A `LockedOut` entry whose write failed takes the same path ([[ADR-012 Users roles and permissions]] §6 note 2026-12-07). New system event `IntegrityNoticeAcknowledged`: a Manager acknowledged the notice shown after an `AppendOnlyRepaired` |
| ActorUserId | guid? | the acting user; null only when nobody is logged in (a lockout at the login screen, a restore authorised by the recovery code, an automatic restore or trigger repair at startup). For `LockedOut`, the actor is the logged-in user and the locked user is the target. For `IntegrityNoticeAcknowledged`, the Manager |
| ApprovedById | guid? | Manager who approved an override |
| TargetType, TargetId | text?, guid? | `Ticket`, `TicketLine`, `Product`, `User`, `Setting`…. Checkout entries target the **cart Id** (= the future Ticket Id), written when the action happens; if the cart is never paid, no ticket has that Id (ADR-012 §6) |
| Details | text | JSON; values in millimes and grams, old and new values for edits; never used to compute totals |

### No table for
- **Backups:** the backup folder is the source of truth (file names carry the time; final names only, a temp file is an unfinished backup, ADR-009 §4 note); "last backup older than 24 h" reads the folder. Backup runs go to the log file; restores go to the audit log (an automatic restore as a deferred entry, ADR-009 §3 note).
- **Roles and permissions:** two fixed roles and the matrix live in code (ADR-012 §1, §2).
- **Open cart:** in memory only (ADR-011 §1; the `CartDraft` table was rejected).
- **Sync state / outbox:** no sync in the MVP.

## Removed from the first draft
| Removed | Why |
|---|---|
| Variant | Grocery has no size/colour variants (ADR-006) |
| Category | Not in the MVP product fields ([[MVP Scope]], In scope, "Products") |
| Price (separate table) | Price on Product; history in audit entries (old and new values) |
| Discount (separate table) | Discount fields on the ticket and lines |
| Shift / Session (open → close) | Replaced by `SessionOpened` + `ZReport`, never updated (ADR-011 §1) |
| Register | Renamed **Till** |
| Customer, LoyaltyAccount | Out of the MVP (*carnet* pending interviews) |
| Supplier, PurchaseOrder | Out of the MVP; goods receipt keeps an optional reference only |

## Open points
1. Z content beyond ADR-010 §9 (voids, discounts per user, stamp): Cash Register spec, Sprint 6. *(The exempt line is settled 2026-12-06: the `EXEMPT` row of `ZReportVatLine`.)*
2. ~~VAT-registered flag on StoreSettings: after the accountant (Q19).~~ *Closed 2026-12-07:* the regime is `StoreFiscalProfile.TaxRegime`, chosen at first-run setup with no default (ADR-013 §2b, follow-up 4). Q19 now only decides what a non-registered shop prints.
3. Session left open from a past business day, and the end of the business day past midnight: Sprint 6 (ADR-011 §1).
4. Restore onto a new PC (till Id taken from the backup): Sprint 8, with the restore flow (ADR-012 §8).
5. *Note 2026-12-06 (product owner decision):* **no "invoiced" flag on `Ticket` or Z rows now.** Why: an invoice asked for after payment can't be set on an append-only ticket, and the need to split individually invoiced sales from global-invoice sales is an inference ([[Legal & Fiscal Compliance]] R8; Q26d open).
   - **Sketch for the future invoice ADR, not a decision:** an append-only `Invoice` table with `InvoiceTicket` links; the Z computes the invoiced and global splits at close from those links, as additive Z lines (see "Other Z content" under `ZReportPaymentLine`). An invoice made for a ticket whose Z is already closed can't change that Z; how it is reported is part of Q26.
   - **When:** with the [[Feature Backlog]] item "Invoice from a ticket", which needs its own fiscal ADR. Trigger: **before the first shop after the pilot**; Q26 is an input to that ADR. *(Reworded 2026-12-06 after the second review: it read "Later, when Q26 is answered", which didn't match the backlog trigger.)*
6. *Note 2026-12-06:* a net `ZReportVatLine` mixes sales VAT and refund VAT (see the note under `ZReportVatLine`); the question is added to Q17 (compliance-researcher).
7. *2026-12-07:* **stock-out causes the `Reason` list doesn't name** (STOCK-023 has four codes; evidence for any other: n = 0). Not invented here; for the product analyst and the shop 01 visit:
   - goods the owner takes for the household (« consommation personnelle »): today they would go under `Damage` or `Count`, which misstates why the stock moved;
   - goods sent back to a supplier: no return-to-supplier flow exists; `ReceiptCorrection` fits only a receipt typed wrong.
   A new code is a release (STOCK-023) and needs no migration (no CHECK on the list), so this can wait for evidence.
8. *2026-12-07:* `Product.ScaleItemCode`: digit count, one code per product across label types, and per-piece labels, all to confirm at the shop 01 visit (label photo), before Sprint 4 (see `ScaleItemCode` under `Product`).

*Settled 2026-12-03:* refund sign (ADR-011 §4); `ScaleLabelFormat` is per store (dated note on ADR-008 §5).
