---
status: proposed
date: 2026-12-06
---
# ADR-014 Cash rounding

## Context
- **The fact (product owner, 2026-12-06, [[Payments]] item 6, l.22):** customers pay with coins of 1 DT, 2 DT, 100, 50, 20 and 10 millimes. In practice the smallest coin is **10 millimes**. A total such as « 17,427 DT » can't be paid exactly in cash.
- **Practice today, on 17,427:** some customers hand over 17,500 and get 70 millimes back; others pay 17,420 straight. The rounding goes either way and is settled at the counter.
- **What the accepted text says:** [[ADR-010 Money VAT rounding and Z report]] §8 (l.56–59) makes cash rounding a store setting, **off by default**, until the accountant answers (🅰️ A4, [[Questions for the accountant]] Q16, l.78). The [[Data Model]] carries it as "cash rounding step (off by default)" in `StoreSettings` (l.115) and already lists the payment method `CashRounding` (l.226).
- **Why "off" is now wrong.** With rounding off, a 17,427 cash sale records 17,427 of cash while 17,420 or 17,430 enters the drawer. That is a few millimes of false data on most cash tickets, and a Z that never balances. ADR-010 treated rounding as an edge case. The product owner's fact makes it the normal case.
- **Legal tender is wider than practice.** The 1, 2 and 5-millime coins are still legal tender, though nearly gone from daily use (Tunisie Numérique, citing Banque Centrale figures for 2025; graded 🟡, press). So "can't be paid exactly" is true at the counter, not in law. This is why A4 stays an assumption (Q16).
- **Rejected input.** The product owner first proposed typing what was received and what was given back on every cash sale. The lead advised against it and the product owner agreed: it breaks the one-tap rule ([[Sale finalisation]], "One-tap tenders and mis-taps"; [[Checkout]] decisions 1 and 4), doubles the typing at 20–50 customers a day, and the change is computable.
- **Settings or code.** [[ADR-013 Shop fiscal settings]] §1 (proposed, l.52–56): a setting only for what differs per shop; rules are code. Its l.76 and follow-up 4 (l.187) still keep the cash-rounding opt-in in `StoreSettings` until Q16. This ADR settles that point (§6 below).

The product owner agreed the direction on 2026-12-06. This is a fiscal ADR: accept after the overnight wait and a review (CLAUDE.md, Decisions).

## Decision

