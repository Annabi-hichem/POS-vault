---
type: decision-sheet
date: 2026-12-07
status: answered
---
# Acceptance sheet, 2026-12-07: ADR-013, ADR-014 and the paper invoice book

> **Answered 2026-12-07 by the product owner: "yes to all"** (14.1–14.7, 13.1–13.6, P.1; section 4 answered 2026-12-06). ADR-013 and ADR-014 accepted 2026-12-07; paper invoice book for the pilot confirmed.

> Prepared by the lead on 2026-12-06 from the final text of both ADRs, after three review rounds and the reviewer's recheck ("ready to accept on 2026-12-07"). Answer with "yes to all", or name the items you change. Nothing here is accepted until you say so.

Already decided by you on 2026-12-06 and written into the ADRs (no answer needed): fixed VAT code set · no default VAT code · Q11, Q16 and Q2 are pilot gates · a hidden code stays on its products (H) · ADR-014 kept with the §12 customer-favour fallback · §12 refunds rounded away from zero (A).

## 1. [[ADR-014 Cash rounding]]: accept, with its pending choices (14.1–14.7)

| # | Choice | Recommendation | Why |
|---|---|---|---|
| 14.1 | Point 1: a typed cash amount **equal to the exact amount due** (17,427) is accepted, with no rounding row | **Yes** | 1, 2 and 5-millime coins are still legal tender. A till that refuses an exact payment would invent a rounding that never happened. |
| 14.2 | M5: a note or typed amount **below the nearest payable amount** stays partial (« reste 0,008 ») | **Yes, stays partial** | One rule per path: notes and typed amounts follow the nearest amount; only the two « Compte juste » keys give discretion. Every rounding against the shop then traces to a deliberate tap. |
| 14.3 | Reword decision 4 (one-tap): a cash tender commits when it **reaches the nearest payable amount**; in practice every key commits in one tap except « Autre montant » | **Yes** | Same effect as your decision 4 (one tap once nothing payable is left), stated for 10-millime cash. |
| 14.4 | Show only the notes that cover the amount due, and the hint « Un appui enregistre la vente, sauf « Autre montant ». » | **Yes**: the notes rule is already what you validated in Checkout V2.3; this records it in the ADR together with the hint | The hint is only true when no note can leave something due. |
| 14.5 | Four texts: `Payment.Cash.MultipleOf10` « Montant en espèces : un multiple de 10 millimes, ou le montant exact dû. » · `Payment.Exact.A11y` « Compte juste, {0} DT » · `Receipt.Payment.Rounding` « Arrondi » · `Z.Payment.Rounding` « Arrondi espèces » (EN in the ADR, Changes item 9) | **Yes** | Short, and the same word « Arrondi » on receipt and Z. |
| 14.6 | Open points 1 and 4: at exactly 5 millimes the **cash kept** is rounded, not the change (17,425 paid with 17,500 gives 70 back); typing the upper amount on a total ending in 1–4 gives 10 back | **Yes, as recommended** | A sale paid by note and its full refund then mirror exactly; the upper key already exists for "keep it". |
| 14.7 | « Arrondi » prints **with its sign**, as its effect on the total: « Arrondi +0,003 », « Arrondi -0,002 » (decision N, 2026-12-06; ADR-014 §8 and its examples aligned the same evening). The Z line « Arrondi espèces » is signed the same way (§8: one rule for receipt and Z) | **Yes**: you agreed to it on the mockup on 2026-12-06; this records it in the ADR | Cash rounds up or down, so an unsigned « Arrondi 0,002 » doesn't say which way; the discount rows already print « +0,233 ». |

## 2. [[ADR-013 Shop fiscal settings]]: accept, validating its proposed rules

