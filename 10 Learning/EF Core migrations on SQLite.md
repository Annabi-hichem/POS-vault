---
type: learning
adopted: 2026-12-07 (Sprint 1, tasks 2–3)
---
# EF Core migrations on SQLite

**What it is.** EF Core compares the C# model with the last migration's saved model (its `.Designer.cs` file) and writes a migration class with the SQL steps between the two. On the till, `Migrate()` runs the migrations the database hasn't seen yet, in order.

**Why now.** CLAUDE.md: schemas change only through migrations, never by hand. Sprint 1 created the till's first schema (`InitialSchema`, PR #14).

## What SQLite changes
- SQLite's `ALTER TABLE` can't drop a CHECK, change a column type or make it NOT NULL. For those, EF **rebuilds the table**: it creates `ef_temp_…`, copies the rows with `INSERT … SELECT`, drops the old table and renames the new one.
- A rebuild drops the table's triggers. That is why `AppendOnlyMigrationsSqlGenerator` recreates the append-only triggers in **every** migration (ADR-009 §3; found by the Sprint 1 spike).
- A rebuild that makes a column NOT NULL fills past NULLs with `IFNULL`: on an append-only table that rewrites fiscal history, so the CI walk forbids it (`ADR009_No_destructive_operation_on_append_only_tables`).

## Files of one migration
- `2026…_Name.cs`: `Up` / `Down`, the operations. Readable; review it.
- `2026…_Name.Designer.cs`: the target model, `[Migration]` and `[DbContext]`. Generated; never edit or delete it (without it EF skips the migration: `ADR009_Every_migration_class_is_discoverable`).
- `PosDbContextModelSnapshot.cs`: the current model; generated.

## Commands I use
```powershell
dotnet tool restore                                                      # dotnet-ef from .config/dotnet-tools.json
dotnet ef migrations add Name --project src/Pos.Data --startup-project src/Pos.Data --output-dir Migrations
dotnet ef migrations has-pending-model-changes --project src/Pos.Data --startup-project src/Pos.Data
dotnet ef migrations script --project src/Pos.Data --startup-project src/Pos.Data   # see the SQL
dotnet ef migrations remove --project src/Pos.Data --startup-project src/Pos.Data   # only if never pushed
```
A pushed migration is never edited: a change is a new migration.