### 1. Terms
- **Cash due:** what is still to pay when the cash tender is made. It is the ticket total minus the non-cash tenders already added. It is exact, to the millime.
- **Payable amounts:** the multiples of 10 millimes just below and just above the cash due. For 17,427 they are 17,420 and 17,430. When the cash due ends in 0, there is one payable amount: the cash due itself.
- **Nearest payable amount:** the cash due rounded to 10 millimes, **half away from zero** (BR-008's rule, applied with a step of 10). 17,427 → 17,430; 17,423 → 17,420; 17,425 → 17,430; −2,425 → −2,430.
- **Cash kept:** the cash that stays in the drawer for this ticket (negative on a refund: the cash given back).

### 2. Cash is always a multiple of 10 millimes
- The cash tendered, the change, and the cash kept are always multiples of 10 millimes.
- A typed cash amount that is not a multiple of 10 is refused at entry (proposed text in "Changes", Payments).
- Card amounts stay exact to the millime. Rounding touches **cash only**.

### 3. « Compte juste » becomes two keys
- The payment panel shows **the two payable amounts** around the cash due: « 17,420 » and « 17,430 ». One tap commits the sale, as today (decision 4).
- When the cash due ends in 0, there is one key.
- When the lower payable amount would be 0 (a cash due under 10 millimes), only the upper key shows. A sale where no cash changes hands is not rounding.
- **The lower key** keeps 17,420; the shop gives up 7 millimes. **The upper key** keeps 17,430; the shop keeps 3 more. No change is given either way.

### 4. A banknote key or a typed amount: change to the nearest 10
For a cash tender **T** (a multiple of 10) on a cash due **d**:
- **T below the lower payable amount:** a partial tender. Nothing commits; d − T stays due, exact. Nothing is rounded yet.
- **T equal to the lower payable amount:** settled, as the lower key. Cash kept = T, change = 0.
- **T at or above the nearest payable amount:** settled. **Cash kept = the nearest payable amount; change = T − cash kept.**
- In short: cash kept = the smaller of T and the nearest payable amount. Only the upper « Compte juste » key keeps more than the nearest payable amount.
- **At exactly 5 millimes, the cash kept rounds away from zero:** 17,425 paid with 20 DT keeps 17,430 and gives back 2,570. The change is derived from the cash kept, never rounded on its own.
  - **Why round the cash kept, not the change:** the cash kept is the fiscal amount (on the `Cash` row and in the Z's expected cash), so it gets the rule. The same function then rounds a refund (§7), so a full refund of a 17,425 sale paid with a note gives back exactly the 17,430 that was kept. Rounding the change half away from zero (75 → 80) would keep 17,420 on the sale and pay back 17,430 on the refund: 10 millimes lost on every such round trip.
  - Cost: at exactly 5 the shop keeps 5 millimes on a sale. Over many tickets with an even spread of last digits, that is about +0,5 millime per note-paid ticket for the shop: about 25 millimes a day at 50 tickets.
- A typed amount keeps its « Valider » (decision 4), which shows the change before the commit.

### 5. The rounding line
- The difference between the ticket total and what was paid (cash kept + card) is recorded **automatically on its own payment row**, method `CashRounding`. `Amount` = ticket total − Σ other payments. It is between **−9 and +9 millimes**, and never 0 (no row when there is no rounding).
  - **Positive:** the shop received less cash than the total (lower key, or a note with the cash due ending in 1–4).
  - **Negative:** the shop kept more than the total.
- **The payments still sum exactly to the ticket total.** This is today's `Finalise` check, unchanged.
- **The ticket total stays exact. VAT is unchanged:** computed on the ticket total by BR-007, as for any ticket. The rounding is a settlement of the payment, not a price change.
- **A gap of 10 millimes or more is not rounding.** It is a ticket discount, with its permission (`TicketDiscount`: override for a Cashier, [[Users & Roles]] l.74; [[ADR-012 Users roles and permissions]] §2). The rule in §4 enforces this: a tender below the lower payable amount never settles.
- **Who computes it:** a pure function in Pos.Domain (`CashSettlement`), called by the cart for the screen and re-checked by `TicketFinalisation`. It has no setting and no IO. The cashier never types a rounding amount.
- **No audit entry.** The `CashRounding` row on a ticket that carries `CashierId` is the record (ADR-012 §6: an action with its own record gets no separate entry). It needs no `Authorization`: it is not in the permission matrix and allows nothing beyond the 9-millime band.

### 6. A rule in code, always on; no store setting
- **The step, 10 millimes, is a constant in Pos.Domain.** It describes the coins in use across the country, not one shop.
- **Rounding applies to every cash payment in every shop.** There is no opt-in, and nothing to set at first run.
- **Why not a setting, even "on by default":**
  - "Off" records cash that never entered the drawer, on most cash tickets. A choice whose only other value is false data is not a real choice.
  - A shop with no cash is not affected, so no shop needs it off.
  - ADR-013 §1 (proposed): a setting only for what differs per shop; rules are code with a named assumption. Cash rounding is the same for every shop.
- **While Q16 is unanswered:** the code holds 🅰️ **A4**, reworded: *cash may be settled to the nearest 10 millimes either way; the difference is recorded as a separate payment line, outside the ticket total and the VAT base.* Its tests are named `BR014_A4_…`.
- **If the accountant answers differently:** one release changes `CashSettlement` (for example, rounding recorded as a discount). Tickets already written keep their rows (append-only), and each one shows its rounding openly. That is the best state to be in when the answer comes.
- **Interaction with ADR-013, still proposed:** ADR-013 l.76 and follow-up 4 (l.187) keep the opt-in in `StoreSettings` until Q16. That conflicts with this section. ADR-013 should drop the cash-rounding opt-in from both places before it is accepted (listed in "Changes"). If ADR-013 is accepted first as written, a dated note on its l.76 points here. If this ADR is rejected, ADR-013 stands as written.
- **ADR-010 §8 (accepted)** carries a dated note pointing here. Its ticket-stamp bullet is not affected.

### 7. Refunds
- **A refund's cash part rounds to the nearest payable amount, half away from zero.** There are no two keys: the drawer pays out, and the till says how much.
  - A refund of 2,427 gives back 2,430. `Cash` = −2,430, `CashRounding` = +3. The payments still sum to the refund total, −2,427.
  - At exactly 5 the customer gets 5 more: −2,425 gives back 2,430.
- **The original's rounding is not copied.** Refund lines mirror the original lines (BR-011); payments are computed on the refund ticket, like its VAT.
- **A card refund is exact,** with no rounding.
- A `CashRounding` row takes either sign on a sale or a refund. The refund sign rule ([[Data Model]] l.21) covers lines, totals and the `Cash` and `Card` rows.
- This answers [[Refund]] open point 2 (l.134).

### 8. Z report
- **Expected cash** = opening float + Σ `Cash.Amount` (cash kept, sales and refunds) + cash in − cash out. It already matches the drawer, because `Cash.Amount` is what was kept.
- **The Z shows the session's rounding on its own line,** « Arrondi espèces » = Σ `CashRounding.Amount`, signed as stored. It is a `ZReportPaymentLine` with method `CashRounding`. ADR-010 §9's "cash rounding total if on" becomes: always, when not 0.
- **Identity, tested:** Σ cash + Σ card + Σ rounding = net sales (sales − refunds, TTC). The VAT lines, the net sales and the two perpetual totals (BR-010) are unchanged by rounding.
- Layout and wording of the Z: Cash Register spec, Sprint 6.

### 9. Receipt
- **« Arrondi » is printed when the ticket has a `CashRounding` row.** It shows **−`Amount`**: its effect on what the customer pays, the same convention as « Remise » (RCPT-022) and the refund's effect lines. RCPT-001 allows a negation of a stored field.
- It is the first row of the payments block, before « Espèces », so the receipt reads as a sum: TOTAL 17,427 + Arrondi 0,003 = Espèces 17,500 − Rendu 0,070.
- Why print it: without it the customer sees 3 millimes the receipt doesn't explain. Whether the law requires it is part of Q5 and Q16; it costs one row either way.
- The wording on a refund receipt is left to the receipt spec (open point 4).

### 10. Business rule
**BR-014** (to add on acceptance): *Cash is settled in multiples of 10 millimes. « Compte juste » offers the two payable amounts around the cash due; any other cash tender keeps the smaller of what was handed over and the cash due rounded to 10 millimes half away from zero, and gives the rest as change. Refunds give back the cash due rounded the same way. The difference from the ticket total (−9 to +9 millimes) is its own `CashRounding` payment row: the ticket total and its VAT never change. A gap of 10 millimes or more is a discount, not rounding. Card amounts are exact.* Source: ADR-014 (assumption A4, Q16).

## Worked examples
All rows are `Payment` rows. Σ = the sum of the `Amount` column, which always equals the ticket total.

| # | Case | Cash row (Amount / Tendered / Change) | Other rows | Σ | Receipt (payments block) |
|---|---|---|---|---|---|
| 1 | 17,427 DT, customer hands 17,500 (typed, « Valider ») | 17,430 / 17,500 / 70 | `CashRounding` −3 | 17,427 | Arrondi 0,003 · Espèces 17,500 · Rendu 0,070 |
| 2 | 17,427 DT, lower key « 17,420 » | 17,420 / 17,420 / 0 | `CashRounding` +7 | 17,427 | Arrondi -0,007 · Espèces 17,420 |
| 3 | 17,427 DT, upper key « 17,430 » | 17,430 / 17,430 / 0 | `CashRounding` −3 | 17,427 | Arrondi 0,003 · Espèces 17,430 |
| 4 | 17,423 DT, « 20 DT » key | 17,420 / 20,000 / 2,580 | `CashRounding` +3 | 17,423 | Arrondi -0,003 · Espèces 20,000 · Rendu 2,580 |
| 5 | 17,425 DT, « 20 DT » key (exactly 5) | 17,430 / 20,000 / 2,570 | `CashRounding` −5 | 17,425 | Arrondi 0,005 · Espèces 20,000 · Rendu 2,570 |
| 6 | 17,423 DT, customer hands 17,430 (typed) | 17,420 / 17,430 / 10 | `CashRounding` +3 | 17,423 | Arrondi -0,003 · Espèces 17,430 · Rendu 0,010 |
| 7 | Mixed, 17,427 DT: « 10 DT » key (partial, 7,427 left), then « Carte » | 10,000 / 10,000 / 0 | `Card` 7,427 | 17,427 | Espèces 10,000 · Carte 7,427 |
| 8 | Refund of one cash-paid line of 2,427 DT | −2,430 / — / — | `CashRounding` +3 | −2,427 | Espèces rendues 2,430 (Arrondi wording: open point 4) |

- **Example 6** is deliberate: the customer handed 17,430, so the till gives 10 millimes back and keeps the nearest payable amount. If the customer means "keep it", the cashier taps the upper « Compte juste » key instead.
- **Example 7, other order:** today « Carte » always covers the rest ([[Sale finalisation]] l.209), so card is the last tender and no rounding happens. If the Payment spec ever allows a typed partial card amount (card 7,000 first), the cash due becomes 10,427 and the keys show « 10,420 » and « 10,430 ».
- **A session of examples 1, 2, 3 and 8:** net sales = 3 × 17,427 − 2,427 = 49,854. Σ cash = 17,430 + 17,420 + 17,430 − 2,430 = 49,850. Σ rounding = −3 + 7 − 3 + 3 = +4. 49,850 + 4 = 49,854. Expected cash = opening float + 49,850, which is what the drawer holds.

## Options considered
1. **Off by default, a store setting** (ADR-010 §8 as accepted). Rejected: "off" records cash that never entered the drawer on most cash tickets.
2. **The cashier types the amount received and given back on every cash sale** (the product owner's first proposal). Rejected by the product owner on the lead's advice: it breaks the one-tap rule, doubles the typing, and the change is computable.
3. **Rounding as a discount or surcharge on the ticket** (total becomes 17,420 or 17,430, VAT recomputed). Rejected for now: the total would depend on the tender, a negative rounding would be a surcharge with no clear VAT treatment, and the shelf prices would no longer sum to the ticket total. Kept as the likely change if the accountant requires it (A4); it stays inside `CashSettlement` and the VAT input.
4. **One fixed rule (always nearest), with no cashier choice.** Rejected: practice at the counter goes both ways (Context). A till that refuses the customer's 17,420 forces the cashier to type a discount for 7 millimes.
5. **Two keys + nearest on other tenders, with the rounding as its own payment row** *(chosen)*.

## Consequences
- ✅ The drawer, the `Cash` rows and the Z's expected cash agree on every cash ticket.
- ✅ The ticket total, VAT and perpetual totals are exactly what they would be for a card payment.
- ✅ One tap still commits. Scan → pay stays at 3 interactions.
- ✅ Every millime of rounding is on a fiscal row, per ticket and per cashier.
- ⚠️ **Shop and customer can each lose up to 10 millimes on a sale and its refund.** A sale on the lower key (17,427 kept as 17,420) refunded in full gives back 17,430. This follows from the rules; it is one coin.
- ⚠️ **A4 is applied before the accountant answers.** If the answer is "record it as a discount", the fix is one release; past tickets keep their rows.
- ⚠️ **A mis-tap between the two keys** costs at most 10 millimes in the drawer: one more row for the mis-tap table in [[Sale finalisation]].

### Compromises (each with its real fix)
| # | Compromise | Why accepted now | Real fix → Feature Backlog (lead to add) | Trigger |
|---|---|---|---|---|
| C1 | **Cashier discretion within 9 millimes, with no control.** A cashier who taps the lower key when the customer handed the upper amount can pocket 10 millimes; the drawer still balances. At most about 0,500 DT a day at 50 cash tickets. | It is the practice at the counter; the amounts are tiny; every rounding is already on a row with the cashier | **"Cash rounding per cashier":** the X and Z reports show the count and sum of `CashRounding` rows per cashier, so a total that always runs against the shop is visible. The data exists; it's a query and a report line | A pilot shop where someone other than the owner works the till, or the owner asks |
| C2 | **No exact cash below 10 millimes.** The 1, 2 and 5-millime coins are legal tender. A customer who pays 17,427 exactly can't be recorded as such; the cashier uses a key and the drawer is a few millimes over. | The product owner's fact: these coins are not used at the counter. The press source reports them nearly gone (🟡) | **"Cash below 10 millimes":** accept a typed cash amount to the millime; the rounding rule applies only to what is left | A pilot shop takes 5-millime coins, or the accountant (Q16) says the customer must be able to pay exactly |

## Changes to accepted text, on acceptance
**Now, while proposed (the lead):**
- **[[ADR Index]]:** add `014 | [[ADR-014 Cash rounding]] | proposed | 2026-12-06`.
- **[[ADR-010 Money VAT rounding and Z report]] §8:** a dated note pointing here is added with this ADR (architect, 2026-12-06).

**On acceptance:**
1. **[[Business Rules]]:**
   - add **BR-014** (text in §10);
   - BR-008 (l.14), dated note: "to the millime" covers every fiscal computation; settling cash to 10 millimes is BR-014, which uses the same half-away-from-zero rule with a step of 10.
2. **[[ADR-010 Money VAT rounding and Z report]]:** mark the §8 note as resolved. The cash-rounding bullet of §8 is superseded by ADR-014; the stamp bullet stands. §9 "cash rounding total if on" reads as §8 of this ADR.
3. **[[ADR-013 Shop fiscal settings]]** (proposed; architect edits before its acceptance, or a dated note if accepted first):
   - l.76: "the ticket stamp and cash-rounding opt-ins stay in `StoreSettings`" → only the stamp stays; cash rounding is code (ADR-014 §6);
   - follow-up 4, l.187: delete "the cash-rounding step stays as today until Q16 is answered".
4. **[[Data Model]]:**
   - l.115 `StoreSettings`: remove "cash rounding step (off by default)";
   - l.226 Payment `Method`: source becomes ADR-014 / BR-014;
   - Payment, new CHECK constraints in the table's migration: `Method <> 'Cash' OR (Amount % 10 = 0 AND COALESCE(Tendered, 0) % 10 = 0 AND COALESCE(Change, 0) % 10 = 0)`; `Method <> 'CashRounding' OR (Amount BETWEEN -9 AND 9 AND Amount <> 0 AND Tendered IS NULL AND Change IS NULL)`. "At most one `CashRounding` row, and only next to a `Cash` row" spans rows: a domain test;
   - l.21 refund sign convention: add "a `CashRounding` row takes either sign";
   - l.159 `CashExpected`: opening float + Σ `Cash.Amount` + cash in − cash out;
   - l.163 `ZReportPaymentLine`: includes a `CashRounding` line when not 0; Σ per-method lines = net sales.
5. **[[Sale finalisation]]:**
   - l.162: "cash rounding if on" → "`CashRounding` when not 0 (BR-014)";
   - l.207: « Compte juste » is two keys, the payable amounts around the cash due (one when it ends in 0; upper only when the lower is 0);
   - l.208: a banknote key keeps the smaller of the note and the nearest payable amount; change = the rest;
   - l.212: `Amount` = cash kept (a multiple of 10), `Tendered` and `Change` multiples of 10;
   - mis-tap table: new row "wrong « Compte juste » key": records right except the rounding split; drawer off by 10 millimes; nothing to recover;
   - l.263 and the rules table: add BR-014; ADR-010 §8 → ADR-014.
6. **[[Refund]]:** close open point 2 (l.134) per §7; l.73 "refund payment = the negative total, cash by default" → the cash part rounded to the nearest 10 (BR-014), with a `CashRounding` row; l.85 Payments may include `CashRounding`.
7. **[[Payments]]** (product-analyst): item 6 gets the rules of §2–§5 and §7; add that 1, 2 and 5-millime coins are legal tender but unused (C2). Proposed texts (need OK):
   | Resource key | FR | EN |
   |---|---|---|
   | Payment.Cash.MultipleOf10 | Montant en espèces : un multiple de 10 millimes. | Cash amount: a multiple of 10 millimes. |
   | Receipt.Payment.Rounding | Arrondi | Rounding |
8. **[[Receipts & Printing]]** (product-analyst): RCPT-031 (l.121): « Arrondi » prints −`Amount`, first row of the payments block, only when the row exists; drop "(off by default, A4)"; add acceptance examples 1 and 2 of this ADR; RCPT-001's negation list gains « Arrondi »; mismatch M3 (l.180) stays until drawn.
9. **[[Receipt]] mockup** (ux-designer): l.68 drop "cash rounding (Q16, off, A4)" from "Not printed"; draw « Arrondi » in the next version (also [[Receipt]] V1.1.html l.149).
10. **[[Checkout]] / Directions** (ux-designer): « Compte juste » as two keys (Directions.md l.103, l.111, l.131 `Payment.Exact`); the two amounts are the labels' main figures. Keys stay one tap.
11. **[[Questions for the accountant]] Q16** (compliance-researcher, rewording in parallel): the question should cover (a) settling cash to 10 millimes either way at the counter; (b) recording it as a payment line outside the ticket total and the VAT base; (c) whether that is acceptable while 1, 2 and 5-millime coins are legal tender; (d) the Z line. The "Pourquoi" (l.79) no longer says "désactivé par défaut".
12. **[[Feature Backlog]]:** add "Cash rounding per cashier" (C1) and "Cash below 10 millimes" (C2).
13. **Cash Register spec, Sprint 6:** the « Arrondi espèces » Z line and the identity of §8.

## Tests (written before the code, `Pos.Domain.Tests` unless noted)
| Behaviour | Test |
|---|---|
| Note on 17,427: keeps 17,430, change 70, rounding −3 | `BR014_A4_Note_keeps_nearest_payable_amount` |
| Exactly 5 rounds the cash kept away from zero (sale and refund) | `BR014_Midpoint_rounds_cash_kept_away_from_zero` |
| Keys: 17,420 / 17,430; one key on a total ending in 0; upper only under 10 | `BR014_Exact_keys_are_payable_amounts_around_due` |
| Lower key: rounding +7; upper key: rounding −3 | `BR014_Exact_keys_record_rounding_either_way` |
| Typed 17,430 on 17,423 gives 10 back | `BR014_Typed_tender_keeps_smaller_of_tender_and_nearest` |
| A tender below the lower payable amount is partial | `BR014_Tender_below_lower_payable_is_partial` |
| A typed cash amount not a multiple of 10 is refused | `BR014_Typed_cash_must_be_multiple_of_10` |
| Card is exact; mixed cash + card rounds nothing | `BR014_Card_part_is_never_rounded` |
| Ticket total and VAT lines equal those of the same cart paid by card | `BR014_Rounding_changes_neither_total_nor_vat` |
| Payments sum to the ticket total, sale and refund | `BR014_Payments_sum_to_ticket_total` |
| Refund of 2,427 gives back 2,430, rounding +3 | `BR014_Refund_cash_rounds_to_nearest` |
| Z: expected cash uses cash kept; Σ methods + rounding = net sales | `BR014_Z_rounding_line_and_identity` |
| CHECKs reject a cash amount not a multiple of 10 and a rounding outside −9…9 (real SQLite file) | `BR014_Payment_checks_reject_bad_cash_rows` (`Pos.Data.Tests`) |

## Open points
1. **Midpoint (refines the agreed design, doesn't change it).** §4 rounds the **cash kept**, not the change. At exactly 5 the two differ: rounding the change half away from zero gives 80 back on 17,425 paid with 17,500; this ADR gives 70. Recommendation: this ADR's rule, so sale and refund are exact mirrors (reason in §4).
2. **Legal tender includes 1, 2 and 5 millimes** (Context). The agreed premise "can't be paid exactly" holds at the counter, not in law. Recommendation: keep 10 as the step (product owner's fact), C2 as the named compromise, and make Q16 ask it.
3. **Typed amount equal to the upper payable amount on a cash due ending in 1–4** gives 10 millimes back (example 6). Recommendation: keep; the confirm shows the change, and the upper key exists for "keep it".
4. **Refund receipt wording for « Arrondi »:** the refund receipt already prints « Espèces rendues » as a positive amount. Whether « Arrondi » on a refund prints −`Amount` too, or a reworded line, is for the receipt spec (product-analyst, ux-designer). No fiscal effect.

## Status
proposed (2026-12-06). Direction agreed by the product owner the same day, relayed by the lead. A fiscal ADR: accept after the overnight wait and a review (CLAUDE.md, Decisions). Independent of ADR-013's acceptance; see §6 for the interaction.

Source for coins in circulation: [Tunisie Numérique, « les pièces de 1, 2 et 5 millimes toujours en circulation malgré leur quasi-disparition »](https://www.tunisienumerique.com/tunisie-les-pieces-de-1-2-et-5-millimes-toujours-en-circulation-malgre-leur-quasi-disparition/) (press, 🟡, not read in full; figures attributed to the Banque Centrale de Tunisie).
