---
status: accepted
date: 2026-12-03
accepted: 2026-12-06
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
- **Audited checkout actions are written when they happen** (voids, discounts, manual weights, override approvals). Each entry targets the **cart Id**, which becomes the Ticket Id at payment. A cart that is abandoned or lost still leaves its entries. Details in [[ADR-012 Users roles and permissions]] §6.
- **A session is two records, never updated:**
  - a `SessionOpened` record: till, cashier, time, opening float;
  - its Z record.
  - A session is open while it has no Z.
- **At most one open session per till** (product owner, 2026-12-03, after the D1 review).
  - **Normally one session per business day.** A new session may open after a Z on the same day, e.g. after a Z closed by mistake at 14:00.
  - **The guard:** inserting a `SessionOpened` checks, inside its write transaction, that the till has no `SessionOpened` without a Z.
  - Cashier changes are logins inside the session. A Z with no tickets is allowed. A refund counts in the session where it is made.
  - **Open, decide at Sprint 6** (session and Z flow): a session left open from a past business day (must its Z be closed before selling?), and where the business day ends for a shop open past midnight.
- **An open cart blocks logout and Z close.** « Changer d'utilisateur » keeps the cart (USER-016). Closing the app with an open cart counts as a power cut: the cart is lost (compromise below).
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
  - The original must be a sale ticket of this till, and every selected line must belong to it.
- **Sign (product owner, 2026-12-03, after the D1 review): a refund line mirrors the original line, negated.**
  - `Quantity` and every amount (`GrossAmount`, `LineDiscount`, `TicketDiscountShare`, `NetAmount`) are the original's values with the sign flipped.
  - `UnitPrice` and `VatRateBp` are copied unchanged. They are rates, not amounts, so gross = unit price × quantity still holds.
  - The refund ticket's totals, VAT lines and payments are negative, and `Kind = Refund`. Its stock movement is positive (goods back on the shelf).
    - *Note 2026-12-07 ([[ADR-014 Cash rounding]] §7, accepted):* "payments are negative" covers `Cash` and `Card`. A `CashRounding` row takes either sign, on a sale or a refund (−9 to +9 millimes, never 0). Example: a refund of 2,427 gives back 2,430, so `Cash` = −2,430 and `CashRounding` = +3; the payments still sum to the refund total, −2,427.
  - **The Z report and the two perpetual totals (§3) hold refunds as positive numbers.**
  - **Why:** a `SUM` over a session's tickets is the net, so a query that forgets to filter on `Kind` can't count a refund as a sale. BR-008 rounds half away from zero, which is symmetric, so VAT computed on the negated amounts is exactly the negation of VAT on the positive ones.
- **VAT is computed on the refund ticket with BR-007**, like any other ticket. VAT is not copied from the original.
  - A partial refund can differ from the VAT originally charged by **at most 1 millime per rate** (the example above).
  - 🅰️ **A7:** the accountant accepts this. Asked in [[Questions for the accountant]] Q18.
  - *Note 2026-12-06 (product owner decision):* a refund line also copies the original line's **`VatCode`**, with `VatRateBp`; neither is re-resolved. "Per rate" in this section reads **per VAT code** (the refund's VAT lines are grouped by code, BR-007). [[Data Model]] v3.
- **Why:** one VAT rule for every ticket, and a credit note carries its own VAT. Storing per-line VAT shares to reverse them exactly would add a second rule and a column, for a 1-millime effect with no source requiring it.

### 5. Data folder and backups (decision 10)
- **Data root:** `%LocalAppData%\PosData\`, never under the app's install folder. It holds `data\pos.db`, `backups\` and logs. The path can still be changed in the settings.
- **Startup check:** the till refuses to start if the data path is inside its own install folder, so a changed setting can't reintroduce the uninstall risk.
- **Startup backup:** when the last backup is **older than 24 h**, the till backs up at startup, in addition to Z close.
  - Same online backup API and same 30-day retention.
  - The backup is also copied to the second location.
  - *Pointer 2026-12-08 (no change to this accepted text):* [[ADR-009 Local database and backup]] §2 note (proposed) reads "the last backup" as any backup in `backups\`, a pre-migration backup included, so a start that migrated takes no startup backup; that pre-migration backup is then copied to the second location in its place.

## Options considered
- **Persist the open cart in a non-fiscal `CartDraft` table** (Team review #1/#15): restores a cart after a power cut, but adds a write on every scan for a case not yet seen in practice. Rejected for v1. See the compromise below.
- **Store per-line VAT shares and reverse them exactly** (#4, test-engineer): exact to the millime, but it's a second VAT rule. Rejected by the reviewer; the lead agreed.
- **One net grand total:** it can decrease, so it can't flag a missing Z. Rejected.

## Consequences
- ✅ No fiscal row is ever updated; the triggers in ADR-009 §3 hold without exceptions.
- ✅ The Z report and both totals detect a missing ticket or Z.
- ✅ Uninstalling or updating never touches the data.
- ✅ A shop that never closes a Z still gets a daily backup.
- ⚠️ **Compromise:** a power cut **before payment**, or closing the app with an open cart, loses the cart, and the cashier rescans it. No sale is lost, because nothing was paid. Closing the app writes no `AbandonTicket` entry; the entries already written for that cart (voids, discounts) stay. **Real fix:** backlog item "Resume an open cart after a power cut" (lead to add; it covers the app close too). Trigger: interviews or the pilot show it hurts.
- ⚠️ **Known gap:** restoring an older backup can reissue ticket numbers already printed. **Real fix:** the restore guard of Team review #2 (the manager enters the last printed numbers), due before the pilot.
- ⚠️ A7 is an assumption until the accountant answers.

## Changes to accepted text, on acceptance
- **[[Business Rules]]:**
  - BR-004 gets the number format;
  - BR-010 gets the two totals;
  - add BR-011 (whole-line refunds, VAT per BR-007, refund lines negated as in §4, refunds positive on the Z and in the totals).
- **[[ADR-009 Local database and backup]] §1 and §4, [[ADR-010 Money VAT rounding and Z report]] §7 and §9:** they already carry dated notes pointing here; mark those notes as resolved.

## Status
**accepted 2026-12-06** by the product owner, after the overnight re-read and the D1 review. Changes to accepted text applied the same day.

History: proposed (direction accepted by the product owner on 2026-12-03, Team review decisions 7–10; text to be accepted after the overnight re-read, decision 3) (§1 and §4 reworded 2026-12-03 after the D1 review)
