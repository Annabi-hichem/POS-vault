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

1. **The one-tap rule.** The tender that makes the payments cover the amount due commits the sale with no confirm (« Compte juste », a banknote key, « Carte »). A typed cash amount keeps « Valider ». Every tender key is disabled from the committing tap.
2. **« Carte » only after the terminal has approved.** A flow rule with a hint on the panel (proposed text `Payment.Card.Hint`). Recovery after a decline: card refund and new sale. Two-step fallback: [[Feature Backlog]] "Card two-step confirmation".
3. **A single cash row per ticket:** `Amount` = cash applied, `Tendered` = sum handed over, `Change` = the excess ([[Data Model]], Payment). The receipt prints it ([[Receipts & Printing]] RCPT-031).
4. **Partial tenders:** a tender that leaves something due is only added to the screen; « Annuler » drops the uncommitted tenders and nothing is written. Mixed cash + card; card never above what is still due (no cashback). The banknote key values are still to set.
5. **The refund method is chosen**, not forced to cash ([[Refund]] open point 1). Every mis-tap recovery path now requires it: a wrong method or a declined card is cancelled by a refund **with the recorded method**. A cash refund against a wrong card record doubles the error.

6. **Cash in use (product owner, 2026-12-06):** customers also pay with **coins of 1 DT, 2 DT, 100, 50, 20 and 10 millimes**. The smallest coin is **10 millimes**, so a total such as 17,427 DT **can't be paid exactly in cash**: every cash sale whose total doesn't end in 0 leaves a few millimes between the recorded cash and the drawer. This is the case ADR-010 §8 (cash rounding, off by default, assumption A4) and accountant Q16 cover. It now looks like the normal case, not an edge case. **Practice today (product owner, 2026-12-06), on a 17,427 total:** some customers pay 17,500 and take the change in 10-millime coins; others pay 17,420 directly. The rounding goes either way and is settled at the counter, not by one fixed rule.

## Business rules
- see [[Business Rules]]

## Data involved
- see [[Data Model]]

## Open questions
- 
