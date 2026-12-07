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
- *Note 2026-12-07 (proposed, fiscal: with the §3 note of the same day, same overnight wait and review):* **one place sets the pragmas on every connection:** an EF Core connection interceptor registered by `UsePosSqlite` (`src/Pos.Data/PosSqlite.cs`) runs `journal_mode = WAL`, `synchronous = FULL`, `foreign_keys = ON` and **`recursive_triggers = ON`** each time a connection opens. WAL is stored in the file; the other three hold per connection only, so **any connection that writes to the database goes through `UsePosSqlite`**, or sets the same four itself.
  - **Why `recursive_triggers`:** `INSERT OR REPLACE` on an existing key deletes the old row first, and SQLite fires DELETE triggers for that delete **only when recursive triggers are on** ([SQLite, ON CONFLICT, REPLACE](https://www.sqlite.org/lang_conflict.html)). Without it, a REPLACE overwrites an append-only row and no trigger fires (code review 2026-12-07).
  - Tests: `ADR009_Connection_opened_through_context_has_wal_full_sync_and_foreign_keys` (all four), `ADR009_Append_only_table_refuses_insert_or_replace`.

### 3. Append-only enforced by the database
- The migration that creates each fiscal table also creates **SQLite triggers that reject `UPDATE` and `DELETE`** on: tickets, ticket lines, payments, sessions, cash movements, Z reports, stock movements and the audit log.
- The triggers are the real guard: they hold whatever code path runs, including a bug or a hand-written query. The domain model also exposes no way to change a closed record.
- *Note 2026-12-03 (Team review #1):* as written, the triggers would also block changing an open ticket and closing a session. [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1 fixes the lifecycle so that no fiscal row ever needs an update. The triggers stay as they are. **Resolved 2026-12-06** (ADR-011 accepted).
- *Note 2026-12-03 (D1 review):* the trigger list also covers **TicketVatLine, ZReportVatLine, ZReportPaymentLine, GoodsReceipt and GoodsReceiptLine** (parts of an append-only parent, or the source of stock movements). The same migrations add **CHECK constraints** that tie each kind to its sign (Ticket, CashMovement, StockMovement). Full list in the [[Data Model]].
- *Note 2026-12-07 (Sprint 1 spike, task 3), proposed; rewritten the same day after the review.* **Fiscal note: the product owner accepts it only after an overnight wait (earliest 2026-12-08) and the reviewer's second opinion** (CLAUDE.md, Decisions). Code: branch `feat/data-spike`, `src/Pos.Data/` (`AppendOnly.cs`, `AppendOnlyMigrationsSqlGenerator.cs`, `PosSqlite.cs`); tests: `tests/Pos.Data.Tests/Spike/AppendOnlyMigrationSpikeTests.cs`.
  - **Every migration recreates the triggers**, not only the migration that creates the table. Why: EF Core's SQLite provider rebuilds a table for many changes (create `ef_temp_…`, copy the rows, drop the table, rename), and dropping the table drops its triggers (Team review #7). The spike reproduced it, and caught a bug in its first version: trigger SQL added to a migration's own operations is written *before* EF's rebuild block, so the rebuild dropped it again.
  - **Mechanism:** an entity is marked `IsAppendOnly()` (model annotation `Pos:AppendOnly`, saved in each migration's target model). A custom migrations SQL generator adds to **every** migration `DROP TRIGGER IF EXISTS` + `CREATE TRIGGER` for `TR_{Table}_NoUpdate` and `TR_{Table}_NoDelete` (`BEFORE UPDATE` / `BEFORE DELETE … RAISE(ABORT, 'append-only table …')`) on every table marked in that migration's target model. No one writes triggers by hand.
  - **The triggers commit in the rebuild's transaction** (commit 8be6105). The generator puts the trigger commands right after the migration's last transactional command: after the rebuild's `RENAME`, and before EF's closing `PRAGMA foreign_keys = 1`, which runs outside a transaction. EF's migrator runs consecutive transactional commands in one transaction and commits it before a transaction-suppressed command, so the rebuilt table and its triggers commit together. **No committed state has a rebuilt table without its triggers.** Tests: `TR7_Triggers_commit_in_the_same_transaction_as_the_rebuild` (no `COMMIT` between the rename and the first trigger; the last trigger before the closing pragma), `TR7_Rebuild_script_creates_triggers_after_the_rebuild`, `TR7_Append_only_triggers_survive_table_rebuild`, `TR7_Table_rebuild_keeps_existing_rows`.
  - **A crash during a migration.** EF Core records a migration by inserting its `__EFMigrationsHistory` row **after** the migration's commands; for a migration that rebuilds a table, that insert runs in its own transaction, after the closing `PRAGMA foreign_keys = 1`. So a crash never leaves a migration recorded with half its commands. It leaves either nothing of the migration, or its committed part (schema change and triggers together) **with no history row: the migration stays unrecorded, and EF runs it again at the next start.** A plain re-run is not safe, for two reasons:
    - commands already applied can fail when run again (a `CREATE TABLE` or `ADD COLUMN` that now exists);
    - since EF Core 9, `Migrate()` takes a lock by inserting a row into `__EFMigrationsLock`. A process that dies mid-migration can leave that row, and every later migration then waits for it indefinitely ([EF Core, SQLite provider limitations](https://learn.microsoft.com/en-us/ef/core/providers/sqlite/limitations)).
    So after a crash the till doesn't re-run on top of the interrupted state: it restores the pre-migration backup, which predates both the partial commands and the lock row, then migrates again. The marker below says when.
  - **"Migration in progress" marker** (completes §4, "Before every migration"). When migrations are pending, startup:
    1. takes the pre-migration backup (§4);
    2. once the backup is complete and closed, writes the marker `migration-in-progress.json` in the data folder ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §5), naming that backup and the target migration, and flushes it to disk;
    3. migrates, then runs the trigger check below;
    4. deletes the marker.
    - **At the next startup, before anything else touches the database** (before the ADR-011 §5 startup backup too), a marker present means the last migration didn't finish: the till checks the backup it names (`PRAGMA integrity_check`), sets the current file aside (never deleted, §4, "Restore"), restores **that** backup, writes a `BackupRestored` audit entry (no actor; cause: interrupted migration), deletes the marker and migrates again. If that backup is missing or fails the check, the till refuses to sell and offers the manual restore (§2 stance).
    - **Why that backup and not the newest one:** the newest file can be a backup of the half-migrated database (the ADR-011 §5 startup backup, taken after the crash), and the Z-close backups are older and miss the sales since. Only the marker says which copy predates the migration.
    - **Why the marker is written after the backup, not before:** a marker then always names a complete backup. A crash during the backup leaves no marker, and the database is untouched because no migration has started.
    - **Restoring loses nothing**, even when the crash came after the last migration succeeded: the till sells only once startup has finished, so no sale is written between the backup and the marker's deletion.
    - A first run (no database yet) writes a marker that names no backup; at the next start, the partial file is set aside and a new one is created. It holds no sale, because migrations run before any sale.
    - A migration that **throws** (not a crash) is handled at once the same way: restore the marker's backup, delete the marker, refuse to sell. What the till does beyond that is the installer ADR's (§4 note, Team review #11).
  - **Startup check: repair, then refuse.** After migrating, `AppendOnly.MissingTriggers(context)` lists the triggers the model expects and the database lacks. Since the triggers commit with the rebuild, a gap no longer comes from a migration crash; it comes from a table marked with no migration after it, a trigger dropped outside the app (an SQLite tool), or a later EF Core version that orders the script differently. On a gap the till:
    1. recreates the missing triggers, in one transaction, with **the same SQL as the generator** (one function builds it for both, so the two can't drift);
    2. writes an `AppendOnlyRepaired` audit entry (no actor; Details: the trigger names). Why: a missing trigger means fiscal rows could have been changed during that window, and the owner and the accountant must be able to see that it happened;
    3. checks again;
    4. only if a trigger is still missing, refuses to sell and offers a restore (same stance as a failed `quick_check`, §2).
    Tests today: `ADR009_Missing_triggers_is_empty_after_migrations`, `ADR009_Missing_triggers_names_a_dropped_trigger`.
  - **Data migrations on append-only tables:** no backfill `UPDATE` and no `DELETE` in a migration, and no `HasData` on an append-only entity (EF turns a changed seed value into `UpdateData` / `DeleteData`, which the triggers reject; the VAT seed runs at startup instead, [[ADR-013 Shop fiscal settings]] §4). A new column on an append-only table is nullable, or NOT NULL with one constant default; past rows are never given computed values. **A correction is a new row** (a dated `VatRate` row, a stock count, a refund).
  - **Down-migrations:** a Down that rebuilds a table recreates the triggers of the tables marked in the previous migration's target model. `TR7_Append_only_triggers_survive_rolling_back_the_rebuild` proves one case: rolling back one rebuild migration, on a table marked in both migrations. Nothing more is claimed. Down is a development tool: **a till never migrates down**; a failed or interrupted migration is undone by restoring the marker's backup.
  - **Limits:** removing `IsAppendOnly()` stops the recreation, and the table's next rebuild drops its triggers for good, so it is a fiscal change and reviewed as one. Only TPH mapping is supported (the marked type's own table); the [[Data Model]] uses no inheritance. The pragmas that make the triggers hold (`recursive_triggers`) are in the §2 note.
  - **Delivery:** Sprint 2's backup task wires the marker, the restore and the repair into startup, with a **partial-apply re-run test** (proposed name `ADR009_Interrupted_migration_restored_from_marker_backup`: a rebuild migration's committed part applied with no history row and a stale `__EFMigrationsLock` row; startup restores the marker's backup, migrates, and ends with the target schema, every trigger, and the rows intact). Until then no till holds real data: every till starts the pilot from an empty database ([[ADR-013 Shop fiscal settings]], follow-up 15).
  - The spike's `TR7_…` and `ADR009_…` tests stay as regression tests when the code moves to `src/Pos.Data`.

### 4. Backups
| When | How | Kept |
|---|---|---|
| **Before every migration** | SQLite online backup API (`SqliteConnection.BackupDatabase`), consistent even in WAL mode. If the migration fails, the till restores the copy and starts the previous version. | Last 5 |
| **At every Z close** (end of day) | Same API, to `…\Pos\backups\` | Last 30 days |
| **Second location** (USB stick, another drive, network folder), set in the settings | The Z close backup is also copied there | Last 30 days |

- *Note 2026-12-03 (Team review #11):* **"starts the previous version" is false.** Velopack has no built-in rollback, and an offline till can't download the old package. What a failed migration does beyond restoring the database copy is decided in the installer ADR, due before the first install on another PC (Team review decision 15).
- *Note 2026-12-03 (Team review R2):* backups at Z close alone leave a shop that never closes a Z without any backup. [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §5 adds a startup backup when the last one is more than 24 h old. **Resolved 2026-12-06** (ADR-011 accepted).
- *Note 2026-12-07 (proposed, fiscal, with the §3 note):* the pre-migration backup is paired with a **"migration in progress" marker**; after a crash or a failed migration, the till restores the backup the marker names, never simply the newest file. Rules in the §3 note of 2026-12-07.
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

*Pending, 2026-12-07:* the dated notes of 2026-12-07 in §2, §3 and §4 are **proposed**. They are fiscal (they decide how append-only is enforced and how a failed migration is undone), so the product owner accepts them only after an overnight wait (earliest 2026-12-08) and the reviewer's second opinion. The accepted text above them is unchanged.
