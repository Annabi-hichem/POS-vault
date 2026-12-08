---
status: draft
updated: 2026-12-03
---
# Architecture Overview (v1, MVP)

> What the MVP till is made of and what it talks to. Product name **Millime**; code names stay `Pos.*`.
> Scope: **one offline shop with one till** (see "MVP assumptions"). Server, sync and the central back office are shown dashed as **later**.
> Decisions live in the ADRs ([[ADR Index]]); this note only puts them together. Flows: `04 Architecture/Flows/`.

## MVP assumptions
- **One shop, one till, no server.** The back-office screens (products, prices, users, stock, Z history, backups, settings) run **inside the till** ([[ADR-002 Single and multi-store]], Consequences, the single-shop note; [[ADR-005 Data ownership and sync]], Rules that follow, "Single shop with no server").
- **One till per shop.** Each till has its own database ([[ADR-009 Local database and backup]] §1). A second till in the same shop would have its own catalogue and could not find the first till's tickets for a refund. Two tills in one shop need the server (local or remote), which is the sync phase. **Decided by the product owner on 2026-12-03 as a named compromise**, recorded in [[MVP Scope]]; its real fix is the sync phase.
- **Works fully offline.** Nothing in the MVP needs the Internet.

## Constraints already decided
| Constraint | Where |
|---|---|
| Offline-first till | [[ADR-001 Offline-first till]] |
| Store and Till in every record, single shop = multi-store with one store | [[ADR-002 Single and multi-store]] |
| Windows, WPF + BlazorWebView | [[ADR-003 Till platform - Windows desktop with Blazor Hybrid]] |
| FR + EN from resource files, RTL-ready | [[ADR-004 Languages French and English]] |
| One owner per kind of data; tickets append-only; GUID v7 keys | [[ADR-005 Data ownership and sync]] |
| Grocery / supérette first | [[ADR-006 First business type - grocery and superette]] |
| Five projects: Domain, Data, Hardware, Ui, Till | [[ADR-007 Solution structure]] |
| Device interfaces, simulators, commit before print | [[ADR-008 Hardware abstraction]] |
| SQLite (WAL, `synchronous=FULL`), append-only triggers, backups | [[ADR-009 Local database and backup]] |
| Money in millimes, VAT per rate, rounding, Z report | [[ADR-010 Money VAT rounding and Z report]] |
| Fiscal rows written once at payment; numbering; refunds; data folder | [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (accepted 2026-12-06) |
| Users, roles, permissions, audit log | [[ADR-012 Users roles and permissions]] (accepted 2026-12-06) |
| Settings only for what differs per shop; dated VAT rates; versioned fiscal profile per session | [[ADR-013 Shop fiscal settings]] (accepted 2026-12-07) |
| Cash settled to 10 millimes, rounding on its own payment row | [[ADR-014 Cash rounding]] (accepted 2026-12-07) |

## Context (C4 level 1)
Who and what the till deals with. Dashed = later, not in the MVP.

```mermaid
flowchart TB
  cashier["Cashier<br/>[Person]<br/>sells, weighs, takes payment, refunds with approval"]
  manager["Manager / owner<br/>[Person]<br/>catalogue, prices, users, stock, register, Z reports, backups,<br/>approves overrides"]
  accountant["Accountant<br/>[Person, outside the shop]"]

  till["Millime till<br/>[Software system, Windows PC]<br/>checkout, refunds, register and Z, stock, back office,<br/>local SQLite database"]

  printer["Receipt printer<br/>[Device, ESC/POS]<br/>receipts, X and Z reports"]
  drawer["Cash drawer<br/>[Device, opened by the printer]<br/>decided after interviews 02-03"]
  scanner["Barcode scanner<br/>[Device, keyboard wedge or serial]"]
  scale["Checkout scale<br/>[Device, serial]<br/>stable weight"]
  labelscale["Label scale<br/>[Device]<br/>prints labels with weight or price"]
  backup["Backup location<br/>[USB stick, second drive or network folder]"]

  server["Millime server + central back office<br/>[later: multi-store, sync]"]

  cashier -- "sells, refunds" --> till
  manager -- "manages, approves, closes the day" --> till
  till -- "prints" --> printer
  printer -. "kick" .-> drawer
  scanner -- "barcodes, scale labels" --> till
  scale -- "weight" --> till
  labelscale -- "printed labels, scanned at the till" --> scanner
  till -. "PLU push, after the first pilot" .-> labelscale
  till -- "copies of the daily backup" --> backup
  till -- "printed Z reports (export format: open point)" --> accountant
  till -. "tickets up, catalogue down (later)" .-> server

  classDef later stroke-dasharray: 5 5
  class server,drawer later
```

## Containers (C4 level 2)
What runs on the till PC. The app folder is replaced by every update and removed on uninstall; the data folder never is ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §5).

