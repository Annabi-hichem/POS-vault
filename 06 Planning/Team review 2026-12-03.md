---
status: decided
date: 2026-12-03
---
# Team review 2026-12-03

> Full re-analysis of the project by the agent team (architect, product-analyst, ux-designer, compliance-researcher, test-engineer, devops), then the reviewer.
> **Nothing below is applied.** The product owner approves fix by fix. Only typo-level corrections were made directly (see "Applied directly").
> How it ran: the agent files were created mid-session, and Claude Code loads agents only at session start. So each agent ran as a general-purpose agent following its own file. Tool limits were stated in the brief, not enforced. All six ran read-only and reported no writes.
> About 110 raw findings were merged into the table below. Where two agents disagree, both positions are shown.

## Findings
Severity: **C** critical · **M** major · **m** minor. Owner = the agent whose area holds the fix. Decision = needs the product owner.

### A. Architecture and data
| # | Finding | Evidence | Sev | Proposed fix | Owner | Decision |
|---|---|---|---|---|---|---|
| 1 | The append-only triggers also block legitimate changes: an open ticket, removing a line before payment, a session being closed, a "sent to server" flag | ADR-009 l.27 vs ADR-005 l.13 ("once closed"), MVP l.12 | C | Write fiscal rows **only when final**: ticket, lines, payments and stock movements in one transaction at payment. The cart lives in memory plus a non-fiscal `CartDraft` table. A session = a `SessionOpened` record + its Z record (no UPDATE). Sync state in its own outbox table. | architect | yes |
| 2 | Ticket number format undefined (BR-004), and **a restore can reissue numbers already printed** | BR-004 l.10; ADR-009 l.34/38; CDET art. 135 bis "série continue et ininterrompue" ⚠️ (press) | C | `{Store}-{Till}-{Seq:D8}`: one perpetual, gap-free sequence per till, shared by sales and refunds, assigned at finalisation inside the write transaction. Training mode gets a separate series. After a restore the till refuses to sell until a manager enters the last printed ticket and Z numbers; the restore is written to the audit log. | architect | yes |
| 3 | **BR-010 is self-contradictory:** a "net" grand total goes down on a day where refunds exceed sales | ADR-010 l.65/69 vs BR-010 | C | Two perpetual totals per till, **gross sales** and **refunds** (absolute values), both never decreasing; net = gross − refunds, shown on the Z | architect | yes |
| 4 | "VAT is reversed exactly as charged" is **false for partial refunds**: lines 1000 + 1000 at 19 % → VAT 319 charged; refunding each line separately → 160 + 160 = 320 | ADR-010 l.53 vs BR-007 | M | **Disagreement.** test-engineer: store each line's VAT share at sale time (largest-remainder split of VAT_r), and reverse the stored shares: exact. architect: compute VAT on the refund ticket itself and accept ≤ 1 millime per rate. **Lead recommends test-engineer's option**: one stored column per line; an auditor expects exact reversal. | architect | yes |
| 5 | Refund scope undefined: partial quantity? refund twice? cap? mixed sale + refund ticket? | ADR-010 l.53, MVP l.18 | M | v1: whole lines only, each at most once; amounts from the snapshot (net of the ticket-discount share); a refund is its own ticket; no mixed sale/refund tickets (an exchange = refund + new sale). Partial quantities → backlog. | architect | yes |
| 6 | "Session" vs shift vs day is undefined, and the Z depends on it | Glossary l.6, ADR-010 l.62–63, ADR-009 l.34, Data Model l.15 | M | One session per till per business day = one Z. Cashier changes are logins inside the session. Z allowed with no tickets. A refund counts in the session where it is made. | architect | yes |
| 7 | EF Core rebuilds SQLite tables on many migrations and **silently drops hand-written triggers**; a backfill UPDATE would be rejected | [EF docs #4429](https://github.com/dotnet/EntityFramework.Docs/issues/4429), [SQLite limitations](https://learn.microsoft.com/en-ca/ef/core/providers/sqlite/limitations) | M | Test `BR001_Append_only_triggers_exist_after_all_migrations` on a real file; one shared trigger helper; a named "drop–update–recreate in one migration" exception in ADR-009 | test-engineer | no |
| 8 | **Sprint 0 blocker:** configuration storage, till identity and logging are undecided (the DB path can't live in the DB) | ADR-009 l.18, ADR-007 l.29, BR-004 | M | Bootstrap file `till.json` (DB path, TillId, till code); store and device settings in non-fiscal DB tables; rolling log file under the data folder | architect | yes |
| 9 | EF Core + SQLite conventions unwritten | ADR-009 | M | GUID stored as TEXT; UTC `DateTime` (the provider can't order `DateTimeOffset`); `synchronous=FULL` via a connection interceptor; design-time `DbContext` factory in Pos.Data; `ClearAllPools()` before a restore; keys `ValueGeneratedNever()`; **never sort by GUID v7** (not strictly ordered within a millisecond); sort by Seq | architect | light |
| 10 | **Uninstalling would delete the fiscal database:** Velopack removes `%LocalAppData%\{packId}`, which contains the planned `%LocalAppData%\Pos\data` | ADR-009 l.18; [Velopack uninstall](https://docs.velopack.io/integrating/uninstalling) | C | Data root outside any install root (e.g. `%LocalAppData%\PosData\`), plus a startup guard that refuses a data path under the app's root | architect + devops | yes |
| 11 | No installer ADR; **ADR-009's "starts the previous version" is false**: Velopack has no built-in rollback, and an offline till can't download the old package | ADR-009 l.33, CLAUDE.md l.80; [Velopack downgrade](https://docs.velopack.io/reference/cs/Velopack/UpdateOptions/properties/AllowVersionDowngrade) | M | ADR-011: Velopack, per user. Rollback = restore the DB from the pre-migration backup + keep the previous full package in the data folder and downgrade from it locally; normal fixes roll forward. Spike before the first real install. | architect + devops | yes |
| 12 | Updates can't be served from the private repo without shipping a token to every shop | CLAUDE.md Security | M | Publish only the update packages to a public host (separate public repo or bucket) + a USB/local-folder source; the offline license protects use | devops | yes |
| 13 | The **fiscal-module seam** that ADR-006 relies on is in no ADR | ADR-006 l.36, Legal l.77 | M | `IFiscalRecorder` port in Pos.Domain, called for each finished ticket and Z after commit and before printing; default does nothing. Add to ADR-007. | architect | yes |
| 14 | Training/demo mode has no data boundary: training sales would sit forever in append-only tables and pollute numbers and totals | ADR-007 l.59, ADR-008 l.49 | M | Separate DB file (`pos-training.db`) with simulators; separate number series; permanent on-screen band; receipt "FORMATION – SANS VALEUR FISCALE" | architect | yes |
| 15 | An open, unpaid cart is lost on a power cut (interview 01 reports cuts) | ADR-009 l.22, interview 01 | M | Persist the open cart as a non-fiscal draft; offer "Reprendre le ticket en cours" on restart (same table as #1) | architect | yes |
| 16 | The Data Model draft contradicts accepted decisions and lacks MVP entities | Data Model l.12–17 (Variant, PurchaseOrder, Loyalty; no GoodsReceipt, dated VatRate, snapshot fields, ScaleLabelFormat, outbox…) | M | Second draft after decisions #1–#6 | architect | no |
| 17 | BR-008's wording points to a decimal API (`MidpointRounding` only works on decimal/double) | ADR-010 l.35 vs l.19 | M | One integer function `DivRound(n, d)`: q = n/d, r = n%d; if 2·\|r\| ≥ d, q += sign(n). Can't overflow. | test-engineer | no |
| 18 | BR-009 lacks what a test needs | BR-009, ADR-010 l.50 | M | Shares on line amounts after line discounts; integer shares + largest remainders; **ties to the earliest line**; percent → millimes via BR-008; 0 ≤ D ≤ T. Examples: [3000, 2000, 2000], D = 1000 → [428, 286, 286]; [1000×3], D = 100 → [34, 33, 33]. | test-engineer | light |
| 19 | BR-007 edge cases | BR-007 | M | Group lines by rate value (bp), not by VatRate record; rate 0 → VAT 0; **Z VAT = sum of the tickets' VAT, never recomputed** (2 tickets × 160 = 320, not 319) | test-engineer | yes |
| 20 | Money edges unstated | BR-003 | m | Negatives allowed; `checked` arithmetic (overflow throws); no float/double/decimal in Money's public API | architect | no |
| 21 | Rules decided in ADRs have no BR ID, so no named test is required | ADR-005 l.28, ADR-008 l.35–36, ADR-010 l.31/53/56 | M | Add BR-011 onwards: negative stock warns and never blocks; sale committed before printing; stable weight only, manual weight = manager + audit; embedded-price label; refund from snapshot; cash rounding as its own payment line | product-analyst | no |
| 22 | Open items should be explicitly deferred, not left open | ADR-005 l.30/34–35, licensing brainstorm | m | Sync transport → before the multi-store phase; licensing tech → before the pilot; archiving → backlog with trigger (move to a per-fiscal-year archive file); add a "Compromises" section to the ADR template | architect | yes (confirm) |
| 23 | ADR-007 leaves code homes unstated | ADR-007 l.27; ADR-008 l.21/26; ADR-004 | m | Keyboard-wedge JS in Pos.Ui, with its timing logic in a pure C# class; `[SupportedOSPlatform("windows")]` on the spooler transport; receipt texts via a `IReceiptTexts` port or resources; receipt language = store setting; update CLAUDE.md's Repository line | architect | light |
| 24 | Stale architecture notes | Architecture Overview (diagram, "licensing on server"), Tech Stack l.14, Home "accepted architecture" | m | Redraw the overview (till contains Ui, Domain, Data, Hardware; server dashed as post-MVP); update Tech Stack rows | architect | no |
| 25 | Accepted wording now contradicts later decisions | ADR-001 l.20 (conflicts) vs ADR-005; BR-006 "rounding to be defined"; ADR-006 l.37 "3-decimal quantities"; ADR-008 l.44 "once accepted"; ADR-010 l.92 leaves out A5; ADR-009 l.42 cites a test rule as a production reason | m | Dated notes, never rewriting accepted text | architect | no |

### B. Compliance (Tunisia)
| # | Finding | Evidence | Sev | Proposed fix | Owner | Decision |
|---|---|---|---|---|---|---|
| 26 | **Many target shops may not be VAT-registered.** Interview 01 "doesn't do VAT". | ✅ LF 2026 art. 91 (JORT 148): optional flat-rate tax for turnover ≤ 100 000 DT; ⚠️ Code TVA (unofficial 2016 copy): retailers liable to VAT from 100 000 DT | M | Store setting **"assujetti à la TVA: oui/non"**. If no: no VAT breakdown on the ticket (product rates kept for later). New accountant question. A1/A3 matter only for registered shops. | architect + compliance | yes |
| 27 | Ticket stamp duty is probably **100 millimes per ticket, large stores only** (*grandes surfaces*, multi-department stores, franchisees), declared monthly; still in force | ⚠️ press: [Webdo 28/12/2021](https://www.webdo.tn/2021/12/28/tunisie-une-taxe-de-100-millimes-sur-tout-achat-dans-une-grande-surface/), [L'Économiste 01/02/2022](https://www.leconomistemaghrebin.com/2022/02/01/1er-fevrier-jour-j-du-droit-de-timbre-fiscal-sur-les-achats-dans-les-grandes-surfaces/); ✅ LF 2026 art. 20(7) | M | ADR-010 §8 fits (setting, off by default): fixed amount, outside the VAT base, monthly total in a report. Rewrite Q6 to confirm scope, supérette criteria, refunds, printing. | compliance | after the accountant |
| 28 | VAT rates 19 / 13 / 7 %; the Ministry overview page still shows **18 / 12 / 6 % (stale)**; 13 % being phased out; exempt goods common in grocery | ⚠️ [PwC](https://taxsummaries.pwc.com/tunisia/corporate/other-taxes); [finances.gov.tn overview](https://www.finances.gov.tn/fr/apercu-general-sur-la-fiscalite) | m | Keep dated rates; add an explicit **exempt** rate shown on its own Z line; never cite the stale page | compliance | no |
| 29 | Retention believed **10 years** | ⚠️ secondary source citing CIRPPIS art. 62 | m | No purge or archive of fiscal records within 10 years; history must move when a till PC is replaced; export for the accountant | architect | no |
| 30 | A1–A6 depend on facts not yet known | — | m | A3 depends on whether a ticket is a VAT document and how the accountant files. A1: subsidised/administered prices may need a price locked at the till. A6: use the **NACEF cahier des charges** as the Z reference (download after registering on homologation.nacef.tn); add exempt sales, stamp collected, voids and training counts to the Z. | compliance | yes (register?) |
| 31 | Accountant questions incomplete | Questions for the accountant | M | Add: VAT registration and the flat-rate scheme; Q6 rewritten on the 100-millime duty; numbering continuity (one series per till? training? abandoned tickets?); duplicate marking on reprints (Q5); Q17 + exempt sales, stamp, voids; Q12 + PC replacement. Q7: "un ticket peut-il tenir lieu de facture ?". Mark Q2–Q3 "(phase 2)". Fix the stale "reste à fixer" in the context. | compliance | yes |
| 32 | No no-go for grocery retail; NACEF scope unchanged (on-site consumption); B2C still outside e-invoicing | ⚠️ [La Presse 29/06/2026](https://www.lapresse.tn/?p=4343702); LF 2026 has no retail register provision | m | ADR-006 holds; Q1 still needed before the pilot | compliance | no |
| 33 | Key codes (CDET, Code TVA, CDPF) couldn't be read as PDFs in that run | — | m | Re-run with the PDF extractor the lead set up, to move #27–#29 to ✅ | lead | no |

### C. Product and interviews
| # | Finding | Evidence | Sev | Proposed fix | Owner | Decision |
|---|---|---|---|---|---|---|
| 34 | **No requirement IDs, all MVP module specs empty, no traceability** | 7 module notes are empty templates; Sprint.md/Mockup.md expect IDs | C | Module Spec per module, prefixes SALE, PAY, REG, RCPT, PROD, STOCK, USER, DEV, BAK; `02 Product/Traceability.md`; **v0.1 spec only for the sprint about to start** (table in the product-analyst report: Sprint 1 → Sales + Payments; 2 → Receipts; 3 → Products; 4 → DEV scales; 6 → Register; 7 → Stock; 8 → Users) | product-analyst | yes |
| 35 | MVP has **no opening stock or stock count**, so low-stock alerts are noise from day one | MVP l.20–22; ADR-005 l.16 lists "adjustment" | M | Add opening stock entry + stock count adjustment (manager, audited) to Sprint 7 | product-analyst | yes |
| 36 | **Catalogue onboarding missing**: a shop replacing a POS won't retype hundreds of products | MVP l.11/24; Vision "set up in minutes" | M | CSV import of products/barcodes/prices/VAT; ask catalogue size and export ability in interviews | product-analyst | yes |
| 37 | **Cash drawer** out of scope but designed in (4 agents) | MVP l.33 vs ADR-008 l.21, Users & Roles, Legal l.76 | M | Drawer kick through the printer, audited, in the MVP (one ESC/POS command) | product-analyst | yes |
| 38 | MVP items carry no evidence count; several have n = 0 (quick keys, discounts, card, PIN roles) | MVP l.10–25 | M | Evidence column (interview n/N, fiscal baseline, PO-given); rule: an interview-driven item needs ≥ 2 of 3 shops; review scope after interview 03 | product-analyst | yes |
| 39 | Vision promises what the MVP doesn't deliver | Vision #1 "guided device page", #4 "nothing lost when the power goes", #6 "no dongle" (n = 0 as a pain) | M | #4 → "a recorded sale survives a power cut; UPS in the setup guide" and move the UPS guide into the MVP; #6 marked unvalidated; #1 → device tests (test print, test scan, test weigh) in device settings | product-analyst | yes |
| 40 | **Interview facts embellished downstream** | ADR-009 l.10 "frequent" (record has no frequency); Vision/Backlog "mostly never" (record: "souvent"); MVP "top pain" + a quote not in the record; price evidence came from the old leading question | M | Correct the wording (ADR-009 by dated note); mark the price evidence "n = 1, leading question, re-ask"; add `08 Meetings/Interview synthesis.md`; never edit the record | product-analyst | no |
| 41 | Interview 01 lacks its mandatory fields, which **blocks Sprint 2 and 4 gates** | Record l.8–14 "non relevé"; no label photo | M | Return visit to shop 01: printer and scale plates, a scale label, a receipt from the current software, ~30 shelf tags. Record in Sprint Plan that Sprints 2 and 4 depend on it. | PO | no |
| 42 | No supérette interviewed; Target Users overstates n = 1 ("probably one till", "often touch screen") | Target Users l.19/33 | M | Mark inferences unknown; interviews 02–03 include ≥ 2 supérettes with 2+ tills or employees | product-analyst | no |
| 43 | Interview guide misses what the specs need | Guide l.14–25 | M | Add: catalogue size and export; discounts; refunds; card share; cashier handover and day close; drawer; **Internet access at all**; language read by the cashier (Arabic?); how goods arrive (delivery note, cost); carnet mechanics; accountant's contact; screen size/resolution/touch. Mandatory: power-cut frequency/duration, Internet yes/no, catalogue size. | product-analyst | no |
| 44 | MVP acceptance scenario skips half the scope | MVP l.44–49 | M | Add PIN login, scale-label scan, goods receipt, low-stock alert, X report, backup/restore, and "pull the plug after payment, restart, the ticket is there" | product-analyst | no |
| 45 | Module notes contradict the MVP and ADRs | Products (variants, POs), Payments (vouchers, split), Receipts (email), Users (admin role), Reports (dashboards), Customers ("**GDPR applies**", wrong: Tunisia = law of 2004 / INPDP), Offline Mode marked `validated` with stale questions | M | Each spec gets an "Out of scope" section citing the MVP; refresh Offline Mode | product-analyst | no |
| 46 | Backlog isn't the single "later" list | Backlog has no evidence/trigger columns; MVP keeps its own out-of-scope list | m | Merge into the Backlog with Evidence (n) and Trigger columns; add catalogue import, stock count, price override, barcode label printing, licensing, archiving, Application split, Arabic receipt as image | product-analyst | no |
| 47 | Glossary gaps; "avoir" is an invoice term, not a refund ticket | Glossary l.10 | m | Add ~15 terms (carnet, bon de réception, session, TTC/HT, grand total, PLU, saisie différée…) with an FR column | compliance | no |
| 48 | Stale or inconsistent planning notes | Open Questions l.25–26; README status vocabulary | m | Close answered questions; statuses: proposed/accepted for decisions, idea→done for work | lead | no |

### D. UX
| # | Finding | Evidence | Sev | Proposed fix | Owner | Decision |
|---|---|---|---|---|---|---|
| 49 | Screen inventory misses screens required by the MVP and ADRs | UI-UX l.17–28 vs MVP l.18/24, ADR-008/009/010 | C | Add: Refund; X/Z history; manager override (PIN prompt component); startup failure/restore; training band; store & VAT settings; quick keys | ux-designer | light |
| 50 | The receipt can't be designed yet, and the Mockup template (1366×768 HTML) doesn't fit paper | Legal l.67, Q5; Hardware l.13 | C | Text layout at 32 and 48 columns (58/80 mm), every assumed mention flagged; reprint, refund and training variants | ux-designer | no |
| 51 | Roles and permissions undefined; the owner is often the cashier, so frequent manager prompts would be friction; a broken scale + manager-only manual weight blocks loose-goods sales when the manager is away | Users & Roles l.8 (3 roles) vs MVP l.23 (2); MVP l.16 | M | Permission matrix (action × role); no PIN prompt when a manager is logged in | product-analyst | yes |
| 52 | "≤ 3 interactions" isn't measurable; keyboard/scanner flows unspecified | UI-UX l.7; ADR-008 l.41 | M | Rule: from the last scan to the printed receipt, exact cash ≤ 2 actions, cash with change ≤ 2 + typing the amount, card ≤ 3; a key map in the SALE spec | ux + product | yes |
| 53 | **Amount format inconsistent** ("12,350 DT" vs "12.350 DT/TND") | ux-designer.md l.16; ADR-010 l.44; BR-003 | M | FR "12,350 DT", EN "12.350 TND", symbol after the number; check what .NET `fr-TN` produces | ux-designer | yes |
| 54 | Mockup template states are generic and miss the most frequent ones; "offline (no server)" doesn't apply to the MVP | Mockup.md l.23–30 | M | Per-screen states: barcode not found, invalid label, negative stock warning, print failure after payment, scale timeout, manager override, register not open, cart restored. Add checks: 1024×768, `dir="rtl"`, reduced motion, keyboard-only. | ux-designer | no |
| 55 | Payment details missing | Payments note | M | No split payment in the MVP; card = amount only; quick tender 5/10/20/50 DT; change due by size and weight, not colour | product-analyst | yes |
| 56 | Register-close inputs missing | Cash Register note | M | Blind count with a single total; difference shown after confirming; no selling before the register is opened; Z fits 58 mm | product-analyst | yes |
| 57 | Screen size and touch are assumed, not known | UI-UX l.12; Hardware "Touch screen ❓" | M | Ask in interviews; touch-first with every checkout action also by keyboard | product-analyst | no |
| 58 | Principles omit half of CLAUDE.md's Design section; the online/offline indicator would always say "offline" in the MVP; training mode has no visual rule; the inventory has no traceability columns | UI-UX; Offline Mode l.14 | m | Add the missing lines; show the indicator only when a server is configured; training band (one of the few justified persistent colours); add Req IDs / devices / states columns | ux-designer | no |
| 59 | Showing the mockups conflicts with the guide's "don't present the product" | Guide l.27 | m | A 5-minute **task** at the end of interviews 02–03 ("vendez 1 paquet de café et 750 g de sucre, le client paie avec 20 DT"), noting where they hesitate | ux + product | yes |

### E. DevOps and repository
| # | Finding | Evidence | Sev | Proposed fix | Owner | Decision |
|---|---|---|---|---|---|---|
| 60 | "main is protected / red = no merge" can't be enforced on GitHub Free for a private repo | CLAUDE.md l.46/63; [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) | M | GitHub Pro (≈ USD 4/month, verify), then a ruleset on `main`: PR required, required checks `build` + `pr-title`, no force-push or deletion, no admin bypass | PO | yes |
| 61 | Windows runner minutes count double | [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions); a reported Oct-2026 change is unverified | M | Cancel superseded runs; weekly grouped Dependabot; 7-day artifacts; no installer on PRs; review usage after 2 weeks | devops | no |
| 62 | release-please with the default token triggers no workflows, so tag releases never fire | [release-please-action](https://github.com/googleapis/release-please-action) | M | Fine-grained PAT limited to this repo, 1-year expiry, as a secret | PO + devops | yes |
| 63 | Squash messages must be Conventional Commits | CLAUDE.md l.47–48 | M | Repo setting "squash message = PR title and description" + a PR-title check job | PO + devops | no |
| 64 | PR dependency review, CodeQL and secret scanning aren't available on private Free/Pro | [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features) | M | **NuGet Audit** at restore (warnings as errors = real PR gate); Dependabot alerts + weekly updates; ignore `*.pem *.key *.p12`; reword CLAUDE.md l.63 | devops + lead | yes (CLAUDE.md wording) |
| 65 | **Code signing for an individual in Tunisia**: Azure Artifact Signing not offered here; SignPath and Certum OSS need open source | [Artifact Signing](https://learn.microsoft.com/azure/artifact-signing/quickstart), [SignPath terms](https://signpath.org/terms) | M | Buy nothing now; unsigned while only you install; an individual (IV) certificate with a cloud key (e.g. SSL.com eSigner) before the first install by someone else, after checking Tunisian ID and payment; CLAUDE.md "sign it once the certificate exists" as a named compromise | PO | yes |
| 66 | Line endings depend on each machine; `dotnet format` may pass locally and fail on CI | `git ls-files --eol`; `.gitattributes` | m | `* text=auto eol=crlf` (keep `.githooks/* eol=lf`, add `*.sh eol=lf`), `.editorconfig` `end_of_line = crlf`, renormalize once | devops (lead applies) | no |
| 67 | Hook not executable outside Windows; `core.hooksPath` per clone | `git ls-files -s` mode 100644 | m | `chmod +x` in git; `build/setup.ps1` sets hooksPath and checks the SDK | devops | no |
| 68 | `.gitignore` gaps | `Backup*/` (l.266) would hide `src/Pos.Data/Backup/`; no `*.db*`, `.claude/settings.local.json`, `.claude/worktrees/` | m | Anchor or remove `Backup*/`; add those patterns | devops (lead applies) | no |
| 69 | Build details | — | m | `global.json` pinned to 10.0.1xx (`latestPatch`); TargetFramework in `Directory.Build.props`; MinVer needs `fetch-depth: 0` and tag prefix `v`; release-please type `simple` | devops | no |
| 70 | WebView2 runtime may be missing on older Windows 10 or offline PCs | [WebView2 distribution](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution) | m | Evergreen via the bootstrapper + offline installer on the USB kit + startup check; publish `win-x64` self-contained, no trimming | devops | no |
| 71 | CLAUDE.md and `.claude/agents/` are uncommitted | `git status` | m | One `chore/agent-team` PR (with #68): the first real test of the hook and PR flow | lead | when asked |

### Rejected
| Finding | Why rejected |
|---|---|
| Memory note links `[[user-profile]]` and `[[webview2-desktop-lessons]]` are broken (ux-designer) | Memory links point to each memory's `name` slug, not its file name; both slugs exist |

## Applied directly (typo level)
- ADR-010 §3: intermediate value "995.667" corrected to "995.670" (2 990 × 333 = 995 670; the result 996 was already right).

## Reviewer verdict
### Corrections to the team's findings
- **Wrong or overstated:**
  - **#59** no conflict: the guide forbids presenting the product only "avant la fin".
  - **#8** is a Sprint 1 need, not Sprint 0: Sprint 0 has no database.
  - **#34** overstated: tests are already named after BRs. Write a v0.1 spec only for sprints with screens or devices (2 onward); **no Traceability note**.
  - **#50** is major, not critical: the receipt is blocked by the unknown printer, not by the template.
  - **#26** overstates the evidence: interview 01 l.28 is about VAT on invoices for professionals, not about registration.
  - **#2** must not cite "CDET art. 135 bis" until it's read; the gap-free series stands on its own merit.
  - **#19** is already decided in ADR-010 l.46.
- **Duplicates:**
  - #15 = #1;
  - #49 overlaps #14 and #54;
  - #31 restates #27 and #30;
  - #45 overlaps #46;
  - #64 overlaps #60.
- **Over-engineering, cut back:**
  - **#1:** keep "fiscal rows written once at payment" and "session = opening record + its Z". **Drop the CartDraft table and the outbox** (no sync in the MVP). Voids go to the audit log when they happen.
  - **#4:** **compute VAT on the refund ticket itself (BR-007)**, not stored shares: one rule for every ticket, and a credit note carries its own VAT. The lead's "auditor expects exact reversal" had no source. **The lead accepts this.**
  - **#9:** Sprint 1 coding conventions, not decisions.
  - **#10:** a one-line fix (folder name), not critical today.
  - **#11/#12:** dated correction notes now; the installer ADR and update host before the first install on another PC.
  - **#13:** a no-op `IFiscalRecorder` guesses a shape before the NACEF *cahier* is read. Instead: **one finalisation service as the only writer of fiscal rows** (one line in ADR-007).
  - **#14:** training mode isn't in the MVP; move it to the backlog.
  - **#35:** one "stock adjustment" movement covers opening stock and counts.
  - **#36, #37:** n = 0; decide after interviews 02–03.
  - **#43:** only 5 mandatory fields: tills and employees, hardware plates and label photo, Internet access, catalogue size and export, VAT regime.
  - **#60:** no GitHub Pro now; reword CLAUDE.md as a named compromise.
- **Strong, keep as written:** #3, #5, #7, #17, #18 (examples checked), #21, #40, #41, #65.

### Missed by the team
| # | Finding | Evidence | Fix |
|---|---|---|---|
| R1 | **Restore can't authenticate anyone**: the manager PIN lives in the corrupt database | ADR-009 l.24/38, MVP l.23 | Recovery code kept outside the DB (in `till.json`, or printed at install); restore logged to a file |
| R2 | **Backups depend on closing a Z**, and shop 01 closes the day by hand | ADR-009 l.34–35, I01 l.27 | Also back up at startup when the last backup is more than 24 h old |
| R3 | Nobody owns contacting the accountant, and there's no date, yet A1/A3 drive the Sprint 0 VAT tests | Journal l.16, Sprint Plan l.20 | Product owner calls now (see top actions) |
| R4 | Label-scale PLU push is in the MVP with n = 0 | Hardware l.36, ADR-008 l.61 | Pending decision (c) |
| R5 | Vision #3 ("Z with VAT per rate") weakens if most shops are on the flat-rate scheme | Vision l.25, #26 | Revisit after the accountant answers |
| R6 | About 35 rows say "Decision = yes": the review itself risks stalling the start | this note | Most decisions wait for their sprint (below) |

### Verdict per area
| Area | Verdict | Why |
|---|---|---|
| A Architecture and data | **fix first** (before Sprint 1) | Errors in accepted text: BR-010, ADR-010 l.53, ADR-009 l.18/27/33. None touches Sprint 0. |
| B Compliance | **fix first** (before the pilot) | Accountant not contacted; A1–A6 and Q1 open |
| C Product and interviews | **fix first** (before Sprint 2) | n = 1; evidence embellished downstream (#40) |
| D UX | **fix first** (before Sprints 2 and 5) | Printer unknown; no specs yet |
| E DevOps | **ready** | #63, #64, #66–#69 are Sprint 0 work |
| **Overall** | **Ready for Sprint 0**, once decisions 1–2 are given | |

### Top 5 actions
1. **Before Sprint 0:** approve the method and give your hours per week. Add #17, #63, #64, #66–#69 to Sprint 0.
2. **Now, in parallel:** call the accountant or the tax information centre with Q1, Q14, Q15 (+ refund VAT), the VAT regime / flat-rate scheme, Q5 and a rewritten Q6. A1/A3 before Sprint 1; Q1 before the pilot.
3. **Before Sprint 1:** one proposed decision note covering decisions 7–10 below, plus the #7 trigger test.
4. **Before Sprint 2:** a return visit to shop 01 (#41), then interviews 02–03 with at least 2 supérettes (#42), using the 5 mandatory fields.
5. **This week (about an hour):** evidence hygiene: #40, #42, #38.

**These can wait:**
- **Before the pilot:** #11, #12, #13, #27, #29, #30, #62, #65, #70, the restore guard in #2, R1, R2.
- **At each sprint's kickoff:** #9, #23, #51–#53, #55, #56.
- **Backlog or drop:** CartDraft, Traceability note, NACEF portal registration, GitHub Pro.

## Decisions for the product owner
| # | Decision | Recommendation |
|---|---|---|
| 1 | Working method (Sprint Plan, templates, gates) | Approve, with specs only for sprints that have screens or devices, and no Traceability note |
| 2 | Hours per week, demo date | Give the hours now; set the demo date at the end of Sprint 1 from the measured pace |
| 3 | Overnight wait + second opinion before accepting fiscal, scope or business ADRs | Yes: this review found errors in ADRs accepted the same day |
| 4 | "Revisit if" line in ADR-006 | Yes: if Q1 says retail needs a homologated register, or interviews 02–04 show the shops won't pay market prices |
| 5 | Label-scale PLU push | After the first pilot (n = 0, protocol risk) |
| 6 | Delete `Untitled.canvas` and `00 Inbox/Untitled.base` | Delete (both empty) |
| 7 | Ticket lifecycle (#1, #6) | Fiscal rows written once at payment; cart in memory; session = opening record + Z; one session per till per business day; voids to the audit log |
| 8 | Numbering and totals (#2, #3) | `{Store}-{Till}-{Seq:D8}`, one gap-free series per till; two perpetual totals (gross sales, refunds) |
| 9 | Refunds (#4, #5) | VAT computed on the refund ticket (BR-007); whole lines only, each at most once |
| 10 | Data folder and backups (#10, R2) | Data root outside the install folder; also back up at startup when the last backup is more than 24 h old |
| 11 | Training mode (#14) | Out of the MVP, to the backlog |
| 12 | Stock, catalogue, drawer (#35–#37) | One adjustment movement in Sprint 7; decide import and drawer after interviews 02–03 |
| 13 | VAT-registration setting (#26) | Wait for the accountant; keep the VAT engine either way |
| 14 | GitHub Pro (#60), code signing (#65) | No Pro now (reword CLAUDE.md as a named compromise); adopt #65 as written |
| 15 | Installer ADR (#11, #12) | Write it before the first install on another PC; add the dated correction notes to ADR-009 and CLAUDE.md now |

### Product owner's answer (2026-12-03)
**All 15 recommendations accepted.** Capacity (decision 2): **2–4 h a day, not fixed**, planned at the low end.

Applied the same day:
| # | Where |
|---|---|
| 1 | [[Sprint Plan]] accepted; spec rule added; Sprint 0 scope + #17, #63, #64, #66–#69; Sprint 1 + #7, #8 |
| 2 | Sprint Plan: demo date set at the end of Sprint 1 |
| 3 | `CLAUDE.md` (Decisions) and Sprint Plan rules |
| 4 | [[ADR-006 First business type - grocery and superette]]: "Revisit if" section |
| 5 | [[MVP Scope]], [[Feature Backlog]], [[ADR-008 Hardware abstraction]] (dated note), [[Hardware]] |
| 6 | `Untitled.canvas` and `00 Inbox/Untitled.base` deleted (both held only defaults) |
| 7–10 | Written as [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (**proposed**: accept after the overnight re-read, per decision 3); dated notes on ADR-009 §1/§3/§4 and ADR-010 §7/§9; BR-004 and BR-010 marked under revision; accountant Q18 (refund VAT, A7) |
| 11 | Feature Backlog; MVP out of scope |
| 12 | MVP Scope (stock adjustment in; drawer and import after interviews 02–03); Sprint 7; Feature Backlog; Open Questions |
| 13 | Open Questions; accountant Q19 (VAT registration) |
| 14 | `CLAUDE.md` (named compromise on `main`; signing "once the certificate exists"); GitHub Pro in the Feature Backlog with a trigger |
| 15 | Dated notes on ADR-009 §4 and `CLAUDE.md` (Velopack has no built-in rollback) |
