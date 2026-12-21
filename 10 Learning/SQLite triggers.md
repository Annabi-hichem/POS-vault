---
type: learning
adopted: 2026-12-07 (Sprint 1, task 3)
---
# SQLite triggers

**What it is.** SQL that the database runs itself before or after an `INSERT`, `UPDATE` or `DELETE` on a table. `RAISE(ABORT, '…')` inside it cancels the statement with an error.

**Why now.** Fiscal records are append-only (ADR-005, ADR-009 §3). A trigger refuses an `UPDATE` or `DELETE` even from a hand-written query or another tool, not only through the app.

## In this repo
Each append-only table gets two triggers, created by `AppendOnlyMigrationsSqlGenerator`:
```sql
CREATE TRIGGER TR_Ticket_NoUpdate BEFORE UPDATE ON Ticket BEGIN SELECT RAISE(ABORT, '…'); END;
CREATE TRIGGER TR_Ticket_NoDelete BEFORE DELETE ON Ticket BEGIN SELECT RAISE(ABORT, '…'); END;
```
- A table is marked with `IsAppendOnly()` in its mapping; every migration recreates the triggers, because a table rebuild drops them ([[EF Core migrations on SQLite]]).
- `PRAGMA recursive_triggers = ON` (set on every connection, `PosSqlite.cs`): without it, `INSERT OR REPLACE` replaces a row **without** firing the `DELETE` trigger.
- At startup the till checks `AppendOnly.MissingTriggers` and recreates any missing trigger (ADR-009 §3).

## Limits
- `DROP TABLE` fires no `DELETE` trigger; a migration could still damage a table. The CI walk (`MigrationRules`) covers that.
- Anyone with the file and a SQLite tool can drop the trigger itself. Triggers stop mistakes and casual edits, not a determined attacker.

## Commands I use
```sql
SELECT name, tbl_name FROM sqlite_master WHERE type = 'trigger';   -- list triggers
UPDATE Ticket SET Total = 0;                                       -- must fail: append-only
```
