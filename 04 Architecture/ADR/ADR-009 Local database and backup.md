---
status: accepted
date: 2026-12-03
---
# ADR-009 Local database and backup

## Context
Each till keeps its own database ([[ADR-001 Offline-first till]]): SQLite through EF Core, with integer millimes and GUID v7 keys ([[ADR-005 Data ownership and sync]]). For a single offline shop this database is **the only copy** of its fiscal records.

Interview 01 reports **frequent power cuts**, so the PC can switch off in the middle of a sale. CLAUDE.md requires:
- EF Core migrations only;
- a backup before each migration, with automatic restore if the migration fails;
- fiscal records append-only, with no `UPDATE` or `DELETE`.

## Decision

### 1. One SQLite file per till, outside the app folder
- Path: `%LocalAppData%\Pos\data\pos.db`, which can be changed in the till settings. Updates replace the app folder, so data never lives there.
  - *Note 2026-12-03 (Team review #10):* **this path is wrong.** Velopack's uninstaller deletes `%LocalAppData%\{packId}`. With a pack id of `Pos`, the data would sit inside the app's own folder, so an uninstall would delete it. Fixed in [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §5: `%LocalAppData%\PosData\`. **Resolved 2026-12-06** (ADR-011 accepted); ADR-011 §5 is the rule.
- **Compromise:** `%LocalAppData%` is tied to the Windows user. That fits a till PC with one account, and installation needs no admin rights (Velopack installs per user). A shop that uses several Windows accounts on the till would need a shared folder; the setting covers it.

### 2. Connection settings chosen for power cuts
- `journal_mode=WAL` and **`synchronous=FULL`**: a committed sale survives a power cut. FULL costs a few milliseconds per commit, which is invisible at 20–50 customers a day.
- `foreign_keys=ON`.
- On startup, `PRAGMA quick_check`. If it fails, the till refuses to sell and offers **restore from the last backup**.

### 3. Append-only enforced by the database
- The migration that creates each fiscal table also creates **SQLite triggers that reject `UPDATE` and `DELETE`** on: tickets, ticket lines, payments, sessions, cash movements, Z reports, stock movements and the audit log.
- The triggers are the real guard: they hold whatever code path runs, including a bug or a hand-written query. The domain model also exposes no way to change a closed record.
- *Note 2026-12-03 (Team review #1):* as written, the triggers would also block changing an open ticket and closing a session. [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1 fixes the lifecycle so that no fiscal row ever needs an update. The triggers stay as they are. **Resolved 2026-12-06** (ADR-011 accepted).
- *Note 2026-12-03 (D1 review):* the trigger list also covers **TicketVatLine, ZReportVatLine, ZReportPaymentLine, GoodsReceipt and GoodsReceiptLine** (parts of an append-only parent, or the source of stock movements). The same migrations add **CHECK constraints** that tie each kind to its sign (Ticket, CashMovement, StockMovement). Full list in the [[Data Model]].
- *Note 2026-12-07 (Sprint 1 spike, task 3), proposed (product owner to accept):* **every migration recreates the triggers**, not only the migration that creates the table. Why: EF Core's SQLite provider rebuilds a table for many changes, and a rebuild drops the table's triggers (Team review #7). The spike reproduced it, and caught a bug in its first version: trigger SQL added to a migration's own operations is written *before* EF's rebuild block, so the rebuild drops it again.
  - **Mechanism** (`src/Pos.Data`): an entity is marked `IsAppendOnly()` (model annotation `Pos:AppendOnly`, saved in each migration's target model). A custom migrations SQL generator ends **every** migration, after the rebuild block, with `DROP TRIGGER IF EXISTS` + `CREATE TRIGGER` for `TR_{Table}_NoUpdate` and `TR_{Table}_NoDelete` (`RAISE(ABORT, 'append-only table …')`) on every table marked in that migration's target model. No one writes triggers by hand; a down-migration takes them from its own target model.
  - **Pragma added to §2:** `recursive_triggers = ON` on every connection. Without it, `INSERT OR REPLACE` overwrites an append-only row and fires no trigger (code review 2026-12-07).
  - **Startup check:** after migrating, `AppendOnly.MissingTriggers(context)`; if it lists anything, the till refuses to sell (same stance as a failed `quick_check`, §2). It covers a table marked with no migration after it, and a crash between the rebuild's commit and the trigger block. **Compromise:** the rebuild and the trigger block run in separate transactions, so a power cut can fall between them. Real fix: this check plus backup before migration (§4), both wired into startup in Sprint 2.
  - **Limits:** removing `IsAppendOnly()` stops the recreation, and the table's next rebuild drops its triggers for good. Only TPH mapping is supported; the [[Data Model]] uses no inheritance.
  - Tests: `TR7_…` and `ADR009_…` in `tests/Pos.Data.Tests/Spike/AppendOnlyMigrationSpikeTests.cs` stay as regression tests.

### 4. Backups
| When | How | Kept |
|---|---|---|
| **Before every migration** | SQLite online backup API (`SqliteConnection.BackupDatabase`), consistent even in WAL mode. If the migration fails, the till restores the copy and starts the previous version. | Last 5 |
| **At every Z close** (end of day) | Same API, to `…\Pos\backups\` | Last 30 days |
| **Second location** (USB stick, another drive, network folder), set in the settings | The Z close backup is also copied there | Last 30 days |

- *Note 2026-12-03 (Team review #11):* **"starts the previous version" is false.** Velopack has no built-in rollback, and an offline till can't download the old package. What a failed migration does beyond restoring the database copy is decided in the installer ADR, due before the first install on another PC (Team review decision 15).
- *Note 2026-12-03 (Team review R2):* backups at Z close alone leave a shop that never closes a Z without any backup. [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §5 adds a startup backup when the last one is more than 24 h old. **Resolved 2026-12-06** (ADR-011 accepted).
- A backup on the same disk doesn't survive a disk failure. If **no second location** is configured, the till shows a permanent warning to the manager.
- **Restore** is a manager action in the back-office screens. It checks the backup (`PRAGMA integrity_check`), sets the current file aside first (never deleted), then restores.
- With a server (multi-store), synced tickets are a third copy. That comes later and doesn't replace local backups.

## Options considered
1. **SQLite in-memory or an embedded document store:** rejected. CLAUDE.md requires SQLite with real files, and the sync design relies on a relational model.
2. **Backup by copying the `.db` file:** rejected. In WAL mode a file copy can be inconsistent; the online backup API is not.
3. **Cloud backup in v1:** rejected for now. The shop may be offline and there's no server yet. Server sync covers it later.

## Consequences
- ✅ A sale survives a power cut; a corrupt file is detected at startup, and the till can restore it.
- ✅ Append-only is enforced even against bugs, which matches fiscal inalterability and BR-001 / BR-002.
- ✅ Every migration and every day has a restore point.
- ⚠️ **No tamper evidence:** someone who edits the `.db` file directly with an SQLite tool can bypass the triggers. A hash chain (each ticket signed with the previous one's hash, as French NF525 requires) would detect that. **Not in v1, because no Tunisian text read requires it for retail.** The real fix goes in the backlog, with this trigger: the accountant confirms an inalterability requirement for retail, or we build the NACEF phase.
- ⚠️ **No encryption at rest** in v1 (SQLCipher adds build and key-management complexity). The data is mostly sales; customer data is minimal until the *carnet* or loyalty module. Revisit before storing customer data.

## Status
accepted (decided by the product owner, 2026-12-03)
