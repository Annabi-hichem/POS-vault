---
type: sprint
status: accepted (gate 1 passed 2026-12-20; beta goal decided the same day, B4 proposed until 2026-12-21)
start: 2026-12-20
end: 2027-01-17
---
# Sprint 3: the friend's demo, then what it teaches

*Drafted by the lead 2026-12-20 from the [[Sprint 2]] §4 outline. Sprint 2 closed the same day (#29 merged as `6fc0ba2`).*
*Started 2026-12-20, not 2027-01-04 (product owner): the holidays give about two weeks before the 2027-01-10 visit. Scope and end date unchanged; order: crash log, demo build, « Comment tester » sheet, rehearsal.*

## 1. Goal
- **First week:** on **2027-01-10**, the demo build runs on the friend's shop PC. The same visit collects the shop's hardware and working facts. If the demo crashes, we can read why.
- **Second week:** the till keeps its own `till.json`, and the first beta task starts: the real printer (§3).

## 2. Gate 1
**You** marks your decision. The other rows are the lead's plan; say if you want them changed.

| # | Item | Recommendation, and why | Est. (h) | Decision |
|---|---|---|---|---|
| 1 | **Crash log** | **Write to `logs\crash-YYYY-MM-DD.txt` in the open data folder:**<br>• unhandled exceptions (dispatcher, app domain, unobserved tasks);<br>• the exception `PrintReceiptAsync` swallows, with the ticket number;<br>• each entry has the UTC time, app version, type, message and stack; never a cashier or customer name.<br>The screen keeps « imprimante non connectée »: for the cashier the outcome is the same (no receipt).<br>**A small `CrashLog` class, not Serilog.** Why: a crash log writes rarely, so one file per day needs no rolling, sinks or configuration. Named compromise: we adopt `ILogger` + Serilog when the app needs ordinary logging (trigger: the sync API or the real printer, backlog). | 1 | **Yes (2026-12-20):** small class |
| 2 | **Demo build packaging** | **Unsigned, self-contained zip; no installer, no auto-update.**<br>• The zip holds a `Millime démo.cmd` that starts the till with `--demo`.<br>• It is built by `build/publish-demo.ps1` and by a manual GitHub Actions job that uploads the zip (CLAUDE.md: no build step only on my PC).<br>Why: it's a test copy for one friend, not a release. A certificate and the installer ADR cost days and don't change what the friend sees. SmartScreen warns once; the sheet says what to click.<br>Named compromise: CLAUDE.md says "signed before the first install by someone else", and this build breaks that. The real fix (certificate, installer ADR) stays before the first shop. | 2 | **Yes (2026-12-20);** CLAUDE.md exception merged as #30 (`325c5bc`) |
| 3 | **« Comment tester » sheet** | **One page in French, an HTML file in the zip** (it opens in any browser). It covers:<br>• unzip;<br>• the SmartScreen click;<br>• start the demo;<br>• scan or type the codes printed on the sheet;<br>• pay in cash and read the receipt window;<br>• where the crash log is;<br>• how to start over;<br>• three feedback questions.<br>Its source lives in `build/demo/`. | in 2 | **Yes (2026-12-20);** text validated by the product owner 2026-12-21, plus two changes the same day (« Cliquez (ou touchez) »; send the log before deleting the folder); laid out the same day (one A4 page, the 8 codes as EAN-13 barcodes at full width), branch `docs/comment-tester-sheet` |
| 4 | **Starting the demo over** | **No reset feature.** The sheet says: close the till, then delete `%LocalAppData%\PosDemo`. Why: a reset command is code that one day could point at the wrong folder. On the friend's PC no real data exists, so deleting a folder by hand risks nothing. | 0 | **Yes (2026-12-20)** |
| 5 | **Rehearsal** | **In Windows Sandbox, not a new Windows account.** Why: .NET is installed for the whole machine, so a new account still has it and can't prove the build runs without .NET. Sandbox is a clean Windows with nothing installed. If WebView2 is missing there, the rehearsal also tests our « WebView2 manquant » message. Windows 11 Pro includes Sandbox; turning it on is a Windows feature and needs one restart. *Checked 2026-12-21:* the Sandbox has no WebView2 runtime; the till showed « WebView2 manquant » as designed. | in 2 | **Yes (2026-12-20):** Sandbox; you turn it on |
| 6 | **Demo on 2027-01-10** | **Keep the date, at the friend's shop, on the PC the shop will use** (supervisor, 2026-12-20). The same trip is the discovery visit: [[Shop visit checklist - friend's shop]]. The scope is code-complete; only items 1–5 remain (≈ 3 h). The lead turns what the visit finds into the beta plan. | — | **Yes (2026-12-20)** |
| 7 | **`till.json` and the `--demo` safety line** | **After the demo, together.** `till.json` marks a set-up shop till (ADR-009, written once, last). Once it exists, the till refuses `--demo`, so a shop till can never sell into the demo database.<br>Why after: before `till.json` exists, no shop till exists, so the safety line has nothing to check. | 1 | — |
| 8 | ADR-009 §3 rules (b) and (c) in the CI walk | Accepted 2026-12-20; after the demo. | 1 | — |
| 9 | Sprint 2 backlog | The product analyst files the [[Sprint 2]] §7 lines into the Feature Backlog (one agent round). | — | — |
| | **Planned** | 5 h of 14; the rest is planned after the visit, toward the beta (§3) | **5** | |

## 3. New goal after the demo: a beta in the friend's shop
*Decided by the product owner 2026-12-20, after the lead's and the supervisor's advice.* This pulls the pilot (after Sprint 8) forward and narrows it. Sprints 4 onward are re-planned from the visit.

