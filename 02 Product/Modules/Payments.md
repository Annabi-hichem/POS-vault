---
status: idea
type: module
---
# Payments

## Purpose
Cash, card (payment terminal), split payment, vouchers, change calculation, refunds.

## Features
- [ ] 

## To specify (added 2026-12-05)
> A stub until the Payment spec is written (Sprint 5). Sources: [[Sale finalisation]] (One-tap tenders and mis-taps; Open points 6 and 7), [[Refund]] open point 1.

1. **The one-tap rule** *(reworded 2026-12-07: [[ADR-014 Cash rounding]] §4, "The one-tap rule changes with this", accepted; product owner items 14.3 and 14.4 of [[Acceptance 2026-12-07 - ADR-013 and ADR-014]])*. A tap commits the sale with no confirm when it is: a « Compte juste » key (it settles at its own amount); cash that brings the **cash handed over** (the sum of the ticket's cash tenders) to the **nearest payable amount** (the cash due rounded to 10 millimes) or to the exact amount due; or « Carte », which covers the rest exactly. Since the payment sheet shows only the banknotes that reach the nearest payable amount (Checkout V2 decision 1, confirmed in 14.4), this reduces to: **every key commits in one tap, except « Autre montant »**, whose typed amount keeps « Valider » (it shows the change before the commit). Effect unchanged from decision 4: one tap once nothing payable is left. Every tender key is disabled from the committing tap. Hint text: `Payment.OneTapHint` « Un appui enregistre la vente, sauf « Autre montant ». » (approved in 14.4; true only with covering-only notes).
2. **« Carte » only after the terminal has approved.** A flow rule with a hint on the panel (proposed text `Payment.Card.Hint`). Recovery after a decline: card refund and new sale. Two-step fallback: [[Feature Backlog]] "Card two-step confirmation".
3. **A single cash row per ticket:** `Amount` = cash applied (the **cash kept**, a multiple of 10 or the exact due, ADR-014 §4), `Tendered` = sum handed over, `Change` = the excess ([[Data Model]], Payment). The receipt prints it ([[Receipts & Printing]] RCPT-031).
4. **Partial tenders:** a tender that leaves something due is only added to the screen; « Annuler » drops the uncommitted tenders and nothing is written. Mixed cash + card; card never above what is still due (no cashback). The banknote key values are still to set.
5. **The refund method is chosen**, not forced to cash ([[Refund]] open point 1). Every mis-tap recovery path now requires it: a wrong method or a declined card is cancelled by a refund **with the recorded method**. A cash refund against a wrong card record doubles the error.

6. **Cash in use (product owner, 2026-12-06):** customers also pay with **coins of 1 DT, 2 DT, 100, 50, 20 and 10 millimes**. The smallest coin is **10 millimes**, so a total such as 17,427 DT **can't be paid exactly in cash**: every cash sale whose total doesn't end in 0 leaves a few millimes between the recorded cash and the drawer. It now looks like the normal case, not an edge case. **Practice today (product owner, 2026-12-06), on a 17,427 total:** some customers pay 17,500 and take the change in 10-millime coins; others pay 17,420 directly. The rounding goes either way and is settled at the counter, not by one fixed rule.
   - **Decided: [[ADR-014 Cash rounding]], accepted 2026-12-07** (BR-014; it supersedes ADR-010 §8's "off by default" for cash). Rules for the Payment spec (Sprint 5):
     - **Cash is a multiple of 10 millimes, or the exact amount due** (§2). A typed amount equal to the exact cash due (17,427) is accepted and recorded with no rounding row (Point 1, item 14.1): 1, 2 and 5-millime coins are still legal tender, though not in practical use ([[Legal & Fiscal Compliance]], "Banknotes and coins in circulation", ⚠️). Any other typed amount that is not a multiple of 10 is refused. Card amounts stay exact.
     - **« Compte juste » becomes two keys**, the payable amounts around what is still due (« 17,420 », « 17,430 »; after a 10 DT partial tender, « 7,420 » / « 7,430 »); one key when the due ends in 0; only the upper key when the lower would be 0 (§3). The keys are the only discretion.
     - **A banknote or a typed amount** settles once the cash handed over reaches the nearest payable amount (half away from zero: 17,425 → 17,430), keeps that amount and gives the rest as change (17,427 paid with 20 DT: kept 17,430, change 2,570). Below it, the tender stays partial and nothing is rounded yet (M5, item 14.2). At exactly 5 millimes the **cash kept** rounds, not the change; typing the upper payable amount on a due ending in 1–4 gives 10 back (open points 1 and 4, item 14.6) (§4).
     - **The difference is its own payment row**, `CashRounding`, −9 to +9 millimes, never 0, computed by `CashSettlement` in Pos.Domain; the cashier never types it. The ticket total and its VAT don't change; the payments still sum to the total. A gap of 10 millimes or more is a ticket discount, with its permission (§5). Settling cash is part of the `Sale` action ([[Users & Roles]], Permission matrix, `Sale` row).
     - **Refunds:** the cash part rounds to the nearest payable amount, half away from zero (2,427 → 2,430 given back); no keys; a card refund is exact; the original's rounding is not copied (§7).
     - **Named compromises** (ADR-014 C1, C2; [[Feature Backlog]] "Cash rounding per cashier" and "Cash below 10 millimes"): a cashier's choice between the two keys has no control beyond the per-ticket record; a tender mixing 1, 2 or 5-millime coins **with** change can't be recorded as such.
     - **Pilot gate:** built on assumption A4 until accountant Q16 is answered, before the first real sale (§6). If Q16f forbids rounding up, ADR-014 §12 applies (one key, always the customer's favour).
   - **Texts approved 2026-12-07** (item 14.5; ADR-014 "Changes to accepted text", item 9):

     | Resource key | FR | EN |
     |---|---|---|
     | Payment.Cash.MultipleOf10 | Montant en espèces : un multiple de 10 millimes, ou le montant exact dû. | Cash amount: a multiple of 10 millimes, or the exact amount due. |
     | Payment.Exact.A11y | Compte juste, {0} DT | Exact amount, {0} DT |
     | Receipt.Payment.Rounding | Arrondi | Rounding |
     | Z.Payment.Rounding | Arrondi espèces | Cash rounding |

## Business rules
- see [[Business Rules]]

## Data involved
- see [[Data Model]]

## Open questions
- 
