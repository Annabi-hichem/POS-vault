---
type: learning
adopted: 2026-12-20 (Sprint 1, task 9; first use at gate 2)
---
# The sqlite3 tool

**What it is.** SQLite's command-line shell: opens a database file and runs SQL by hand.

**Why now.** Gate 2 check 2 proves that the append-only triggers hold against a hand-written query, not only through EF Core. It also lets me read what the till really stored.

**Install** (not on my PC yet, 2026-12-20): `winget install SQLite.SQLite`, then open a new terminal.

## Commands I use
```powershell
sqlite3 path\to\pos.db
```
```sql
.tables                               -- list tables
.schema Ticket                        -- the table, its CHECKs and indexes
.headers on
.mode column
SELECT * FROM Ticket;
SELECT name FROM sqlite_master WHERE type = 'trigger';
PRAGMA journal_mode;                  -- expect wal
UPDATE Ticket SET Total = 0;          -- expect: refused by TR_Ticket_NoUpdate
.quit
```

## Care
- Only on a **copy** or a test file (`POS_TEST_KEEP_DB=1`), never on a till's live database: a write here skips the app's rules.
- In WAL mode, recent rows may sit in `pos.db-wal`: copy the three files together (`.db`, `-wal`, `-shm`) or close the app first.