| # | Decision | Answer |
|---|---|---|
| B1 | The friend uses a narrow beta for real in their shop, **alongside their current method**: our till does the work, and the daily Z total is copied into their current book or tool, which stays the legal record until the accountant answers | Yes (2026-12-20) |
| B2 | Beta scope, in this order: (1) **printer** from the Windows printer list, a profile per printer (58/80 mm, code page, cutter, drawer kick), a test page, a Windows-driver fallback (an ADR-008 note first); (2) **backup**: the pilot-gate restore tests plus a daily copy off the PC; then products (spreadsheet import plus an add/price screen), scale **labels** read by the scanner (no talking to the Wi-Fi scale), cash drawer through the printer, cancel the last ticket plus a simple refund, Z on screen and printed, shop settings in one file, crash log, written fallback. Left out: users/PIN, stock, sending prices to the scale (PLU), fiscal export, signed installer | Yes (2026-12-20) |
| B3 | The beta ships as an **unsigned zip plus an update script**, no installer, data kept in `%LocalAppData%` apart from the program; a written exception to the CLAUDE.md signing and installer rule, as for the demo zip. Real fix: certificate and installer ADR before the first shop after the beta | Yes (2026-12-20); CLAUDE.md exception merged as #30 |
| B4 | The receipt carries **no « bêta / non fiscal » mark**. Fiscal rule: so the VAT lines must be right from the first real customer, which makes accountant questions Q1a, Q24a and Q30 a beta gate | **Proposed;** your yes given 2026-12-20, accepted on **2026-12-21** at the earliest (overnight wait) |
| B5 | **WebView2: the shared Evergreen runtime, never an embedded Fixed Version copy.** Why: Microsoft recommends Evergreen; a Fixed Version copy weighs hundreds of MB and never updates itself, so its security patches become ours ([distribution](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)). Demo: the x64 standalone (offline) installer on the USB key; rehearsed in the Sandbox, which has no WebView2. Installer: if the installer ADR keeps Velopack, setup adds WebView2 when missing (`--framework webview2`). Velopack downloads it at install time ([bootstrapping](https://docs.velopack.io/packaging/bootstrapping)), so setup needs internet, else the key; admin rights to check in the ADR | **Proposed** 2026-12-21; reviewed once, fixes applied |
| B6 | **Reopen B3 at the beta re-plan.** The beta ships with a Velopack installer only if the installer ADR is accepted and its spike passed (offline setup, missing WebView2, update from a local folder, local downgrade); otherwise B3 stands. Gains: WebView2 at setup, updates without the script. Costs: an unsigned installer needs a new CLAUDE.md exception (yours; the 2026-12-20 one covers a zip only), or the certificate first; rollback, free with the zip (keep the old folder), depends on the spike; the update source is still open. Data stays in `%LocalAppData%\PosData` (ADR-011 §5); the pack id is never `PosData` or `PosDemo`. The demo stays a zip because the installer ADR is still open | **Proposed** 2026-12-21; reviewed once, fixes applied |

## Notes from the #31 review (crash log)
- **Before the demo zip:** errors thrown inside a screen component never reach the crash log; BlazorWebView handles them itself (checked 2026-12-21 on the Release till: no log, no error dialog, the till stays open). Fix in its own small PR: an `ErrorBoundary` in `Pos.Ui` that writes to `ICrashLog`; what the cashier sees after it is the product owner's call.
- **Backlog, before the beta:** the day files are never pruned; keep about 90 days. The fatal-error box shows the exception's text, often technical English: give the beta a fixed French line plus "see the crash log" (review of #32). Rename the resource key `StartupFailed` to `FatalError` the next time `Strings.resx` changes, since it now also covers errors while the till runs.
- **The « Comment tester » sheet must also cover (review of #33):** a zip downloaded from a link: right-click → Propriétés → « Débloquer » before extracting, or « Informations complémentaires → Exécuter quand même »; an antivirus that quarantines the unsigned till (what to do, whom to call); the WebView2 installer link for the « WebView2 manquant » message.
- **Rehearsal checklist (Windows Sandbox):** use a zip **downloaded** in the Sandbox's browser (the Actions artifact), not copied in, so the SmartScreen prompt shows; Sandbox is 64-bit, so it can't test 32-bit (*2026-12-21: it has no WebView2, so it does test « WebView2 manquant »*) (the visit checklist asks them by phone).
- **Rehearsal checklist (Windows Sandbox):** the fatal-error box waits for a click. On the dev PC every message box closes itself as OK, so it couldn't be shown there (#32).
- **Rehearsal checklist:** print the sheet once and scan one of its codes with a real reader (no reader on the dev PC, so the printed barcodes are untested).
- **Rehearsal 2026-12-21, keypad:** in the till's window the page is about 729 px high (689 px maximized on a 768-high screen), not the 1366 × 768 the design was checked at; the keypad's last row hid under « Valider ». Fixed in #35 (the keypad sheet also covers the empty pay slot), measured at four sizes. **Backlog:** a window-size check in a browser-based smoke test (bUnit has no layout), at 729 and 689 px high.
- **The « Comment tester » sheet:** say the log files go by **UTC** day, so an entry at 00:30 local time is in the previous day's file.

## 4. Working sessions
*The lead adds a line at the end of each working session with the product owner: date, start–end, what it covered. Summed at sprint end as the actual hours.*

| Date | Start–end | Covered |
|---|---|---|
| 2026-12-20 | 23:25–00:45 | Sprint 3 started early; crash log (#31, merged); screen errors to the crash log (branch `fix/screen-error-crash-log`) |
| 2026-12-21 | 00:45–02:15 | Screen errors (#32, merged); demo build (#33, merged); « Comment tester » text validated and laid out (branch `docs/comment-tester-sheet`) |
