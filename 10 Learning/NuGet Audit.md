---
type: learning
adopted: 2026-12-03 (Sprint 0, task 2)
---
# NuGet Audit

**What it is.** A check built into `dotnet restore`. It compares every package the solution uses against the GitHub Advisory Database. A package with a known vulnerability gives a warning: **NU1901** (low), **NU1902** (moderate), **NU1903** (high) or **NU1904** (critical).

**Why now.** A till handles money and sales data, and CLAUDE.md asks for security updates every week. Dependabot opens update PRs, but nothing stops a vulnerable package from being merged in the meantime. Since 2026-12-03, a vulnerable package fails the build (Team review #64).

## Setup in this repo (`Directory.Build.props`)
| Property | Value | Meaning |
|---|---|---|
| `NuGetAudit` | `true` | audit on every restore |
| `NuGetAuditMode` | `all` | also checks **transitive** packages (the ones our packages pull in), not only the ones we name |
| `NuGetAuditLevel` | `low` | reports every severity |
| `TreatWarningsAsErrors` | `true` | so the NU190x warning **fails** the restore, locally and in CI |

`nuget.config` allows only nuget.org, so my PC and CI restore exactly the same packages.

## Commands I use
```powershell
dotnet restore POS.slnx                                  # runs the audit; a vulnerable package fails here
dotnet list POS.slnx package --vulnerable --include-transitive   # which package, which advisory
dotnet list POS.slnx package --outdated                  # what Dependabot will propose
```

## When it fails
1. Read the advisory: which package, and which version fixes it.
2. Raise the version in `Directory.Packages.props` (for a transitive package, add it there as a direct reference at the fixed version), restore, test, and open a `fix(deps):` PR.
3. **Only if no fixed version exists and it blocks unrelated work:** suppress that single advisory with `<NuGetAuditSuppress Include="https://github.com/advisories/GHSA-…" />` in `Directory.Build.props`, with a comment giving the reason and the backlog item that removes it. Never lower the level or turn the audit off.
