---
status: proposed
date: 2026-12-03
---
# ADR-011 Ticket lifecycle, numbering, refunds and data folder

## Context
The [[Team review 2026-12-03]] found errors in text accepted the same day:
- **ADR-009 §3:** triggers reject `UPDATE` on tickets and sessions, so an open ticket could not change and a session could not close (#1).
- **BR-004:** the ticket number format is undefined (#2).
- **BR-010 / ADR-010 §9:** a "net" grand total goes **down** on a day when refunds exceed sales, yet the rule says it never decreases (#3).
- **ADR-010 §7:** "VAT is reversed exactly as charged" is false for partial refunds (#4).
  - Example: two lines of 1.000 DT at 19 % → VAT on the ticket = round(2000 × 1900 ÷ 11900) = **319**. Refunded one line at a time → 160 + 160 = **320**.
- The refund scope (#5) and what a "session" is (#6) are undefined.
- **ADR-009 §1:** Velopack's uninstaller deletes `%LocalAppData%\{packId}`. With a pack id of `Pos`, the planned `%LocalAppData%\Pos\data` sits inside it, so **an uninstall would delete the fiscal database** (#10).
- **ADR-009 §4:** backups run only at Z close, and shop 01 closes its day by hand (R2).

The product owner accepted the direction on 2026-12-03 (Team review, decisions 7–10). This ADR writes it down. Under decision 3, it's accepted after an overnight re-read.

## Decision

### 1. Ticket lifecycle (decision 7)
- **The open cart lives in memory.** Nothing fiscal is written before payment.
- **At payment, one transaction writes everything once:** the ticket, its lines, the payments and the stock movements. If the transaction fails, nothing is written and no number is used.
- **Voids are audited when they happen.** A line removed before payment, or a cart abandoned, goes to the audit log.
- **A session is two records, never updated:**
  - a `SessionOpened` record: till, cashier, time, opening float;
  - its Z record.
  - A session is open while it has no Z.
- **One session per till per business day.** Cashier changes are logins inside the session. A Z with no tickets is allowed. A refund counts in the session where it is made.
- **Why:** no fiscal row ever needs an `UPDATE`, so ADR-009's triggers stay on every fiscal table without exceptions.

### 2. Ticket numbering (decision 8)
- **Format:** `{Store}-{Till}-{Seq:D8}`, e.g. `S01-T01-00000042`. Store and till codes are set when the till is installed.
- **One series per till:** perpetual, gap-free, shared by sales and refunds.
- **Assigned inside the payment transaction**, so a failed payment never leaves a gap.
- Z reports keep their own per-till sequence (BR-010).

### 3. Perpetual totals (decision 8)
- **Two totals per till**, each a positive amount that never decreases:
  - **sales total:** the sum of sale ticket totals (TTC, after discounts);
  - **refunds total:** the sum of refund ticket totals.
- **Net = sales − refunds**, shown on each Z.
- **Why:** a gap or a deleted Z still shows as a break in two monotonic counters. A single net total can legitimately go down, so it can't serve as that check.

### 4. Refunds (decision 9)
- **A refund is its own ticket** (BR-001). A ticket never mixes sales and refunds; an exchange is a refund plus a new sale.
- **v1 refunds whole lines only, each line at most once.** The amount is the line's snapshot amount, net of its share of the ticket discount. Partial quantities go to the backlog.
- **VAT is computed on the refund ticket with BR-007**, like any other ticket. VAT is not copied from the original.
  - A partial refund can differ from the VAT originally charged by **at most 1 millime per rate** (the example above).
  - 🅰️ **A7:** the accountant accepts this. Asked in [[Questions for the accountant]] Q18.
- **Why:** one VAT rule for every ticket, and a credit note carries its own VAT. Storing per-line VAT shares to reverse them exactly would add a second rule and a column, for a 1-millime effect with no source requiring it.

### 5. Data folder and backups (decision 10)
- **Data root:** `%LocalAppData%\PosData\`, never under the app's install folder. It holds `data\pos.db`, `backups\` and logs. The path can still be changed in the settings.
- **Startup check:** the till refuses to start if the data path is inside its own install folder, so a changed setting can't reintroduce the uninstall risk.
- **Startup backup:** when the last backup is **older than 24 h**, the till backs up at startup, in addition to Z close.
  - Same online backup API and same 30-day retention.
  - The backup is also copied to the second location.

## Options considered
- **Persist the open cart in a non-fiscal `CartDraft` table** (Team review #1/#15): restores a cart after a power cut, but adds a write on every scan for a case not yet seen in practice. Rejected for v1. See the compromise below.
- **Store per-line VAT shares and reverse them exactly** (#4, test-engineer): exact to the millime, but it's a second VAT rule. Rejected by the reviewer; the lead agreed.
- **One net grand total:** it can decrease, so it can't flag a missing Z. Rejected.

## Consequences
- ✅ No fiscal row is ever updated; the triggers in ADR-009 §3 hold without exceptions.
- ✅ The Z report and both totals detect a missing ticket or Z.
- ✅ Uninstalling or updating never touches the data.
- ✅ A shop that never closes a Z still gets a daily backup.
- ⚠️ **Compromise:** a power cut **before payment** loses the open cart, and the cashier rescans it. No sale is lost, because nothing was paid. **Real fix:** backlog item "Resume an open cart after a power cut". Trigger: interviews or the pilot show it hurts.
- ⚠️ **Known gap:** restoring an older backup can reissue ticket numbers already printed. **Real fix:** the restore guard of Team review #2 (the manager enters the last printed numbers), due before the pilot.
- ⚠️ A7 is an assumption until the accountant answers.

## Changes to accepted text, on acceptance
- **[[Business Rules]]:**
  - BR-004 gets the number format;
  - BR-010 gets the two totals;
  - add BR-011 (whole-line refunds, VAT per BR-007).
- **[[ADR-009 Local database and backup]] §1 and §4, [[ADR-010 Money VAT rounding and Z report]] §7 and §9:** they already carry dated notes pointing here; mark those notes as resolved.

## Status
proposed (direction accepted by the product owner on 2026-12-03, Team review decisions 7–10; text to be accepted after the overnight re-read, decision 3)
