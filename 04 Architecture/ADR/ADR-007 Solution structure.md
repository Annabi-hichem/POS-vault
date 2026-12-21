---
status: accepted
date: 2026-12-03
---
# ADR-007 Solution structure

## Context
We need a project layout before the first line of code. It has to meet these needs:
- **Fiscal rules** (money, VAT, rounding, refunds, Z report) tested first, with no database, UI or device involved (CLAUDE.md, Tests).
- **Hardware** behind interfaces with simulators, so CI never needs a device ([[ADR-008 Hardware abstraction]]).
- The **till** (WPF host, [[ADR-003 Till platform - Windows desktop with Blazor Hybrid]]) and later the **back office** share the same screens (Razor class library).
- A single offline shop runs the back-office screens **inside the till** ([[ADR-002 Single and multi-store]]).
- Build the smallest structure that holds. The back office web app and the sync API are **not** needed for the MVP ([[MVP Scope]]).

## Options considered
1. **One project** (the till app, with folders): fastest start, but nothing stops fiscal code from calling the database or a device, and tests need the whole app.
2. **Full clean architecture** (Domain, Application, Infrastructure, Persistence, UI, Host, plus contracts): strong separation, but six or more projects for one developer, and most of them would be thin.
3. **Five projects split along real boundaries**: the pure core, each kind of IO (database, devices), the screens, and the host. *(chosen)*

## Decision
Option 3. Projects are created **only when the MVP needs them**:

| Project | Contains | References | Target |
|---|---|---|---|
| `Pos.Domain` | Entities, value types (`Money` in millimes, `Weight` in grams), business rules (VAT, rounding, discounts, refunds, Z report), use-case services (sell, refund, open/close session), and the **interfaces** for storage and devices (ports) | nothing | `net10.0` |
| `Pos.Data` | EF Core `DbContext`, SQLite, migrations, repositories | Domain | `net10.0` |
| `Pos.Hardware` | Device drivers (ESC/POS printer, serial scale, network label-scale adapters, serial scanner) **and their simulators** | Domain | `net10.0` |
| `Pos.Ui` | Razor class library: checkout and back-office screens, resource files FR + EN | Domain | `net10.0` |
| `Pos.Till` | WPF + BlazorWebView host: startup, dependency injection (composition root), configuration, update and backup hooks | all of the above | `net10.0-windows` |

Created later, when a phase needs them: `Pos.BackOffice` (Blazor web app, multi-store) and `Pos.SyncApi` (ASP.NET Core).

**Dependency rule:** `Pos.Domain` references nothing; IO projects reference Domain; only `Pos.Till` knows everything. Project references enforce this, so no extra tooling is needed.

```mermaid
flowchart TD
  Till[Pos.Till<br/>WPF host] --> Ui[Pos.Ui<br/>Razor screens]
  Till --> Data[Pos.Data<br/>EF Core + SQLite]
  Till --> Hw[Pos.Hardware<br/>drivers + simulators]
  Ui --> Domain[Pos.Domain<br/>rules + ports]
  Data --> Domain
  Hw --> Domain
```

**Tests** (`tests/`), one project per source project that has logic:
- `Pos.Domain.Tests` (xUnit): fiscal rules first; every BR-xxx named in a test.
- `Pos.Data.Tests` (xUnit, real SQLite file): repositories, migrations, append-only rules.
- `Pos.Hardware.Tests` (xUnit): byte-exact ESC/POS output, scale protocol frames, label barcode parsing, all against simulators.
- `Pos.Ui.Tests` (bUnit): checkout components.

**Repository layout:** `src/`, `tests/`, `docs/`, `build/`, `Directory.Build.props`, `Directory.Packages.props`, `.editorconfig`, as in CLAUDE.md.