| # | Choice | Recommendation | Why |
|---|---|---|---|
| 13.1 | **The VAT rate is resolved at payment** (the rate in force on the local date when the sale is saved), not when the line is added | **Yes** | Prices include VAT, so only the VAT split depends on the rate, and it must be the one in force at the moment of sale. Needed before the first Sprint 1 migration: the Data Model's unique key depends on it. |
| 13.2 | A release never removes a code (a code that leaves the law is only hidden) | **Yes** | Refunds and reprints of old tickets still need the code and its label. |
| 13.3 | A rollback below a release that added a code is blocked (checked by the installer ADR) | **Yes** | The older release has no label for that code. Cost, named: after such a release a faulty version is fixed only by a newer one. |
| 13.4 | `EXEMPT` is fixed at 0 %; a taxed code can never be set to 0 % | **Yes** | Exempt is a legal category, and Tunisia has no 0 % rate (VAT Code art. 7). A typo on the main grocery code would silently tax all food. |
| 13.5 | A code outside the shipped set is refused; a code is offered for products only once its rate is in force; the cart refuses a code with no rate in force when the line is added | **Yes** | A product with a code whose rate starts next month would otherwise fail at payment, with the customer waiting. |
| 13.6 | Each code has a label in FR + EN, and each taxed code a short tag (`EXEMPT` needs none: no other code can be 0 %, revised 2026-12-06). The label and tag **wording**, and whether the receipt groups by rate, are decided separately (section 4 below; spec RCPT-040, v0.6); fixed display order `STD`, `R13`, `R7`, `EXEMPT` for rows that share a rate | **Yes** | Two codes at the same rate stay readable, and every reprint prints the same way. |

## 3. Paper invoice book for the pilot (fiscal scope, decided 2026-12-06, confirm after the night)

| # | Choice | Recommendation | Why |
|---|---|---|---|
| P.1 | During the pilot, an invoice requested by a customer is written in the shop's numbered paper invoice book, citing the ticket number; "invoice from a ticket" in the till comes before the first shop after the pilot | **Confirm** | The law (Law 2015-36 art. 29) requires the invoice, not that the till print it. Named cost: the Z can't tell which tickets were invoiced; the accountant matches them by number until the feature ships (Q26d, Q28d). |

## 4. VAT code labels and the receipt VAT block (spec decisions, not ADR; added 2026-12-06 evening)
> **Answered 2026-12-06 by the product owner: yes to V.1 and V.2.** No answer needed tomorrow for this section.

From the compliance check of the labels (reviewed the same evening): the VAT Code's art. 7 gives the rates **no names**. 19 % is "the rate for operations not subject to another rate", 13 % is item 3 of art. 7, 7 % is the rate of « tableau B ». « Taux général » appears only on a Ministry overview page (🟡); « réduit » and « intermédiaire » are vendor and press words that become false if a rate moves. Rates checked unchanged on 1/1/2026 (🟡; Q11 stays a pilot gate). Not urgent: needed before Sprint 2.

| # | Choice | Recommendation | Why |
|---|---|---|---|
| V.1 | **The receipt's VAT block groups by rate**: one row per rate, « Exonéré » always on its own row; the grouped row prints the **sum of the stored per-code rows**. Storage, computation and the Z stay per code. Reverses research decision 3's "VAT per code" on the receipt only, and the `twocodes` case of Receipt V1.2 (small redraw). | **Yes** | The law asks for "rates and amounts" (VAT Code art. 18 II; decree 2019-1126 art. 7), not categories. No tag ever prints on the customer's paper. Exempt stays separate, which was the real reason for per-code rows. Named cost: in the rare case where two codes share a rate, a hand check of that row (10,800 × 19/119 = 1,724) looks 1 millime off the printed 1,725, which is the VAT actually charged. |
| V.2 | **Labels from the law**: `STD` « Taux général » / "General rate", tag « gén. »; `R13` « Taux de l'art. 7-3 » / "Art. 7-3 rate", tag « a7-3 »; `R7` « Taux du tableau B » / "Table B rate", tag « tab.B »; `EXEMPT` « Exonéré » / "Exempt", no tag. The product picker shows **the rate first**: « 13 % · Taux de l'art. 7-3 ». | **Yes** | They stay true if a rate moves; « Taux réduit » would not. The rate in front gives the grocer the everyday meaning. With V.1, tags print only on the Z, whose reader is the accountant. |

## After your answer
The lead records the acceptance; the architect writes the reserved BR-012, BR-013 and BR-014 texts and the ADR-014 "Changes" list in other notes; the product analyst applies the ADR-014 receipt changes (« Arrondi +0,003 », « Rendu 2,570 ») and V.1–V.2 in spec v0.6 (RCPT-040, 053, PROD-001 picker, with dated notes by the architect on BR-007, the Data Model `TicketVatLine` and ADR-010 §5: codes never merge in computation and storage; the receipt prints their sum per rate); the designer redraws the `twocodes` case and fixes the « Taux général » source in Receipt.md; Sprint 1 planning can start.
