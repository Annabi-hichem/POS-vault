---
type: sprint
status: done
start: 2026-12-03
end: 2026-12-06
---
# Sprint 0: walking skeleton

## 1. Goal and scope
- **Goal (one sentence):** an empty till window starts from a repo whose CI goes green on Windows, with the fiscal value types tested first.
- **Scope:** ADR-007 (only the projects Sprint 0 needs); tests for BR-003, BR-006, BR-007 and BR-008; Team review items #17, #61, #63, #64, #66–#69.
- **Not in Sprint 0:**
  - `Pos.Data` (Sprint 1) and `Pos.Hardware` (Sprint 2): ADR-007 creates projects only when the MVP needs them;
  - release-please, the installer and signing (before the first release or install elsewhere);
  - BR-009 discounts (Sprint 1).
- **Definition of Done** (CLAUDE.md): merged through a green PR · tests cover the new behaviour · FR + EN texts in resource files · docs updated (ADR, `docs/`, vault) · change-log entry from the commit message.

## 2. Tasks
Capacity: 20 h per sprint, of which **14 h planned** ([[Sprint Plan]]). These are first estimates, so expect them to be off; Sprint 0's actual hours calibrate Sprint 1.

| # | Task | PR (branch) | Owner | Est. (h) | Actual (h) |
|---|---|---|---|---|---|
| 1 | Commit `CLAUDE.md`, `.claude/agents/`; `.gitignore` gaps: `*.db*`, `.claude/settings.local.json`, `.claude/worktrees/`, anchor `Backup*/` (#68). First real test of the hook and the PR flow. | `chore/agent-team` | lead | 0.5 |  |
| 2 | **Build config:** `global.json` (SDK 10.0.4xx, `latestPatch`; tests on Microsoft.Testing.Platform); `Directory.Build.props` (nullable, warnings as errors, analyzers `latest-recommended`, `net10.0`, MinVer with tag prefix `v`, NuGet Audit as an error, #64); `Directory.Packages.props`; `.editorconfig` (`end_of_line = crlf`); `.gitattributes` `eol=crlf` + `*.sh eol=lf`, then renormalize once (#66); hook marked executable in git and `build/setup.ps1` that sets `core.hooksPath` and checks the SDK (#67, #69) | `chore/build-config` | devops | 2 |  |
| 3 | **Solution:** `POS.slnx`; `src/Pos.Domain`, `src/Pos.Ui`, `src/Pos.Till` (`net10.0-windows`), `tests/Pos.Domain.Tests` (xUnit); project references follow ADR-007's dependency rule | same PR as 2 | lead | 1 |  |
| 4 | **CI** (`.github/workflows/ci.yml`, `windows-latest`): restore, build, `dotnet format --verify-no-changes`, tests with coverage; cancel superseded runs (#61); `fetch-depth: 0` for MinVer (#69); PR-title check for Conventional Commits (#63); `dependabot.yml` weekly, grouped | `ci/pipeline` | devops | 2.5 |  |
| 5 | **Failing tests first**, named after their rules: `Money` in millimes (BR-003), `Weight` in grams (BR-006), integer `DivRound` half away from zero, with negatives and no overflow (BR-008, #17), VAT extracted per rate (BR-007, ADR-010 examples, assumptions A1/A3 named in the tests) | `feat/fiscal-value-types` | test-engineer | 2.5 |  |
| 6 | **Domain code** until the tests are green: `Money`, `Weight`, `VatRate` (basis points), `DivRound`, VAT extraction. No `decimal` or `double` in fiscal code. | same PR as 5 | lead | 2.5 |  |
| 7 | **Till window:** WPF + BlazorWebView showing one Razor page from `Pos.Ui`, its title **"Millime"** from FR + EN resource files (product name only where users see it; code names stay `Pos.*`); repo `README.md` with the product name and build steps; `try/catch` in `Main`; dispose the WebView and exit cleanly on close; a clear message if the WebView2 runtime is missing | `feat/till-skeleton` | lead | 2 |  |
| 8 | **Repo settings (you, on GitHub):** allow **only** squash merging, default message = PR title + description (#63); automatically delete head branches; Dependabot alerts on | done 2026-12-06 (Dependabot alerts and security updates on, checked by the product owner) | product owner | 0.25 |  |
| 9 | **Learning notes** in `10 Learning/`: GitHub Actions, MinVer, NuGet Audit, `dotnet format` (CLAUDE.md, Learning) | — | lead | 1 |  |
|  | **Total** |  |  | **14.25** | **≈ 15** (product owner, 2026-12-06; total only, not split per task) |

Each PR stays under 400 changed lines. The order follows the dependencies: CI needs a solution to build, and the tests need the test project.

*Change at start (2026-12-03):*
- Tasks 2–4 go in **one PR**, `chore/build-and-ci`: CI needs the solution, and that PR then proves CI itself, so no stacked PRs.
- `Pos.Ui` is created in task 7, the first task that uses it (ADR-007: projects only when needed).
- No `gh` CLI on this PC: the lead pushes, and the product owner opens each PR from the link GitHub prints.

## Log
- 2026-12-03: task 1 pushed as `chore/agent-team` (commit 420429b). Tasks 2–4 started by devops.
- 2026-12-03: PR #1 merged (ea73f37), as a **merge commit**, not a squash: the repo still allows all three methods. Not rewritten (pushed history stays); task 8 now restricts merging to squash. Branch deleted.
- 2026-12-03: `/code-review` on the branch left the working tree on `chore/agent-team` while devops was writing; moved the uncommitted work to `chore/build-and-ci` recreated from `main` (trees identical, nothing lost). Lesson: no branch review while an agent writes in the repo.
- 2026-12-03: tasks 2–4 pushed as `chore/build-and-ci` (a5ca8a2, 14 files, +325 lines). All checks pass locally. Changes from the plan:
  - tests run on **Microsoft.Testing.Platform**, with coverage from coverlet.MTP, because xUnit v3 4.x no longer runs through VSTest on the .NET 10 SDK;
  - the PR-title check is its own workflow on Ubuntu;
  - `nuget.config` allows only nuget.org;
  - CA1707 is off under `tests/`, so test names like `BR003_…` are allowed.
- **For task 5:**
  - remove `--ignore-exit-code 8` from the test project, so losing all tests fails CI again;
  - run `dotnet format` before committing, because files written with LF fail the format check locally.
- 2026-12-03: task 5 done by test-engineer: 304 failing tests (BR-003, 006, 007, 008), checked against a throwaway stub so the red is real. `--ignore-exit-code 8` removed.
- 2026-12-04: **folder structure decided** by the product owner: feature folders inside each project, flat inside a feature (dated note in [[ADR-007 Solution structure]], repo `docs/README.md`). Also decided:
  - `VatRate` must not be changeable through a `with` expression;
  - .NET plugins `dotnet` and `dotnet-test` are installed by the product owner; we stay on xUnit (refuse any framework or test-platform switch a plugin suggests); `dotnet-data` and `dotnet-blazor` rank below the ADRs;
  - mockups: no Figma; static HTML at 1366×768 and 1024×768 with impeccable; Playwright MCP from Sprint 2, for mockups only.
- 2026-12-04: task 6 written locally on `feat/fiscal-value-types`:
  - six types in `src/Pos.Domain/Fiscal/`, one per file;
  - `VatRate.BasisPoints` is get-only, so `with` doesn't compile, plus a test for it;
  - `Architecture/` tests: no floating-point type in the Domain API, Domain references only the base library. The old Fiscal-only API test moved there and covers the whole Domain. `netstandard` is allowed: coverlet adds it when it instruments the assembly.
  - Local CI sequence green: build, format, **308/308 tests**, 100 % line and branch coverage; the report has the real source paths.
  - Waiting for the product owner's go to commit and push.
- 2026-12-04: tasks 5–6 merged.
  - **PR #4** (`3b8dfea`) was merged before the two `/code-review` fixes reached it. Those fixes went in with **PR #5** (`a4c3fd0`), from the same branch, together with two more fixes from a review of the fix commits.
  - Review findings fixed: `Money` implements `IComparable<Money>` (`Max`/`Order` crashed); the dependency test checks the framework folder, not a `System.*` name; ADR status kept out of code comments.
  - Not changed: `Weight` comparison (no need yet); `IConvertible` leak (made-up case).
  - Both PRs went in as **merge commits** again: task 8 (squash only, auto-delete branches) is due **before the next PR**.
  - 309 tests.
- 2026-12-05: **task 7 written locally**, after the product owner validated its structure:
  - `Pos.Ui` (Razor library: `Routes`, `Shared/MainLayout`, a temporary `Welcome/WelcomePage`, `Resources/Strings.resx` French as the default plus `Strings.en.resx`);
  - `Pos.Till` (WPF host: `Program.cs` with try/catch, `MainWindow` with BlazorWebView, `Startup.cs`);
  - `Pos.Ui.Tests` (FR/EN keys match, no empty text: ADR004 tests);
  - a root `README.md`.
  - **Found by running it:** `Pos.Till` must target `net10.0-windows10.0.17763.0`. With plain `net10.0-windows` the window crashed on first show (the .NET 10 BlazorWebView control needs the Windows SDK projection). Dated note in [[ADR-007 Solution structure]].
  - **Fixed:** the close path (WPF refused `Close()` during the closing event).
  - **Checked by script:** FR and EN titles and page, exit code 0, no WebView2 process left. Gate 2 checks 4 and 5 still to be run by hand.
  - **Named compromises:**
    - the language comes from a `--culture` argument until `till.json` (Sprint 1);
    - no crash log until logging (Sprint 1, Team review #8);
    - WebView2's data folder sits next to the exe; it moves under the data root with the installer.
  - 312 tests; build, format and tests green.
- 2026-12-05: task 7 pushed (`2fac95b`) and CLAUDE.md team model (`02c384a`); both PRs opened by the product owner, heads checked.
  - `/code-review` on the till: 2 "important" close bugs (fatal path through `Application.Shutdown`, double click on X). **Neither reproduced**: injected a fatal error and sent double closes on the original code; every run exited cleanly with no WebView2 process left (WebView2 exits with its host). Not changed (a fix starts with a failing reproduction).
  - Fixed locally, waiting for the go: `CurrentCulture` now follows `--culture` (amounts and dates would have followed the PC's region); Router NotFound text from the resources; Directory.Build.props comment and the Architecture Overview node name the new TFM.
  - Left as named compromises: no `AppDomain` handler or crash log (logging, Sprint 1); `--culture` parsing and `<html lang>` (till.json, Sprint 1).
- 2026-12-06: review fixes pushed to PR 2 (`eb5eb1c`); CLAUDE.md no-violet rule as `docs/no-violet` (`075193c`), merged as `1ea2012`, **again a merge commit, not a squash**: task 8 is still open. PR 1 and PR 2 test-merge cleanly onto the new `main`.
- 2026-12-06: **task 7 merged** (PR #7, `5d9fb61`) and the CLAUDE.md team model (PR #6, `35d4bea`), both as merge commits. Branches deleted locally and on GitHub; `main` = `35d4bea`.
- 2026-12-06: **task 9 done**: five notes in `10 Learning/` ([[GitHub Actions]], [[MinVer]], [[NuGet Audit]], [[dotnet format]], [[Microsoft Testing Platform]]), each command run on this repo first. Found while writing: `MinVerVerbosity` takes `normal`, not `info`; the repo's `docs/README.md` still says `Strings.fr.resx` and `net10.0-windows` (fix on a `docs/` branch).
- 2026-12-06: **Gate 2 passed**, all six checks (table in §4). Check 1 left an empty local commit on `main`; the lead's `git reset --hard` was refused by a permission check, so the product owner ran it. Checks 2–3 used test PR "update stuff" on `chore/gate2-check`, closed unmerged and the branch deleted. **Sprint 0 closed.**

## 3. Gate 1: before code
| # | Question | Options | Recommendation | Answer (product owner, date) |
|---|---|---|---|---|
| 1 | Estimates in hours instead of days ([[Sprint Plan]], proposed) | hours / days | **Hours**: one of your days can be 2 h or 4 h | Hours (2026-12-03) |
| 2 | Where ADRs live once code exists (CLAUDE.md says `docs/`, but all 11 are in the vault) | copy them to `docs/adr/` / keep them in the vault / new technical ADRs in `docs/adr/` | **Keep them in the vault; `docs/` gets only a README and build instructions.** Two copies would drift apart. Reword CLAUDE.md accordingly; revisit if a second contributor joins. | Keep in the vault; CLAUDE.md reworded (2026-12-03) |

## 4. Gate 2
*Reworded 2026-12-04 to match what we do: the first two items apply to **every PR before its merge**; the table is run **once, at sprint end**. Checks 1 and 3 can run on the next PR; 4 and 5 need task 7.*
- **Every PR, before merge:**
  - CI green;
  - `/code-review` done, then the product owner's review;
  - before merging, the PR's last commit is the one the lead announced.
- **Once, at sprint end:** the checks below, run by hand.

| # | Action | Expected result | OK? |
|---|---|---|---|
| 1 | `git push origin main` on purpose | the pre-push hook refuses it | ✅ 2026-12-06: « pre-push: direct push to main refused », exit code 1; GitHub `main` unchanged |
| 2 | PR with a badly formatted file | CI red at the format step | ✅ 2026-12-06: restore and build green, `dotnet format --verify-no-changes` red (« WHITESPACE … Gate2Check.cs(6,5) »), tests skipped. Test PR "update stuff", closed unmerged |
| 3 | PR titled "update stuff" | the PR-title check fails | ✅ 2026-12-06: « PR title must be a Conventional Commit … » on the same PR. Also seen: "Squash and merge" is the only merge option (task 8) |
| 4 | Run the till | the window opens with the FR title; closing it leaves no process running | ✅ 2026-12-06: « Millime – Caisse »; no `Pos.Till` process after you closed it |
| 5 | Switch the UI language to EN | the title changes to English | ✅ 2026-12-06: « Millime – Till » (`--culture en`) |
| 6 | Local tag `v0.0.1` (never pushed), build, then delete the tag | the build reports version 0.0.1 (MinVer) | ✅ 2026-12-06: « MinVer: Calculated version 0.0.1 », tag deleted |

## 5. Bilan
*Written 2026-12-06 by the lead; your corrections welcome.*
- **Goal met:** the « Millime » window starts in FR and EN from a repo whose CI (restore, build, format, 312 tests with coverage) runs on a Windows runner, and the fiscal value types were tested first (304 failing tests before any domain code).
- **Done:** tasks 1–9 (PR #1–#7); Gate 2 passed, all six checks (2026-12-06).
- **Carried over:**
  - `docs/README.md` still says `Strings.fr.resx` and `net10.0-windows` (a `docs/` branch);
  - named compromises moved to Sprint 1: `till.json` replaces `--culture`; logging and a crash log. *Note 2026-12-07: moved again, to **Sprint 2**, at Sprint 1 gate 1 (the till first needs settings and a log there; [[Sprint 1]], "Moved out").*
- **Estimate vs actual (h):** 14.25 estimated, **≈ 15 actual** (+5 %, product owner's total; not split per task). Hour estimates held for the first sprint, so Sprint 1 keeps 14 h planned of 20 h capacity. Not counted: the design and decision work that ran beside the sprint (ADR-011 to 014, research, mockups). If it continues during Sprint 1 it eats the same 20 h; that is the first thing to measure at Sprint 1's end.
- **What went wrong:**
  - PRs #1–#7 went in as **merge commits**, because task 8 (squash only) came last. It should have been first: a repo setting costs minutes and every PR before it is a permanent exception in `main`'s history.
  - PR #4 was merged before its review fixes reached it (they went in with PR #5). Fixed since by the rule "the PR's last commit is the one the lead announced".
  - A `/code-review` on a branch moved the working tree while devops was writing (log 2026-12-03). Rule since: no branch review while an agent writes in the repo.
  - No `gh` CLI: the product owner opens every PR by hand. Cheap to fix if wanted (backlog, not urgent).
- **What went well:**
  - tests first caught real issues (a `with` expression on `VatRate`, `Money` comparison);
  - running the till found the WebView2 target framework problem that no build or test showed;
  - two "important" review findings were checked by reproduction first and not changed when they didn't reproduce.

## 6. Team retro
*Sprint 0 used devops and the test-engineer for code; the other agents worked on the design block beside it. Full team retros are due at the end of Sprints 1 and 2 (CLAUDE.md).*

| Agent | Got wrong | Did well | Instruction to adjust |
|---|---|---|---|
| devops | LF line endings in written files failed the local format check (log 2026-12-03) | CI, MinVer, MTP move found and documented; all checks green first time on CI | Run `dotnet format` before handing over (already in its brief) |
| test-engineer | — | 304 failing tests named after BR IDs, red checked against a stub | — |
| lead | merge order (task 8 last); wrote in other teams' folders on 2026-12-06 (ADR-013 line, BR notes), caught by the reviewer | reproduction before fixing review findings | ADR and Domain edits go through their owning agent, even one line |
| architect, compliance, product analyst (design work) | cited other notes by line number, which went stale after each round; wrote some recommendations as decisions (caught by the reviewer twice on 2026-12-06) | complete deliveries in one round; honest grading of sources | Briefs now say "cite sections, never lines" and "a recommendation is marked as one until the product owner decides" |
| reviewer | — | found real gaps every round (seed rate, BR collision, decisions written as made) | — |

## 7. Retro
- 👍 
- 👎 
- 🔧 
