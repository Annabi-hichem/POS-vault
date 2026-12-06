---
type: learning
adopted: 2026-12-03 (Sprint 0, task 2)
---
# dotnet format

**What it is.** The SDK's formatter. It reads the rules in `.editorconfig` and either fixes the files or, with `--verify-no-changes`, only reports what it would change and exits with an error. It has three parts:
- `whitespace`: indentation, spaces, line endings;
- `style`: code-style rules (`var`, braces, `using` placement…);
- `analyzers`: fixes from third-party analyzers.

Plain `dotnet format` runs all three.

**Why now.** CLAUDE.md: "`.editorconfig` is the style source; `dotnet format --verify-no-changes` must pass." A style rule checked by CI is never argued about in a review, and diffs show only real changes.

## Commands I use
```powershell
dotnet format POS.slnx                                   # fix everything before committing
dotnet format POS.slnx --verify-no-changes               # what CI runs: fails if anything would change
dotnet format whitespace POS.slnx                        # only whitespace and line endings (fast)
```

## Lessons from Sprint 0
- **Line endings:** files written with LF (Unix) fail the check, because `.editorconfig` and `.gitattributes` say CRLF. Run `dotnet format whitespace` after creating files outside Visual Studio.
- **It doesn't cover everything:** `.razor` and `.resx` files aren't formatted by it. Git still normalizes their line endings on commit (`.gitattributes`), which is why git prints "LF will be replaced by CRLF".
- **Style vs build:** `EnforceCodeStyleInBuild` makes `dotnet build` report style rules too, so most problems show up in Visual Studio before `dotnet format` runs.
