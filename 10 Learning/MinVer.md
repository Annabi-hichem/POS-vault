---
type: learning
adopted: 2026-12-03 (Sprint 0, task 2)
---
# MinVer

**What it is.** A NuGet package that sets the build's version from **git tags**. It finds the latest tag reachable from the current commit (ours start with `v`, e.g. `v1.2.0`) and counts the commits since then, the **height**. Nothing is stored in a file.

**Why now.** CLAUDE.md: "SemVer computed from git tags (MinVer); no hand-edited version numbers." Installing it on day one means every build already has a traceable version. A release is then just `git tag v0.1.0` followed by the release workflow, and release notes come from the Conventional Commit messages (release-please, later).

## How the version is computed
| Situation | Version |
|---|---|
| No tag yet (today) | `0.0.0-alpha.0.{height}`. Checked 2026-12-06: `0.0.0-alpha.0.8` |
| On a tagged commit `v1.2.0` | `1.2.0` |
| 3 commits after `v1.2.0` | `1.2.1-alpha.0.3`: the next patch, marked pre-release |

## Setup in this repo
- **`Directory.Packages.props`:** MinVer is referenced for every project.
- **`Directory.Build.props`:** `MinVerTagPrefix` is `v`.
- **CI:** `fetch-depth: 0`, otherwise the clone has no tags (see [[GitHub Actions]]).

## Commands I use
```powershell
# See the version MinVer calculates (the valid levels are quiet, minimal, normal, detailed, diagnostic; not "info")
dotnet build src/Pos.Domain -p:MinVerVerbosity=normal

# Sprint 0 gate 2, check 6: tag locally, build, then delete the tag. Never push it.
git tag v0.0.1
dotnet build src/Pos.Domain -p:MinVerVerbosity=normal   # expect "Calculated version 0.0.1"
git tag -d v0.0.1
```

## Rules
- A tag is a **release**: it goes on `main`, only for a real release, and is never moved or deleted once pushed.
- The version is never typed by hand anywhere (csproj, installer, About screen); everything reads MinVer's.