```mermaid
flowchart TB
  subgraph pc["Till PC (Windows, one Windows user)"]
    subgraph app["App folder: Velopack install, per user (replaced on update, deleted on uninstall)"]
      host["Pos.Till<br/>[WPF host, net10.0-windows10.0.17763.0]<br/>startup checks, composition root, single instance,<br/>reads till.json, runs migrations and backups, logging"]
      ui["Pos.Ui<br/>[Razor class library in BlazorWebView]<br/>checkout and back-office screens, FR + EN resources,<br/>keyboard-wedge capture"]
      domain["Pos.Domain<br/>[net10.0, references nothing]<br/>Money, Weight, VAT, discounts, cart,<br/>TicketFinalisation, PermissionService, ports"]
      data["Pos.Data<br/>[EF Core + SQLite]<br/>DbContext, migrations, append-only triggers,<br/>implements the storage ports"]
      hw["Pos.Hardware<br/>[drivers + simulators]<br/>ESC/POS printer, serial scale, serial scanner"]
    end
    subgraph datafolder["Data folder: %LocalAppData%\PosData\ (outside the app folder)"]
      cfg["till.json<br/>[bootstrap: TillId, store and till codes, data path]"]
      db[("data\pos.db<br/>[SQLite, WAL, synchronous=FULL]")]
      bk["backups\<br/>[pre-migration: last 5, daily: 30 days]"]
      logs["logs\<br/>[rolling log files]"]
    end
  end
  second["Second backup location<br/>[USB, drive, network folder]"]
  devices["Printer, scanner, checkout scale"]

  subgraph later["Later: multi-store phase"]
    sync["Pos.SyncApi<br/>[ASP.NET Core]"]
    bo["Pos.BackOffice<br/>[Blazor web app, reuses Pos.Ui]"]
    cdb[("Central DB")]
  end

  host -- "hosts" --> ui
  host -- "composes" --> data
  host -- "composes" --> hw
  ui -- "calls use cases" --> domain
  data -- "implements ports of" --> domain
  hw -- "implements ports of" --> domain
  host -- "reads at startup" --> cfg
  data -- "reads and writes" --> db
  host -- "online backup API" --> bk
  bk -- "copy" --> second
  host -- "writes" --> logs
  hw -- "USB, serial, TCP 9100" --> devices
  host -. "sync (later)" .-> sync
  sync -.- cdb
  bo -.- sync

  classDef dashed stroke-dasharray: 5 5
  class sync,bo,cdb dashed
```

