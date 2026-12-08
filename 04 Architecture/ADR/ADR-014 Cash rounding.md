---
status: accepted
date: 2026-12-06
accepted: 2026-12-07
---
# ADR-014 Cash rounding

## Context
- **The fact (product owner, 2026-12-06, [[Payments]], "To specify", item 6):** customers pay with coins of 1 DT, 2 DT, 100, 50, 20 and 10 millimes. In practice the smallest coin is **10 millimes**. A total such as « 17,427 DT » can't be paid exactly with the coins in use.
- **Practice today, on 17,427:** some customers hand over 17,500 and get 70 millimes back; others pay 17,420 straight. The rounding goes either way and is settled at the counter. The press describes rounding as mostly in the seller's favour ([[Legal & Fiscal Compliance]], "Rounding of cash payments", ⚠️ press).
- **What the accepted text says:** [[ADR-010 Money VAT rounding and Z report]] §8 makes cash rounding a store setting, **off by default**, until the accountant answers (🅰️ A4, [[Questions for the accountant]] Q16). The [[Data Model]] carries it as "cash rounding step (off by default)" in `StoreSettings` and already lists the payment method `CashRounding` (`Payment`).
- **Why "off" is now wrong.** With rounding off, a 17,427 cash sale records 17,427 of cash while 17,420 or 17,430 enters the drawer. That is false data on **every cash sale whose total doesn't end in 0** (typically one with a weighed item), and a Z that never balances. How many sales that is: n = 0, no shop measured. ADR-010 treated rounding as an edge case; the product owner's fact makes it a routine one.
- **Legal tender is wider than practice.** The 1, 2 and 5-millime coins are still legal tender, but not in practical use ([[Legal & Fiscal Compliance]], "Cash denominations and cash rounding", "Banknotes and coins in circulation", graded ⚠️: press citing the Banque Centrale, 2019–2026, no BCT text read; R7 adds a limited discharging power, ⚠️). So "can't be paid exactly" is true at the counter, not in law. This is why A4 stays an assumption (Q16, sub-question 16e), and why §2 still accepts an exact payment.
- **No Tunisian rule found** either forbidding cash rounding or saying how to record it ([[Legal & Fiscal Compliance]], Summary item 5 and "Rounding of cash payments"; the 2026-12-06 round adds R2, nothing on rounding in law 2015-36, and R9, the 20/02/2020 order applies to State accounts only).
- **Rejected input.** The product owner first proposed typing what was received and what was given back on every cash sale. The lead advised against it and the product owner agreed: it breaks the one-tap rule ([[Sale finalisation]], "One-tap tenders and mis-taps"; [[Checkout]] decisions 1 and 4), doubles the typing at 20–50 customers a day, and the change is computable.
- **Settings or code.** [[ADR-013 Shop fiscal settings]] §1 (proposed): a setting only for what differs per shop; rules are code. Its §2 "Unchanged" paragraph and follow-up 4 kept the cash-rounding opt-in in `StoreSettings` until Q16; they were amended on 2026-12-06 to point here. This ADR settles that point (§6).

The product owner agreed the direction on 2026-12-06. This is a fiscal ADR: accept after the overnight wait and a review (CLAUDE.md, Decisions). Six points inside it are still the product owner's to choose (listed in Status, "Pending"); each is marked **« choix du product owner en attente »** or "needs the product owner's OK" where it is written, with the recommended option written in.

## Decision

