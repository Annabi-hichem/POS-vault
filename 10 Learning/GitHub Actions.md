---
type: learning
adopted: 2026-12-03 (Sprint 0, task 4)
---
# GitHub Actions

**What it is.** GitHub's built-in CI. A workflow is a YAML file in `.github/workflows/`. Each **job** runs on a fresh virtual machine (a **runner**) and executes **steps**: shell commands (`run:`) or ready-made actions (`uses:`). Workflows start on **events** such as a pull request or a push to `main`.

**Why now.** CLAUDE.md says "red = no merge" and "no manual build steps that live only on my PC". Without CI, the rule depends on remembering to run four commands. And since GitHub Free doesn't enforce branch protection on a private repo, CI is the only automatic gate we have.

## Our two workflows
| File | Runs on | What it checks | Why separate |
|---|---|---|---|
| `ci.yml` | `windows-latest`, each PR and each push to `main` | restore (with NuGet Audit) → build (analyzers, warnings as errors) → `dotnet format` → tests with coverage, uploaded as an artifact | Windows because of WPF (ADR-007) |
| `pr-title.yml` | `ubuntu-latest`, when a PR is opened, edited or gets a new commit | the PR title is a Conventional Commit | editing a title re-runs only this one, and Linux minutes are cheaper |

`dependabot.yml` is not a workflow: it tells Dependabot to open one grouped PR a week for NuGet packages (`chore(deps): …`) and one for actions (`ci(deps): …`).

## Settings worth knowing
- **`concurrency` with `cancel-in-progress`:** a new commit on a PR cancels the run it supersedes. On `main` every run is kept, so each commit has its own result.
- **`timeout-minutes: 15`:** a stuck job can't burn the month's minutes. Windows minutes count double on GitHub Free (Team review #61).
- **`fetch-depth: 0`:** clones the full history and tags. Without it, [[MinVer]] sees no tags and every build is `0.0.0-alpha`.
- **`permissions: contents: read`:** the job's token can read the repo and nothing else. `persist-credentials: false` keeps it out of the git config.
- **`global-json-file: global.json`:** CI installs the same SDK as my PC.

## Commands I use
There's no `gh` CLI on this PC, so I work through the web page:
- **PR page → "Checks" tab:** each job and its log. Click a red step to see the error.
- **Actions tab → a run → "Re-run jobs":** for a flaky failure; never just to get green.
- **Run the same steps locally before pushing:** see [[dotnet format]] and `docs/README.md`.

## Lessons from Sprint 0
- **CI passes, but "red = no merge" is still my discipline.** Without branch protection, the merge button works even when CI is red.
- **Merge method is a repo setting, not a workflow:** PRs #1, #4, #5, #6, #7 and the no-violet PR went in as merge commits because "squash only" (task 8) isn't set yet.