## Consequences
- ✅ Fiscal rules are tested with plain unit tests: fast, with no database or device.
- ✅ Each IO boundary has one home, and its simulator lives next to the real driver.
- ✅ The back office later reuses `Pos.Ui` and `Pos.Domain` without moving code.
- ⚠️ **Exception to "one target framework for all projects" (CLAUDE.md):** WPF requires `net10.0-windows` for `Pos.Till`. All other projects stay `net10.0`. CI runs on a **Windows** runner, because the solution includes a WPF project.
- ⚠️ Use cases live in `Pos.Domain` rather than in a separate Application project. If the domain grows large or the sync server needs different use cases, split it then; that's the real fix, not "maybe later".
- ⚠️ Simulators ship inside `Pos.Hardware`. That's deliberate: they also power a **demo / training mode** on the till.
- *Note 2026-12-03 (D1 review):* `TicketFinalisation` is the only writer of ticket rows; Z close is the second fiscal seam. Replaces the no-op `IFiscalRecorder` idea (Team review #13).
- *Note 2026-12-04 (folders inside the projects, decided by the product owner):* the projects are the split by kind; inside each project, folders go by feature.
  - **Flat inside a feature.** Past about 10 files, split by sub-topic (`Sales/Refunds/`), never by kind (`Entities/`, `Services/`).
  - `Pos.Data` uses the Domain's feature names. `Pos.Ui` folders follow the screen inventory (`Checkout/`, `Products/`, `Register/`…), plus `Shared/` and `Resources/` (`Strings.fr.resx`, `Strings.en.resx`: translations in one place).
  - **Namespace = folder**; one public type per file.
  - **Interfaces live in the Domain feature that needs them**; Data and Hardware implement them. Simulators sit next to the real drivers.
  - **`Pos.Till/Startup.cs` is the only place that wires** Data + Hardware + Ui.
  - Tests mirror src (`<Type>Tests.cs`, rule ID in each test name).
  - `tests/Pos.Domain.Tests/Architecture/` checks the rules: no floating-point type in the Domain public API (BR-003), and Domain references nothing but the base library. *This adds a test to the dependency rule above*, because a project reference alone doesn't stop someone adding one.
  - **No empty folders in advance**; `Users/` only after [[ADR-012 Users roles and permissions]] is accepted.
  - The tree and the rules are also in the repo's `docs/README.md`.
  - *Note 2026-12-07 (Sprint 1 gate 1, question 2, product owner):* Sprint 1 adds `src/Pos.Data` (`net10.0`, references `Pos.Domain` only) and `tests/Pos.Data.Tests`. Feature folders, the same names in `Pos.Domain` and `Pos.Data`: `Fiscal/`, `Sales/`, `Payments/`, `Register/`, `Shop/`, `Products/`; plus `Pos.Data/Migrations/`. The refund joins `Sales/` in Sprint 2 and moves to `Sales/Refunds/` only past about 10 files.
  - *Note 2026-12-07 (product owner OK, 2026-12-07):* `Pos.Domain` gains a **`Users/` folder** holding `PermissionAction` (the matrix's named actions) and `Authorization` (ADR-012 §2). Why now: the Sprint 1 cart and `SaleFinalisation` check the `Authorization` of each discount (ADR-012 §7), so the types are needed before `PermissionService` (Sprint 3). This meets the rule above: `Users/` only after [[ADR-012 Users roles and permissions]] is accepted (2026-12-06). Under "one public type per file", the two types go in two files, `PermissionAction.cs` and `Authorization.cs`. `Pos.Data` gets a `Users/` folder only when it stores users (Sprint 3).
  - *Note 2026-12-08 (Sprint 1 task 6 structure, decided by the product owner: "OK to go as proposed", [[Sprint 1]] Log):*
    - **`Pos.Data/Users/` comes in Sprint 1, not Sprint 3** (this replaces the last sentence of the note above). Why: gate 1 put the `User` table in Sprint 1's first migration (tickets, sessions and VAT rates reference it), so `Pos.Data` stores users from Sprint 1. The rule "a folder only when it is needed" still holds; the need came earlier.
    - **Row classes:** `Pos.Data` maps each table with its own class, suffix `Row` (`TicketRow` → table `Ticket`; the [[Data Model]]'s table and column names unchanged). Why: the Domain's records have no keys and check their values in constructors, and `Payment`, `Product`, `TicketVatLine` already exist in the Domain under those names. Cost: the finalisation (task 7) maps the priced sale to rows.
    - **`Pos.Data` folders:** `Shop/`, `Users/`, `Fiscal/`, `Register/`, `Sales/`, `Payments/`, `Products/` (`Products/` also holds `StockMovementRow`; stock gets its own folder only past about 10 files, rule above), plus `Migrations/`. Cross-feature persistence (`PosDbContext`, the strict enum and UTC converters, the append-only marker) sits at the project root.
    - **`Pos.Domain/Shop/`** is added for `TaxRegime` (ADR-013 §2b), so `Pos.Domain` and `Pos.Data` keep the same feature names.
    - **New Domain enums, none with a 0 member** (an unset value can't pass for a real one; [[Data Model]], Conventions, Enums): `TicketKind` (`Sales/`), `StockMovementKind` and `StockAdjustmentReason` (`Products/`), `TaxRegime` (`Shop/`), `UserRole` (`Users/`).
  - *Note 2026-12-20 (Sprint 3 crash log, product owner OK 2026-12-20):* **`Pos.Domain/Diagnostics/`** holds `ICrashLog`, the interface the screens use to log an error they survive (a failed print); **`Pos.Data/Diagnostics/`** holds `CrashLog`, which writes `logs\crash-YYYY-MM-DD.txt` in the data folder. Why Domain: the screens reach other projects only through Domain interfaces. Why Data: it owns the data folder's layout (ADR-011: the data root holds the database, `backups\` and the logs), and `Pos.Data.Tests` tests it on real files. `Pos.Till` builds it first and logs unhandled errors with it.
- *Note 2026-12-05 (Sprint 0 task 7):* `Pos.Till` targets `net10.0-windows10.0.17763.0` (Windows 10 1809 or later), not plain `net10.0-windows`.
  - **Why:** BlazorWebView's WPF control in .NET 10 (`WebView2CompositionControl`) calls Windows graphics APIs through `Microsoft.Windows.SDK.NET`, which ships only for a Windows 10 target.
  - With `net10.0-windows` the till crashed when the window first showed (FileNotFoundException, found by running it).
  - **Consequence:** Windows 7/8 tills are not supported. WebView2 itself no longer supports them, so this costs nothing new.
  - The other projects stay `net10.0`.

## Status
accepted (decided by the product owner, 2026-12-03)
