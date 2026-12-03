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

## Status
accepted (decided by the product owner, 2026-12-03)