### 1. Terms
- **Cash due:** what is **still** to pay when a cash tender is added: the ticket total minus the non-cash tenders already added. It is exact, to the millime.
- **Cash handed over (T):** the **sum of all cash tenders** of the ticket so far, not only the last one.
- **Payable amounts:** the multiples of 10 millimes just below and just above the cash due. For 17,427 they are 17,420 and 17,430. When the cash due ends in 0, there is one payable amount: the cash due itself.
- **Nearest payable amount:** the cash due rounded to 10 millimes, **half away from zero** (BR-008's rule, with a step of 10). 17,427 → 17,430; 17,423 → 17,420; 17,425 → 17,430; −2,425 → −2,430.
  - **It is never 0 when the cash due isn't 0.** A cash due of 1 to 4 millimes gives 10, and a refund of −1 to −4 gives −10 (the payable amount away from zero). A sale or refund with no cash moving is not rounding.
- **Cash kept:** the cash that stays in the drawer for this ticket (negative on a refund: the cash given back).

### 2. Cash is a multiple of 10 millimes, or the exact amount due
- The cash handed over, the change and the cash kept are multiples of 10 millimes, **with one exception:**
- **A typed cash amount equal to the exact cash due is accepted** and recorded as it is: `Cash` = 17,427 / 17,427 / 0, **no `CashRounding` row**. It covers a customer who pays exactly with 1, 2 or 5-millime coins, which are legal tender. *(Point 1, **choix du product owner en attente**; recommended.)*
- Every other typed amount that is not a multiple of 10 is refused at entry (proposed text in "Changes", Payments).
- Card amounts stay exact to the millime. Rounding touches **cash only**.
- Refunds always give back a multiple of 10 (§7); the exact-amount exception is for sales.

### 3. « Compte juste » becomes two keys
- The payment panel shows **the two payable amounts around what is still due**: « 17,420 » and « 17,430 ». After a partial tender of 10 DT, they become « 7,420 » and « 7,430 ».
- One tap commits the sale, as today (decision 4).
- When the cash due ends in 0, there is one key.
- When the lower payable amount would be 0 (a cash due under 10 millimes), only the upper key shows.
- **The lower key** keeps 17,420; the shop gives up 7 millimes. **The upper key** keeps 17,430; the shop keeps 3 more. No change is given either way.
- **The keys are the only discretion.** Settling below the nearest payable amount needs the lower key; keeping above it needs the upper key. Banknotes and typed amounts follow the nearest payable amount (§4).
- Each key has an accessible name that says both: « Compte juste, 17,420 DT » (texts in "Changes").

### 4. A banknote key or a typed amount
For cash handed over **T** (cumulative, §1) on a cash due **d**:
- **T equal to the exact cash due** (typed): settled with no rounding (§2).
- **T at or above the nearest payable amount:** settled. **Cash kept = the nearest payable amount; change = T − cash kept.**
- **Any other T is a partial tender**, including T equal to a lower payable amount that is below the nearest one. Nothing commits; d − T stays due, exact, and the keys show the payable amounts around it. Nothing is rounded yet.
  - **If the payment sheet shows only notes that reach the nearest payable amount** (Checkout V2, designer's decision 1, pending the product owner), a note key never makes a partial tender below it: there is no « 5 DT » key on 5,008. The case below is then reached only by typing 5,000 through « Autre montant », or not at all.
    - *Note 2026-12-07 (architect):* **Checkout V2 decision 1 is decided.** The product owner validated covering-only notes with Checkout V2.3 (2026-12-06), and acceptance item 14.4 records it in this ADR with the `Payment.OneTapHint` text ([[Acceptance 2026-12-07 - ADR-013 and ADR-014]]). Read every "pending" or "if … holds" about decision 1 in this ADR (this bullet, the example below, "The one-tap rule changes with this", worked example 8, open point 3) as decided: no note key leaves a partial below the nearest payable amount, so **every key commits in one tap, except « Autre montant »**.
  - Example: 5,008 with 5,000 handed over leaves « reste 0,008 », and only the « 0,010 » key shows (§3). The customer adds a 10-millime coin: cash handed over 5,010, kept 5,010, `CashRounding` −2. Or the shop lets the 8 millimes go: « Annuler », then the lower key « 5,000 » (or the cashier taps the lower key « 5,000 » in the first place, instead of typing 5,000 or, without Checkout V2 decision 1, tapping « 5 DT »).
  - *(M5, **choix du product owner en attente**; recommended: partial, as written. Reason in open point 3.)*
- In short: a banknote or typed amount keeps the nearest payable amount (or the exact due). Only the « Compte juste » keys keep anything else.
- **At exactly 5 millimes, the cash kept rounds away from zero:** 17,425 paid with 20 DT keeps 17,430 and gives back 2,570. The change is derived from the cash kept, never rounded on its own.
  - **Why round the cash kept, not the change:** the cash kept is the fiscal amount (on the `Cash` row and in the Z's expected cash), so it gets the rule. The same function rounds a refund (§7). So **for a sale paid with a banknote**, a full refund gives back exactly the cash kept: 17,430 for a 17,425 sale. Rounding the change half away from zero (75 → 80) would keep 17,420 on that sale and pay back 17,430 on its refund.
  - Cost: at exactly 5 the shop keeps 5 millimes on a sale. With an even spread of last digits, that is about +0,5 millime per note-paid ticket: about 25 millimes a day at 50 tickets.
- A typed amount keeps its « Valider » (decision 4), which shows the change before the commit.
- **No 10-millime coin for the change.** If the drawer can't make the change shown, the cashier keeps the shortfall. The till recorded the change it showed, so the drawer is over and the Z's cash difference shows it ([[Legal & Fiscal Compliance]], "Rounding of cash payments", what it means for the product).

**The one-tap rule changes with this.** Today: "the tender that makes the payments cover the amount due commits". With rounding, a cash tender commits when the cash handed over **reaches the nearest payable amount** (or equals the exact cash due); a « Compte juste » key commits at its own amount; « Carte » commits by covering the rest exactly. This rewords a product-owner decision (decision 4); its effect is the same: one tap commits once nothing payable is left. With notes shown only when they reach the nearest payable amount (Checkout V2 decision 1, pending), it reduces to: **every key commits in one tap, except « Autre montant »**, which keeps its « Valider ». Changes listed below.

### 5. The rounding line
- The difference between the ticket total and what was paid (cash kept + card) is recorded **automatically on its own payment row**, method `CashRounding`. `Amount` = ticket total − Σ other payments. It is between **−9 and +9 millimes**, never 0 (no row when there is no rounding).
  - **Positive:** the shop received less cash than the total (lower key, or a note with the cash due ending in 1–4).
  - **Negative:** the shop kept more than the total.
- **The payments still sum exactly to the ticket total.** This is today's `Finalise` check, unchanged.
- **The ticket total stays exact. VAT is unchanged:** computed on the ticket total by BR-007, as for any ticket. The rounding settles the payment; it doesn't change a price.
- **A gap of 10 millimes or more is not rounding.** It is a ticket discount, with its permission (`TicketDiscount`: override for a Cashier, [[Users & Roles]], Permission matrix, `TicketDiscount` row; [[ADR-012 Users roles and permissions]] §2). §3 and §4 enforce this: nothing settles below the lower payable amount.
- **Who computes it:** a pure function in Pos.Domain (`CashSettlement`), called by the cart for the screen. The cashier never types a rounding amount.
- **`TicketFinalisation` re-checks the settlement** before writing, with d = ticket total − Σ card.
  - **Sales:**
    - `Cash.Amount + Cash.Change = Cash.Tendered`;
    - `Cash.Amount ≠ 0`;
    - `Cash.Amount` is one of the payable amounts of d, or d itself (the §2 exception);
    - `Change > 0` ⇒ `Cash.Amount` = the nearest payable amount of d.
  - **Refunds:**
    - `Cash.Amount` = the nearest payable amount of d: never d itself, never the other payable amount;
    - `Tendered` and `Change` are null.
  - **Both:** at most one `CashRounding` row, only with a `Cash` row, between −9 and +9, never 0; Σ payments = ticket total.
  - **On any failure it refuses: nothing is written and no number is used**, like the other `Finalise` validations ([[Sale finalisation]], diagram, "validate" step).
- **No audit entry, no new permission.** Settling cash is part of the `Sale` action (yes for every role, audited "record"). The `CashRounding` row on a ticket that carries `CashierId` is the record (ADR-012 §6). The [[Users & Roles]] `Sale` row must say so (Changes, item 8), because the rule under its Permission matrix makes any action not in the table Manager-only.

### 6. A rule in code, always on; no store setting
- **The step, 10 millimes, is a constant in Pos.Domain.** It describes the coins in use across the country, not one shop.
- **Rounding applies to every cash sale and refund in every shop.** There is no opt-in, and nothing to set at first run.
- **Why not a setting, even "on by default":**
  - "Off" records cash that never entered the drawer, on every cash sale whose total doesn't end in 0. A choice whose only other value is false data is not a real choice.
  - A shop with no cash is not affected, so no shop needs it off.
  - ADR-013 §1 (proposed): a setting only for what differs per shop; rules are code with a named assumption. Cash rounding is the same for every shop.
- **While Q16 is unanswered:** the code holds 🅰️ **A4**, reworded: *cash may be settled to the nearest 10 millimes either way; the difference is recorded as a separate payment line, outside the ticket total and the VAT base.* Its tests are named `BR014_A4_…`.
- **Pilot gate (reviewer's condition): Q16 is answered before the first real sale.** The code is built on A4 from Sprint 1, but no shop sells on it until the accountant has answered. Rounding rows are fiscal records that can't be rewritten.
- **If the accountant answers differently:** one release changes `CashSettlement` (for example, rounding recorded as a discount). Any tickets already written keep their rows (append-only), and each one shows its rounding openly.

### 7. Refunds
- **A refund's cash part rounds to the nearest payable amount, half away from zero.** There are no two keys: the drawer pays out, and the till says how much.
  - A refund of 2,427 gives back 2,430. `Cash` = −2,430, `CashRounding` = +3. The payments still sum to the refund total, −2,427.
  - At exactly 5 the customer gets 5 more: −2,425 gives back 2,430.
  - A refund of −1 to −4 millimes gives back 10 (§1).
- **The original's rounding is not copied.** Refund lines mirror the original lines (BR-011); payments are computed on the refund ticket, like its VAT.
- **A card refund is exact,** with no rounding.
- **A `CashRounding` row takes either sign, on a sale or a refund.** The refund sign rule ([[Data Model]] Conventions, "Refund sign"; [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4, "Sign" bullet; BR-011) covers lines, totals and the `Cash` and `Card` rows; it needs a dated note saying so.
- This answers [[Refund]] open point 2 (cash rounding on a refund).

### 8. One sign convention for print: « Arrondi » = money received − amount sold
- **Stored:** `CashRounding.Amount` = total − other payments, so the payments sum to the total (§5).
- **Printed, on the receipt and on the Z: −`Amount`**, the money received minus the amount sold. One rule, so the printed column always reads as a sum: **amount sold + Arrondi = money received.**
- **Always printed with its sign, `+` or `-`** (product owner decision N, 2026-12-06): rounding goes either way, so an unsigned amount doesn't say which. Same convention as the discount rows (« Remise d'origine (part) +0,233 »).
  - Receipt, sale: TOTAL 17,427 + Arrondi +0,003 = Espèces 17,500 − Rendu 0,070. A sale rounded down prints e.g. « Arrondi -0,002 ».
  - Receipt, refund: TOTAL -8,114 + Arrondi +0,004 = −8,110, the « Espèces rendues 8,110 » handed back. It matches the refund's « Remise d'origine (part) +0,233 », which also prints its effect on the column sum ([[Receipt]] mockup, Layout rules, "Signs on a refund").
  - Z: net sales 49,854 + Arrondi -0,004 = cash 49,850 (session example below). **The Z line « Arrondi espèces » (`Z.Payment.Rounding`) is signed the same way**, for the same reason: a session's rounding sum can also go either way.
- **Why not labels such as « en faveur du client / du magasin »:** « Arrondi en faveur du magasin » is 28 characters before the amount, so it wraps at 32 columns, and the Z would need two lines for one figure. A signed number in one convention is shorter and adds up.

### 9. Z report
- **Expected cash** = opening float + Σ `Cash.Amount` (cash kept, sales and refunds) + Σ `CashMovement.Amount` (signed: in positive, out negative, [[Data Model]] `CashMovement`). It already matches the drawer, because `Cash.Amount` is what was kept.
- **The Z shows the session's rounding on its own line,** « Arrondi espèces », printed per §8. It is stored as a `ZReportPaymentLine` with method `CashRounding`, `Amount` = Σ `CashRounding.Amount`. ADR-010 §9's "cash rounding total if on" becomes: always, when not 0.
- **Identity, tested (stored values):** Σ cash + Σ card + Σ `CashRounding` = net sales (sales − refunds, TTC). The VAT lines, the net sales and the two perpetual totals (BR-010) don't change with rounding.
- Layout and wording of the Z: Cash Register spec, Sprint 6.

### 10. Receipt
- **« Arrondi » is printed when the ticket has a `CashRounding` row**, with −`Amount`, signed (§8). RCPT-001 allows a negation of a stored field.
- It is the first row of the payments block, before « Espèces » (or « Espèces rendues »).
- Why print it: without it, the customer sees 3 millimes the receipt doesn't explain. Whether it must be printed is Q16b; it costs one row either way.

### 11. Business rule
**BR-014** (to add on acceptance): *Cash is settled in multiples of 10 millimes, or at the exact amount due when it is typed. « Compte juste » offers the two payable amounts around what is still due, and each key settles at its amount. Any other cash tender settles only when the cash handed over reaches the cash due rounded to 10 millimes half away from zero (never 0 when something is due), or equals the exact due; it keeps that amount and gives the rest as change. Below it, the tender stays partial. Refunds give back the cash due rounded the same way. The difference from the ticket total (−9 to +9 millimes) is its own `CashRounding` payment row: the ticket total and its VAT never change. A gap of 10 millimes or more is a discount, not rounding. Card amounts are exact.* Source: ADR-014 (assumption A4, Q16).

### 12. Fallback if the accountant says rounding up is not allowed (Q16f)
*Added 2026-12-06 (product owner decision): written now, so the answer needs no new design.*
- **The text to weigh:** law 2015-36 art. 29, « Le prix affiché est le prix au comptant toutes taxes comprises » ([[Legal & Fiscal Compliance]] R2, ✅). It does not by itself forbid rounding (R2: nothing in that law on rounding). But keeping 17,430 on a 17,427 price collects more than the displayed cash price. The accountant weighs it (Q16f).
- **If Q16f says no rounding up:**
  - the upper « Compte juste » key goes; one key remains, the lower payable amount (or the cash due itself when it ends in 0);
  - every cash tender of a sale settles at the **lower payable amount**: a banknote or typed amount settles once the cash handed over reaches it, keeps it and gives the rest as change. 17,427 paid with 20 DT keeps 17,420 and gives back 2,580; `CashRounding` +7;
  - the exact typed amount (§2) stays (if Point 1 is accepted);
  - a refund gives back the cash due rounded **away from zero** to 10, the customer's favour: −2,421 gives back 2,430, `CashRounding` +9 (§7's −2,427 → 2,430 is unchanged). **Product owner's choice, 2026-12-06** (Status). Why: the customer's favour on a refund as on a sale, so the rounding has one sign (next bullet);
  - so `CashRounding` is always +1 to +9: the shop never keeps more than the price;
  - a sale whose whole cash due is under 10 millimes has no lower payable amount above 0; it is paid exactly (§2, if Point 1 is accepted) or by card;
  - open points 1 (midpoint) and 3 (M5) and compromise C1 (the cashier's choice between two keys) fall away.
- **Cost:** the shop gives up the last digit of every cash sale whose cash due doesn't end in 0: about 5 millimes on average if the digits 1–9 are equally likely, about 4,5 over all cash sales (about 0,225 DT a day at 50 cash sales), against about +0,5 millime kept per note-paid sale under §4. **Unmeasured:** no shop's spread of last digits is known.
- **What changes:** `CashSettlement` (the cart and the `Finalise` re-check call it); the §5 `Finalise` re-check rule "`Change > 0` ⇒ `Cash.Amount` = the nearest payable amount of d", which becomes "= the lower payable amount", the sale rule "`Cash.Amount` is one of the payable amounts of d, or d itself", which loses the upper amount, and the refund rule "`Cash.Amount` = the nearest payable amount of d", which becomes "= d rounded away from zero to 10", all three with their test `BR014_Finalise_refuses_inconsistent_settlement`, and the `CashSettlement` tests of the Tests table (note, midpoint, keys, partial, refund); the payment panel (one key instead of two, and the texts of Changes items 9–12), and BR-014's wording before it is added. Rows already written keep their rounding (append-only); the `Payment` CHECKs still hold (+1…+9 is inside −9…+9), so no migration. Changing direction later touches only `CashSettlement`, the panel and future rows.

## Worked examples
All rows are `Payment` rows. Σ = the sum of the `Amount` column, which always equals the ticket total. Receipts print « Arrondi » as −`Amount`, always signed (§8).

| # | Case | Cash row (Amount / Tendered / Change) | Other rows | Σ | Receipt (payments block) |
|---|---|---|---|---|---|
| 1 | 17,427 DT, customer hands 17,500 (typed, « Valider ») | 17,430 / 17,500 / 70 | `CashRounding` −3 | 17,427 | Arrondi +0,003 · Espèces 17,500 · Rendu 0,070 |
| 2 | 17,427 DT, lower key « 17,420 » | 17,420 / 17,420 / 0 | `CashRounding` +7 | 17,427 | Arrondi -0,007 · Espèces 17,420 |
| 3 | 17,427 DT, upper key « 17,430 » | 17,430 / 17,430 / 0 | `CashRounding` −3 | 17,427 | Arrondi +0,003 · Espèces 17,430 |
| 4 | **Reference sale** ([[Receipts & Printing]], Requirements, "Reference tickets"): 17,427 DT, « 20 DT » key | 17,430 / 20,000 / 2,570 | `CashRounding` −3 | 17,427 | Arrondi +0,003 · Espèces 20,000 · Rendu 2,570 |
| 5 | 17,423 DT, « 20 DT » key | 17,420 / 20,000 / 2,580 | `CashRounding` +3 | 17,423 | Arrondi -0,003 · Espèces 20,000 · Rendu 2,580 |
| 6 | 17,425 DT, « 20 DT » key (exactly 5) | 17,430 / 20,000 / 2,570 | `CashRounding` −5 | 17,425 | Arrondi +0,005 · Espèces 20,000 · Rendu 2,570 |
| 7 | 17,423 DT, customer hands 17,430 (typed) | 17,420 / 17,430 / 10 | `CashRounding` +3 | 17,423 | Arrondi -0,003 · Espèces 17,430 · Rendu 0,010 |
| 8 | 5,008 DT, 5,000 typed through « Autre montant » (partial, « reste 0,008 »; no « 5 DT » key if Checkout V2 decision 1 holds), then « 0,010 » for the customer's 10-millime coin (M5) | 5,010 / 5,010 / 0 | `CashRounding` −2 | 5,008 | Arrondi +0,002 · Espèces 5,010 |
| 8b | 5,008 DT, the shop lets 8 millimes go: lower key « 5,000 » | 5,000 / 5,000 / 0 | `CashRounding` +8 | 5,008 | Arrondi -0,008 · Espèces 5,000 |
| 9 | 17,427 DT, customer pays exactly, 17,427 typed (Point 1) | 17,427 / 17,427 / 0 | none | 17,427 | Espèces 17,427 |
| 10 | Mixed, 17,427 DT: « 10 DT » key (partial; keys now « 7,420 » / « 7,430 »), then « Carte » | 10,000 / 10,000 / 0 | `Card` 7,427 | 17,427 | Espèces 10,000 · Carte 7,427 |
| 11 | Refund of one cash-paid line of 2,427 DT | −2,430 / — / — | `CashRounding` +3 | −2,427 | Arrondi -0,003 · Espèces rendues 2,430 |
| 12 | **Reference refund** (Receipts & Printing, Requirements, "Reference tickets"): total −8,114 DT, cash | −8,110 / — / — | `CashRounding` −4 | −8,114 | Arrondi +0,004 · Espèces rendues 8,110 |

- **Example 7** is deliberate: the customer handed 17,430, so the till gives 10 millimes back and keeps the nearest payable amount. If the customer means "keep it", the cashier taps the upper « Compte juste » key instead.
- **Example 10, other order:** today « Carte » always covers the rest ([[Sale finalisation]], "One-tap tenders and mis-taps", the « Carte » bullet), so card is the last tender and no rounding happens. If the Payment spec ever allows a typed partial card amount (card 7,000 first), the cash due becomes 10,427 and the keys show « 10,420 » and « 10,430 ».
- **A session of examples 1, 2, 3 and 11:** net sales = 3 × 17,427 − 2,427 = 49,854. Σ cash = 17,430 + 17,420 + 17,430 − 2,430 = 49,850. Σ `CashRounding` = −3 + 7 − 3 + 3 = +4, printed on the Z as « Arrondi espèces -0,004 ». Stored: 49,850 + 4 = 49,854. Printed: 49,854 − 0,004 = 49,850. Expected cash = opening float + 49,850 (+ cash movements), which is what the drawer holds.

## Options considered
1. **Off by default, a store setting** (ADR-010 §8 as accepted). Rejected: "off" records cash that never entered the drawer on every cash sale whose total doesn't end in 0.
2. **The cashier types the amount received and given back on every cash sale** (the product owner's first proposal). Rejected by the product owner on the lead's advice: it breaks the one-tap rule, doubles the typing, and the change is computable.
3. **Rounding as a discount or surcharge on the ticket** (total becomes 17,420 or 17,430, VAT recomputed). Rejected for now: the total would depend on the tender, a negative rounding would be a surcharge with no clear VAT treatment, and the shelf prices would no longer sum to the ticket total. Kept as the likely change if the accountant requires it (A4, Q16c); it stays inside `CashSettlement` and the VAT input.
4. **One fixed rule (always nearest), with no cashier choice.** Rejected: practice at the counter goes both ways (Context). A till that refuses the customer's 17,420 forces the cashier to type a discount for 7 millimes.
5. **Two keys + nearest on other tenders, with the rounding as its own payment row** *(chosen)*.

## Consequences
- ✅ The drawer, the `Cash` rows and the Z's expected cash agree on every cash ticket where the change shown was given.
- ✅ The ticket total, VAT and perpetual totals are exactly what they would be for a card payment.
- ✅ One tap still commits. Scan → pay stays at 3 interactions.
- ✅ Every millime of rounding is on a fiscal row, per ticket and per cashier.
- ⚠️ **Shop and customer can each lose up to 10 millimes on a sale and its refund.** A sale on the lower key (17,427 kept as 17,420) refunded in full gives back 17,430. This follows from the rules; it is one coin. Only banknote-paid sales mirror exactly (§4).
- ⚠️ **A4 is built before the accountant answers.** The pilot gate (§6) keeps it off real sales until Q16 is answered.
- ⚠️ **Q16f may forbid rounding up.** Then §12 applies: one key, always in the customer's favour, about 4,5 millimes per cash sale (unmeasured).
- ⚠️ **A mis-tap between the two keys** costs at most 10 millimes in the drawer: one more row for the mis-tap table in [[Sale finalisation]].
- ⚠️ **Shops short of small coins will see small positive Z differences** when change can't be given (§4). That is the honest place for them.

### Compromises (each with its real fix)
| # | Compromise | Why accepted now | Real fix → Feature Backlog (lead to add) | Trigger |
|---|---|---|---|---|
| C1 | **A 10-millime choice per ticket, with no control.** The two keys let the cashier pick either payable amount. A cashier who taps the lower key when the customer handed the upper amount can pocket up to 10 millimes; the drawer still balances. At most about 0,500 DT a day at 50 cash tickets. | It is the practice at the counter; the amounts are tiny; every rounding is already on a row with the cashier | **"Cash rounding per cashier":** the X and Z reports show the count and sum of `CashRounding` rows per cashier. It shows a pattern (one cashier's rounding always against the shop); it can't prove an individual skim. The data exists; it's a query and a report line | A pilot shop where someone other than the owner works the till, or the owner asks |
| C2 | **No sub-10 coins in a tender with change.** With Point 1, an exact payment is recorded. What remains: a customer who hands over 1, 2 or 5-millime coins **and** expects change (17,505 on 17,427) can't be recorded as such; the cashier types the nearest multiple of 10, and the drawer differs by the sub-10 part. | These coins are not in practical use ([[Legal & Fiscal Compliance]], "Banknotes and coins in circulation", ⚠️); a tender that mixes them with change is rarer still | **"Cash below 10 millimes":** accept any typed cash amount to the millime; the rounding rule applies only to what is left | A pilot shop takes 1, 2 or 5-millime coins in such tenders, or the accountant (Q16e) says any legal-tender amount must be recordable |

## Changes to accepted text
**Now, while proposed (the lead):**
- **[[ADR Index]]:** add `014 | [[ADR-014 Cash rounding]] | proposed | 2026-12-06`.
- **[[ADR-010 Money VAT rounding and Z report]] §8:** a dated note pointing here was added with this ADR (architect, 2026-12-06).

**Sequencing.** ADR-014 is decided **before or together with ADR-013**; ADR-013's Status says it is decided with or after ADR-014. ADR-013's two cash-rounding passages were amended on 2026-12-06 (item 4), so there is no "ADR-013 accepted first" path. If ADR-014 is rejected, ADR-013 §2 already says the opt-in stays.

**On acceptance:**
1. **[[Business Rules]]:**
   - write the text of the reserved **BR-014** row (text in §11);
   - BR-008 row, dated note: "to the millime" covers every fiscal computation; settling cash to 10 millimes is BR-014, which uses the same half-away-from-zero rule with a step of 10;
   - BR-011 row, dated note: "payments are negative" covers `Cash` and `Card`; a `CashRounding` row takes either sign, on a sale or a refund.
2. **[[ADR-010 Money VAT rounding and Z report]]:**
   - mark the §8 note as resolved: the cash-rounding bullet is superseded by ADR-014, the stamp bullet stands; §9 "cash rounding total if on" reads as ADR-014 §9;
   - §4, first bullet ("One rounding mode everywhere"), dated note: settling cash to 10 millimes is BR-014, not a second rounding mode of fiscal amounts;
   - §10, BR-008 row, the same dated note.
3. **[[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4, "Sign" bullet**, dated note: "payments are negative" covers `Cash` and `Card`; a `CashRounding` row takes either sign, on a sale or a refund (ADR-014 §7).
4. **[[ADR-013 Shop fiscal settings]]**: **done 2026-12-06** (architect, while both are proposed): §2 "Unchanged" keeps only the stamp in `StoreSettings` (cash rounding is code, ADR-014 §6); follow-up 4 no longer keeps the cash-rounding step.
5. **[[Data Model]]:**
   - `StoreSettings`: remove "cash rounding step (off by default)";
   - `Payment`, `Method`: source becomes ADR-014 / BR-014;
   - Payment, new CHECK constraints in the table's migration:
     - `Method <> 'Cash' OR (Amount % 10 = 0 AND COALESCE(Tendered, 0) % 10 = 0 AND COALESCE(Change, 0) % 10 = 0) OR (Tendered IS NOT NULL AND Tendered = Amount AND COALESCE(Change, 0) = 0)`. The `IS NOT NULL` matters: without it, a refund row with a null `Tendered` makes the last branch NULL, and SQLite passes a CHECK that is NULL;
     - `Method <> 'CashRounding' OR (Amount BETWEEN -9 AND 9 AND Amount <> 0 AND Tendered IS NULL AND Change IS NULL)`;
     - "at most one `CashRounding` row, only with a `Cash` row" spans rows: the `Finalise` re-check (§5) and a domain test;
   - Conventions, "Refund sign": add "a `CashRounding` row takes either sign";
   - `ZReport`, `CashExpected`: opening float + Σ `Cash.Amount` + Σ `CashMovement.Amount` (signed);
   - `ZReportPaymentLine`: includes a `CashRounding` line when not 0; Σ per-method lines (stored) = net sales.
6. **[[Sale finalisation]]** (cited by section; its line numbers move):
   - diagram, step "insert Payments": "cash rounding if on" → "`CashRounding` when not 0 (BR-014)";
   - diagram, step "validate": add the settlement re-check of §5;
   - header change note, decision 4 text, and "One-tap tenders and mis-taps", "The rule": "the tender that covers the amount due commits" → "a « Compte juste » key, cash that brings the cash handed over to the nearest payable amount (or the exact amount due), or « Carte » for the rest, commits"; with covering-only notes (Checkout V2 decision 1), simply "every key commits in one tap, except « Autre montant »" (**a rewording of a product-owner decision**: same effect, needs the product owner's OK);
   - "The rule", « Compte juste » bullet: two keys, the payable amounts around what is still due (one when it ends in 0; upper only when the lower is 0);
   - "The rule", banknote bullet: settles when the cash handed over reaches the nearest payable amount, which it keeps; change = the rest; below it, partial;
   - "The rule", cash-row bullet: `Amount` = cash kept, `Tendered` and `Change` multiples of 10 (or the exact due);
   - mis-tap table: new row "wrong « Compte juste » key": records right except the rounding split; drawer off by 10 millimes; nothing to recover;
   - "Rules this flow relies on": add BR-014; the ADR-010 §8 entry becomes ADR-014.
7. **[[Refund]]:** close open point 2 (cash rounding on a refund) per §7; diagram, `RefundBuilder` step "refund payment = the negative total, cash by default" → the cash part rounded to the nearest 10 (BR-014), with a `CashRounding` row; step "insert Payments" may include `CashRounding`.
8. **[[Users & Roles]], Permission matrix, `Sale` row** (product-analyst): "Covers" gains "settle cash to 10 millimes (BR-014)". Without it, the rule under the matrix ("Any action not in this table is Manager only") makes cash settlement Manager-only.
9. **[[Payments]]** (product-analyst):
   - item 1: the one-tap rule reworded as in item 6;
   - item 6: the rules of §2–§5 and §7; 1, 2 and 5-millime coins are legal tender but not in use (C2), and an exact typed amount is accepted (Point 1).
   - Proposed texts (need OK):

   | Resource key | FR | EN |
   |---|---|---|
   | Payment.Cash.MultipleOf10 | Montant en espèces : un multiple de 10 millimes, ou le montant exact dû. | Cash amount: a multiple of 10 millimes, or the exact amount due. |
   | Payment.Exact.A11y | Compte juste, {0} DT | Exact amount, {0} DT |
   | Receipt.Payment.Rounding | Arrondi | Rounding |
   | Z.Payment.Rounding | Arrondi espèces | Cash rounding |
10. **[[Receipts & Printing]]** (product-analyst):
    - Requirements, "Reference tickets": the reference sale gains "cash kept 17,430, change 2,570, `CashRounding` −3"; the reference refund gains "cash given back 8,110, `CashRounding` −4";
    - RCPT-031 (D. Totals, payments, footer): « Arrondi » prints −`Amount`, always signed (§8), first row of the payments block, only when the row exists; drop "(off by default, A4)"; acceptance « Espèces 20,000 » and « Rendu 2,573 » → « Arrondi +0,003 », « Espèces 20,000 », « Rendu 2,570 »; source ADR-010 §8 → ADR-014 / BR-014;
    - Receipt content proposal, row « Montant payé par le client et montant rendu »: « Rendu 2,573 » → « Rendu 2,570 »;
    - RCPT-052 (F. Refund receipt): « Espèces rendues 8,114 » → « Arrondi +0,004 », « Espèces rendues 8,110 ». The refund total, −8,114, is unchanged (RCPT-051, RCPT-053, mismatch M2, decision 3);
    - RCPT-001's negation list gains « Arrondi »; mismatch M3 (Mismatches, "With Receipt V1.1") stays until drawn.
11. **[[Receipt]] mockup** (ux-designer):
    - Other assumptions, "Not printed": drop "cash rounding (Q16, off, A4)";
    - What the page shows (Refund row), Layout rules ("Signs on a refund") and Open questions item 5: « Espèces rendues 8,114 » → 8,110, with « Arrondi +0,004 »;
    - Receipt V1.1.html: the « Arrondi » item of "Not printed in V1.1, on purpose", and the script's « Rendu » row (`paid - total`), which must use the cash kept and print the « Arrondi » row. The Versions row V1.1 and Receipt V1.html stay as history.
12. **[[Checkout]] and [[Directions]]** (ux-designer). Checkout V2 already draws the two keys, the reworded hint and covering-only notes (Checkout, V2, "Cash rounding"); what is left is the older text:
    - « Compte juste » as two keys, each with its accessible name (`Payment.Exact.A11y`): Directions, "Payment, first draft", the one-tap bullet (reworded as in item 6) and the "Not drawn yet" bullet (« cash rounding line when ADR-010 §8 is on »); Directions, "Texts (resource files, new for Payment)", `Payment.Exact`;
    - **`Payment.OneTapHint`** (Directions, "Texts (resource files, new for Payment)"), « Un appui enregistre la vente dès que le total est couvert. »: with rounding, the total is never "covered" by the lower key. Proposed (the designer's, Checkout V2): « Un appui enregistre la vente, sauf « Autre montant ». » / "One tap saves the sale, except "Other amount"." Not « … dès que le montant est réglé »: whether the amount is settled is exactly what the cashier is trying to judge (reviewer). **True only with covering-only notes** (Checkout V2 decision 1): a note that left something due would be a tap that saves nothing. **A change to a product-owner decision's wording: needs the product owner's OK;**
    - banknote preview (Directions, "Payment, first draft", banknote bullet, « rendu 2,573 »): the rounded change, « rendu 2,570 »; a note below the nearest payable amount is not shown (conditional on Checkout V2 decision 1);
    - Directions, Direction G2, "What changed from G", item 5: « Rendu 2,573 DT » → « Rendu 2,570 DT », and the singular « Compte juste » → the two keys;
    - Directions, Direction G2, texts table, `Payment.Banknote.A11y` example: « 20 DT, rendu 2,570 DT »;
    - Checkout, "Flows", item 8: « Rendu 2,573 DT » → « Rendu 2,570 DT »; Checkout V1.1.html, the after-sale view (`doneBody`): `2,573` → `2,570` (Checkout V1.html stays as history).
13. **[[Questions for the accountant]] Q16** (compliance-researcher): **done 2026-12-06.** The "Pourquoi" no longer says the rounding is off by default, and the priorities list makes Q16 a pilot gate.
14. **[[Feature Backlog]]:** add "Cash rounding per cashier" (C1) and "Cash below 10 millimes" (C2).
15. **Cash Register spec, Sprint 6:** the « Arrondi espèces » Z line, printed per §8, and the identity of §9.
16. **Pilot gate:** Q16 answered before the first real sale (lead: [[Roadmap]] or the pilot checklist).

## Tests (written before the code, `Pos.Domain.Tests` unless noted)
| Behaviour | Test |
|---|---|
| Note on 17,427: keeps 17,430, change 70, rounding −3 | `BR014_A4_Note_keeps_nearest_payable_amount` |
| Exactly 5 rounds the cash kept away from zero (sale and refund) | `BR014_Midpoint_rounds_cash_kept_away_from_zero` |
| A cash due of 1–4 (or a refund of −1…−4) gives a nearest payable amount of ±10, never 0 | `BR014_Nearest_payable_never_zero_for_nonzero_due` |
| Keys: payable amounts around what is still due; one key on a due ending in 0; upper only under 10; after a 10 DT partial, 7,420 / 7,430 | `BR014_Exact_keys_are_payable_amounts_around_due` |
| Lower key: rounding +7; upper key: rounding −3 | `BR014_Exact_keys_record_rounding_either_way` |
| 5,000 handed over on 5,008 stays partial; only « 0,010 » shows; then 5,010 kept, rounding −2 (M5) | `BR014_Tender_below_nearest_payable_stays_partial` |
| Typed 17,430 on 17,423 gives 10 back | `BR014_Tender_at_or_above_nearest_keeps_nearest` |
| Cash handed over is cumulative across cash tenders | `BR014_Cash_handed_over_is_cumulative` |
| A typed amount equal to the exact due is recorded with no rounding row (Point 1) | `BR014_Typed_exact_due_recorded_without_rounding` |
| Any other typed amount not a multiple of 10 is refused | `BR014_Typed_cash_must_be_multiple_of_10_or_exact_due` |
| Card is exact; mixed cash + card rounds nothing | `BR014_Card_part_is_never_rounded` |
| Ticket total and VAT lines equal those of the same cart paid by card | `BR014_Rounding_changes_neither_total_nor_vat` |
| Payments sum to the ticket total, sale and refund | `BR014_Payments_sum_to_ticket_total` |
| `Finalise` refuses an inconsistent settlement; nothing written, no number used. Sales: change ≠ tendered − amount, a zero cash amount, an amount neither payable nor the exact due, change with a non-nearest amount. Refunds: an amount other than the nearest payable (the exact due or the other payable amount), a non-null `Tendered` or `Change` | `BR014_Finalise_refuses_inconsistent_settlement` |
| At most one `CashRounding` row, only with a `Cash` row | `BR014_At_most_one_rounding_row_only_with_cash` |
| Refund of 2,427 gives back 2,430, rounding +3 | `BR014_Refund_cash_rounds_to_nearest` |
| Receipt and Z print −`Amount`, always signed (+0,003, -0,007); the printed column sums | `BR014_Rounding_printed_as_received_minus_sold` |
| Z: expected cash uses cash kept and signed cash movements; Σ methods + rounding = net sales | `BR014_Z_rounding_line_and_identity` |
| CHECKs reject a cash amount not a multiple of 10 (unless tendered = amount, not null), and a rounding outside −9…9 (real SQLite file) | `BR014_Payment_checks_reject_bad_cash_rows` (`Pos.Data.Tests`) |

*Note 2026-12-08 (product owner OK, factual):* since Sprint 1 task 6 (commit `796f80a`, branch `feat/data-schema`), `BR014_Payment_checks_reject_bad_cash_rows` covers the **four** Payment CHECKs of [[Data Model]] v8: `CK_Payment_CashMultipleOf10`, `CK_Payment_CashRounding`, `CK_Payment_TenderedCashOnly`, `CK_Payment_CashAddsUp`. The two added CHECKs enforce rules the Data Model already stated (tendered and change are cash only; kept + change = tendered, or both null). This ADR's decisions are unchanged.

## Open points
1. **Midpoint (refines the agreed design, doesn't change it).** §4 rounds the **cash kept**, not the change. At exactly 5 the two differ: rounding the change half away from zero gives 80 back on 17,425 paid with 17,500; this ADR gives 70. Recommendation: this ADR's rule, so a banknote-paid sale and its full refund mirror exactly (reason in §4).
2. **Point 1, exact typed amount** — **choix du product owner en attente.** Recommended: accept it (§2), because 1, 2 and 5-millime coins are legal tender and a till that can't record an exact payment would invent a rounding. Alternative: refuse it, and C2 grows back to "no exact cash below 10 millimes".
3. **M5, a banknote or typed amount equal to a lower payable amount below the nearest one** — **choix du product owner en attente.**
   - (a) **It stays partial** *(recommended, written in §4)*. On 5,008 with 5,000 handed over, « reste 0,008 » shows with the « 0,010 » key only. If Checkout V2 decision 1 holds, there is no « 5 DT » key on 5,008, so this only happens through « Autre montant ». Either the customer adds a 10-millime coin and the shop collects 2 more (example 8), or the shop lets 8 go with « Annuler » + « 5,000 » (two more taps), or the cashier taps the lower key « 5,000 » in the first place (no extra tap).
   - (b) **It settles at the lower amount**: one tap, and the shop gives up 5–9 millimes without the customer being asked for a coin.
   - **Why (a):** one rule per path. The keys are the only discretion (§3); notes and typed amounts follow the nearest payable amount. Every rounding against the shop above 5 millimes then traces to an explicit lower-key tap, which is what C1's report would look for. The cost of (a) falls only on a cashier who taps the note out of habit and then forgives the millimes, and the lower key on the same panel avoids it. *(The first version of this ADR recommended (b) because « reste 0,008 » couldn't be paid with the coins in use. That was wrong: a 10-millime coin pays it, keeping 5,010.)*
4. **Typed amount equal to the upper payable amount on a cash due ending in 1–4** gives 10 millimes back (example 7). Recommendation: keep; the confirm shows the change, and the upper key exists for "keep it".

## Status
**Accepted 2026-12-07 by the product owner** ("yes to all", from [[Acceptance 2026-12-07 - ADR-013 and ADR-014]], items 14.1–14.7), after the overnight wait and the reviewer's recheck. The six pending choices listed below and decision N (« Arrondi » printed signed) are decided **as recommended and written**. The "Changes to accepted text" list is now applied by each note's owner. §12 fallback stays conditional on accountant Q16f (pilot gate).

History: proposed (2026-12-06; revised the same day after each review, the last one the final review). Direction agreed by the product owner the same day, relayed by the lead.
*2026-12-07 (architect):* the "Pending" list below was pending until 2026-12-07. The acceptance decided all six choices as written. The « choix du product owner en attente » and "needs the product owner's OK" markers in the body stay as history.
**Pending: six product-owner choices (« choix du product owner en attente » or "needs the product owner's OK"), the recommended option written in:**
1. Point 1: accept a typed cash amount equal to the exact due (§2; open point 2).
2. M5: a note or typed amount below the nearest payable amount stays partial (§4; open point 3).
3. The decision-4 rewording of the one-tap rule (§4, "The one-tap rule changes with this"; Changes item 6).
4. Checkout V2 decision 1 (only show banknotes that cover the amount due), together with the `Payment.OneTapHint` text « Un appui enregistre la vente, sauf « Autre montant ». » (Changes item 12), which is true only with that decision.
5. The four resource texts of Changes item 9: `Payment.Cash.MultipleOf10`, `Payment.Exact.A11y`, `Receipt.Payment.Rounding`, `Z.Payment.Rounding`.
6. Open points 1 (round the cash kept, not the change) and 4 (typing the upper payable amount gives 10 back), confirmed as recommended on acceptance.

**Product-owner choices made (2026-12-06):**
1. §12 is written now, with the ADR still proposed, so an answer to Q16f needs no new design.
2. §12, refunds under the fallback: the cash due is given back rounded **away from zero** to 10 (−2,421 gives back 2,430).
3. §8, decision N: « Arrondi » prints with its sign, as its effect on the total (« Arrondi +0,003 », « Arrondi -0,002 »), like the discount rows; the Z line « Arrondi espèces » the same way.

A fiscal ADR: accept after the overnight wait and a review (CLAUDE.md, Decisions). Decided before or together with ADR-013 ("Sequencing"). Pilot gate: Q16 answered before the first real sale (§6).
*Revised 2026-12-06 (architect):* §12 added, the fallback if Q16f says rounding up is not allowed (product owner decision: the ADR stays proposed with the fallback written in). The decision of §1–§11 is unchanged.
*Revised 2026-12-06, after the second review (architect):*
- §12, refund bullet: recorded as the product owner's choice (above); it was written as decided without saying who decided.
- "Sequencing" and Changes item 4: ADR-013's cash-rounding passages are amended (done); ADR-013's Status says it is decided with or after this ADR.
- Changes item 1: BR-014 is reserved in [[Business Rules]]; the BR-008 and BR-011 rows are cited by ID.
- Changes item 10: the Receipt content proposal row « Rendu 2,573 » added (it was missing).
- Changes items 12 and 13: Checkout V2 already draws the rounding (item 12 lists only the older text); Q16 « Pourquoi » is done.
- Every cross-note reference (Context, §5, §7, §8, worked examples 4 and 12, Changes items 1–3 and 7–12) now cites a section, row or item, not a line number. The HTML files are cited by their visible section or function.
None of these changes the decision of §1–§12; the overnight wait is unchanged (earliest acceptance 2026-12-07).
*Revised 2026-12-06, after the final review (architect):*
- Status, "Pending": the list is complete, six choices (was four): Checkout V2 decision 1 joins the `Payment.OneTapHint` text; the four resource texts of Changes item 9 and open points 1 and 4 are added. Context's last paragraph gives the same count and both markers.
- §12: the exact typed amount is marked "if Point 1 is accepted" (twice); "What changes" lists the three §5 `Finalise` re-check rules the fallback changes (sale: `Change > 0` ⇒ lower payable amount, as the reviewer asked; and two the reviewer didn't list but which follow from §12: a sale's cash amount can no longer be the upper payable amount, and a refund rounds away from zero, decision A) and their test `BR014_Finalise_refuses_inconsistent_settlement`.
- *Reviewer recheck:* §12 "What changes" reads "all three, with their test" and adds the `CashSettlement` tests of the Tests table (note, midpoint, keys, partial, refund).
*2026-12-06: product owner decision N, « Arrondi » printed signed.* §8 (new "Always printed with its sign" bullet; the Z line « Arrondi espèces » signed the same way), §10, the worked-examples intro and rows 1, 3, 4, 6, 8 and 12, Changes items 10 and 11, and the print test row now show the sign (« Arrondi +0,003 », « Arrondi -0,002 »). Stored values and the `CashRounding` sign are unchanged; only the printed form changes.

Sources: [[Legal & Fiscal Compliance]], "Cash denominations and cash rounding (added 2026-12-06)" (all ⚠️: press citing the Banque Centrale, no BCT text read), and the research round of 2026-12-06, R2, R7 and R9. Main article: [Tunisie Numérique, 06/05/2026](https://www.tunisienumerique.com/tunisie-les-pieces-de-1-2-et-5-millimes-toujours-en-circulation-malgre-leur-quasi-disparition/), whose 2025 table by denomination the compliance note extracted ("Banknotes and coins in circulation").
