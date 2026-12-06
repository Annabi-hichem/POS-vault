---
type: learning
adopted: 2026-12-03 (Sprint 0, task 2)
---
# Microsoft.Testing.Platform (MTP), xUnit v3 and coverlet

**What it is.** MTP is .NET's newer test runner, replacing VSTest. With xUnit v3, each **test project is an executable** (`<OutputType>Exe</OutputType>`) that runs its own tests; `dotnet test` starts it and collects the results. **coverlet.MTP** is the coverage extension that plugs into it.

**Why now.** xUnit v3 4.x no longer runs through VSTest on the .NET 10 SDK, so the choice was MTP or an older xUnit. `global.json` switches `dotnet test` to MTP for the whole repo (`"test": { "runner": "Microsoft.Testing.Platform" }`).

## Commands I use (checked 2026-12-06)
```powershell
dotnet test --solution POS.slnx                          # all tests
dotnet test --project tests/Pos.Domain.Tests              # one project
dotnet test --project tests/Pos.Domain.Tests --filter-method "*BR007*"   # one rule: 208 tests
dotnet test --solution POS.slnx -c Release --coverlet --coverlet-output-format cobertura   # as CI
```
With MTP the options go straight after `dotnet test`. The VSTest-era `--filter "FullyQualifiedName~..."` and `--collect:"XPlat Code Coverage"` don't apply.

## Exit codes worth knowing
- `0`: all passed.
- `2`: at least one test failed.
- `8`: **zero tests ran**. We let that fail CI (the `--ignore-exit-code 8` used while there were no tests was removed in task 5), so losing every test can't pass silently.

## Lessons from Sprint 0
- **coverlet adds a reference:** instrumenting the assembly adds a `netstandard` reference. Our architecture test that checks Pos.Domain's references had to allow anything loaded from the framework folder, not a name list.
- **Test names carry the rule:** `BR003_…`, `ADR004_…`. CA1707 (no underscores) is off under `tests/` for that reason, and `--filter-method "*BR007*"` then runs one rule's tests.