## Responsibilities that matter for correctness
- **One writer of ticket rows.** `TicketFinalisation` (Pos.Domain) is the only code that writes tickets, lines, VAT lines, payments and sale/refund stock movements, in one transaction ([[Sale finalisation]], [[Refund]]). **Z close is the second fiscal seam.** A fiscal module (NACEF, phase 2) would plug in at these two places (Team review #13; dated note on [[ADR-007 Solution structure]]).
- **One place for permissions.** `PermissionService` (Pos.Domain) issues an `Authorization` for every protected action; use cases refuse a protected action without one ([[ADR-012 Users roles and permissions]] §2).
- **Audit when it happens.** Checkout actions (voids, discounts, manual weights, overrides) are audited at once, targeting the cart Id; `TicketFinalisation` writes no audit entries ([[ADR-012 Users roles and permissions]] §6).
- **The database guards itself.** Triggers reject `UPDATE` and `DELETE` on every append-only table ([[ADR-009 Local database and backup]] §3; table list in [[Data Model]]).
- **Devices never block a paid sale.** Commit first, then print; a print failure offers a reprint ([[ADR-008 Hardware abstraction]] §3).

## Startup sequence
1. **Single instance:** a second copy of the app on the same PC exits (two writers would race for ticket numbers).
2. **Read `till.json`** from `%LocalAppData%\PosData\`. Missing → first-run setup ~~(store, till codes, first manager)~~. *(Bootstrap file proposed in Team review #8, Sprint 1 scope.)*
   - *2026-12-08 (final recheck finding 7):* **first-run order: the first Manager first** (name, PIN; USER-002, [[ADR-012 Users roles and permissions]] §1), then the recovery code, then the shop (receipt details, regime, store and till codes) entered by that Manager, logged in ([[ADR-013 Shop fiscal settings]] §5: the profile's `CreatedById`; [[Login]] l.105–108). **`till.json` is written once, last**, with the recovery-code hash held in memory until then; a cut setup runs again with a new code ([[ADR-009 Local database and backup]] §1 note, accepted 2026-12-08).
   - *Note 2026-12-07 (Sprint 1 gate 1, question 1):* `till.json` and logging moved to **Sprint 2**. Sprint 1 has no `Pos.Till` → `Pos.Data` reference (gate 2, check 5): the database runs only in tests. Sprint 1 feature folders: `Fiscal/`, `Sales/`, `Payments/`, `Register/`, `Shop/`, `Products/`, the same names in `Pos.Domain` and `Pos.Data` (gate 1, question 2; [[ADR-007 Solution structure]]).
   - *Note 2026-12-08:* `Pos.Data` also has a **`Users/` folder in Sprint 1** (the `User` table is in the first migration), and its row classes carry a `Row` suffix (`TicketRow` → table `Ticket`); see the 2026-12-08 note in [[ADR-007 Solution structure]].
   - **Open point, designed with restore in Sprint 8:** after a disk failure, a new PC has no `till.json`. First-run setup should also offer « Restaurer une sauvegarde », taking the TillId and the store and till codes from the backup ([[ADR-012 Users roles and permissions]] §8).
   - *2026-12-07, ~~proposed~~ accepted 2026-12-08 with the ADR-009 §1 note:* `till.json` present → not a first run; a database at the default path that has sold, with no `till.json`, is refused, never set up again ([[ADR-009 Local database and backup]] §1 note).
3. **Data path guard:** refuse to start if the data path is inside the app folder (ADR-011 §5).

*Steps 4–12 follow [[ADR-009 Local database and backup]] §3 note, "Startup order" (2026-12-07; ~~proposed~~ accepted 2026-12-08 by the product owner, with the §1 and §4 notes; the §2 probe note stays proposed). A refusal goes to the **Startup failure** screen (Team review #49) with one of two causes (ADR-009 §2 note): "can't write to the disk", with no restore offered, or a database fault, with the restore of USER-041. How that restore authenticates is settled with the restore flow in Sprint 8 ([[ADR-012 Users roles and permissions]] §8).*

4. **Leftover temp files** (backup, marker, restore file, `pending-audit.json`) deleted.
5. **Free-space check:** at least ~~one database size~~ **two database sizes** plus a margin on the data drive, before any write of the start, **and a probe file written and deleted in the data folder and in `backups\`** *(2026-12-08, proposed, ADR-009 §2 note)*. Below, or a probe file fails → refuse, "can't write to the disk" (ADR-009 §2 note). *2026-12-08 (proposed):* a write-side error (`READONLY`, `CANTOPEN`, `PERM`, `FULL`, `IOERR`, or an `IOException`) at **any** of steps 4–12 is the same cause, never a database fault, except a failed copy to the second location (log file and the Manager's warning only).
6. **Migration marker** next to the configured database → restore the backup it names, even if `pos.db` is missing (an interrupted restore), and add a deferred `BackupRestored` entry. No marker and no `pos.db` → refuse, offer a restore; never create a fresh database (ADR-009 §1 note).
7. **Open the database**, `PRAGMA quick_check`. ~~Failure~~ Damage reported → refuse (database fault, ADR-009 §2); a write-side error opening it → "can't write" (step 5 note, 2026-12-08, proposed).
8. **TillId check:** refuse a database whose TillId differs from `till.json` ([[Data Model]], Till; not on a restore onto a new PC, [[ADR-012 Users roles and permissions]] §8).
9. **Pending migrations:** pre-migration backup, marker, migrate, delete the marker. A migration that throws → restore the marker's backup and refuse (ADR-009 §3 note, §4).
10. **Append-only trigger check** at every start: repair and audit (`AppendOnlyRepaired`, a Manager notice); still missing → refuse (ADR-009 §3 note).
11. **Audit-write probe:** one `AuditLog` insert, rolled back. Failure → refuse, cause by error (ADR-009 §2 note). Then the **deferred audit entries** are written.
12. **Startup backup** if the last backup is older than 24 h, then copy it to the second location (ADR-011 §5).
13. **Login** (user + PIN), then the checkout. Selling needs an open session for this till: a `SessionOpened` with no Z (ADR-011 §1). What to do with a session left open from a past business day is open, decided at Sprint 6.

## Key quality attributes
| Attribute | MVP target | How |
|---|---|---|
| Correct fiscal data | No paid ticket lost, changed or numbered twice | One transaction per ticket, `synchronous=FULL`, triggers, gap-free series assigned inside the transaction |
| Speed at checkout | < 1 s per action on a modest PC | In-memory cart; one write per ticket; device calls async with timeouts |
| Survives power cuts | A committed sale survives; an unpaid cart is lost (named compromise, ADR-011) | WAL + FULL sync; startup check; daily backups |
| Install and update | Updates and uninstall never touch data | Data folder outside the app folder; backup before migration |
| Testable without devices | CI needs no hardware | Ports in Pos.Domain, simulators in Pos.Hardware |

## Not in the MVP (shown dashed or absent)
- Server, sync, central back office, central DB: multi-store phase ([[ADR-005 Data ownership and sync]] open points).
- Label-scale PLU push: after the first pilot (ADR-008 dated note).
- Cash drawer: decided after interviews 02–03 (MVP Scope).
- Training mode: backlog (Team review decision 11).
- Licensing: not designed yet ([[Business Model - Licensing]]); due before the pilot (Team review #22).
- Accountant export (file format): not in the MVP list; the accountant gets printed Z reports until he says what format he needs.
