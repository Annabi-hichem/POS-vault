---
status: accepted
date: 2026-12-03
---
# ADR-010 Money, VAT, rounding and Z report

## Context
CLAUDE.md says fiscal logic is written **test-first**: money, VAT, rounding, discounts, refunds, Z report. Rules that already exist:
- **BR-003:** money as integer millimes;
- **BR-006:** weights as integer grams;
- **BR-001:** paid tickets never change; **BR-002:** Z totals are immutable;
- **ADR-005:** a ticket line stores a snapshot of price and VAT rate.

What's missing is the **calculation rules**. Tunisian texts on VAT rounding and on what a till receipt must show were **not found** ([[Legal & Fiscal Compliance]]), so some rules below are **assumptions**, marked 🅰️, each with a question for the accountant.

## Decision

### 1. Types
- `Money`: `long` millimes. No `decimal` or `double` anywhere in fiscal code; conversion to dinars only for display (BR-003).
- `Weight`: `long` grams (BR-006).
- `VatRate`: integer **basis points** (19 % = `1900`). Rates are dated and configurable, never hard-coded.

### 2. Prices are tax-inclusive 🅰️
- The product price is the **consumer price including VAT (TTC)**, as shown on the shelf. VAT is **extracted** from it, never added on top.
- 🅰️ Assumption A1: Tunisian retail shelf prices are TTC.

### 3. Line amounts
- Unit item: `amount = unit price × quantity`.
- Weighed item: `amount = round(price per kg × grams ÷ 1000)`.
  - Example: 2.990 DT/kg × 333 g = 995.670 millimes, so **996** millimes.
- Scale label with an **embedded price**: the label's price is the line amount, because that's what the customer sees. Weight for stock = `round(price × 1000 ÷ price per kg)`.
- Line discount: subtracted from the line amount, in millimes.

### 4. Rounding 🅰️
- **One rounding mode everywhere: to the millime, half away from zero** (`MidpointRounding.AwayFromZero`, applied to integer division). Refunds round symmetrically.
  - *Note 2026-12-07 ([[ADR-014 Cash rounding]], accepted):* settling cash to 10 millimes is BR-014, not a second rounding mode of fiscal amounts. Line amounts, VAT and discount shares still round to the millime; BR-014 applies the same half-away-from-zero rule, with a step of 10, to the cash kept only.
- 🅰️ A2: commercial rounding to the millime is accepted.

### 5. VAT computed per rate on the ticket total 🅰️
For each VAT rate on a ticket:
- `TTC_r` = sum of the line amounts at that rate, after discounts;
- `VAT_r = round(TTC_r × rate ÷ (10000 + rate))`;
- `HT_r = TTC_r − VAT_r`.

Example: TTC 12.350 DT at 19 % gives VAT 1.972 DT and HT 10.378 DT.

**Why per rate, not per line:** one rounding per rate rather than one per line, so the ticket's VAT can't drift by several millimes on a long ticket, and the Z report sums the same figures the tickets show.
- 🅰️ A3: VAT per rate on the ticket total is accepted (rather than per line).
- *Note 2026-12-06 (product owner decision; reworded the same day after the review, and again after the second review):* read "per rate" in this section as **per VAT code**. Each code has one rate on a ticket (rate resolved at commit under [[ADR-013 Shop fiscal settings]] §4, proposed), unless the [[Data Model]] fallback key applies (`TicketVatLine`, "Fallback if ADR-013 §4 is not accepted": one VAT line per code and rate). Either way the formula is unchanged; but two codes are never merged, even at the same rate. The code is stored next to the rate on `TicketLine`, `TicketVatLine` and `ZReportVatLine` ([[Data Model]] v3, change line and "VAT code tests"). Why:
  1. exempt is a legal category of its own, with its own label; it is not a 0 % rate, and the VAT Code has no 0 % rate (art. 7, [[Legal & Fiscal Compliance]] R3);
  2. two codes can reach the same bp after a dated change (e.g. `R13` raised to 1900, Team review #28) and must stay separate. `RateBp` alone can't tell them apart: this is the case that needs the column;
  3. the daily global invoice (VAT Code art. 18 II) and the purchase-ratio method (art. 6 I 11)) may need figures per code ([[Legal & Fiscal Compliance]] R8; open Q26, Q27).
  These rows are append-only, so the column can't be added later without migrating fiscal history.
- *Note 2026-12-07 (decision V.1, product owner 2026-12-06; [[ADR-013 Shop fiscal settings]] accepted 2026-12-07, so the rate is resolved at commit and the Data Model fallback key no longer applies):* "never merged, even at the same rate" holds for computation, storage (`TicketVatLine`) and the Z (`ZReportVatLine`, §9 note). **The receipt prints the sum per rate:** its VAT block has one row per rate, each the sum of the stored per-code rows at that rate, with « Exonéré » always on its own row ([[Receipts & Printing]] RCPT-040). Nothing is recomputed for print. Named cost (V.1): where two codes share a rate, a hand check of the printed row (TTC × rate ÷ (10000 + rate)) can differ from the printed VAT by up to one millime per extra code at that rate (RCPT-040). The printed VAT is the sum of the VAT actually charged per code. *(Wording aligned with RCPT-040 on 2026-12-07, after the review: it read "can differ by 1 millime".)*

### 6. Ticket discount
A discount on the whole ticket is **spread over the lines in proportion to their amounts**. Leftover millimes go to the lines with the largest remainders, so the parts always add up exactly. VAT stays correct per rate even with a ticket discount.

### 7. Refunds
A refund is a **new ticket** (BR-001) that reverses the selected lines of the original using the original's **snapshot** (price, VAT rate, discount share). VAT is reversed per rate exactly as it was charged.
- *Note 2026-12-03 (Team review #4, #5):* **the last sentence is false for partial refunds** (two lines of 1.000 DT at 19 %: 319 charged, 160 + 160 = 320 refunded line by line). [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §4: VAT is computed on the refund ticket with BR-007; refunds are whole lines only, each line at most once. **Resolved 2026-12-06** (ADR-011 accepted; now BR-011).

### 8. Cash rounding and ticket stamp: built in, off by default 🅰️
- **Cash rounding step** (e.g. 10 millimes) is a store setting, **off by default**. When on, the ticket total stays exact; the rounding difference is recorded as its own payment line ("arrondi").
- **Ticket stamp duty**: a configurable fixed amount per ticket, **off by default**. LF 2026 shows a "droit sur les tickets de vente" exists, but its amount and scope are unknown.
- 🅰️ A4 / A5: both off until the accountant answers.
- *Note 2026-12-06:* [[ADR-014 Cash rounding]] (**proposed**) would replace the cash-rounding bullet. Customers use no coin below 10 millimes (product owner, 2026-12-06), so "off" records cash that never entered the drawer. ADR-014 makes cash rounding a rule in code: always on, a 10-millime step, no store setting, with the difference on a `CashRounding` payment line. The stamp bullet is not affected. The note also covers §9's "cash rounding total if on". Until ADR-014 is accepted, this section stands as written.
  - **Resolved 2026-12-07:** ADR-014 accepted. The cash-rounding bullet (and A4's "off") is superseded by ADR-014: always on, a 10-millime step in code, no store setting, the difference on a `CashRounding` payment row (BR-014). A4 now reads as ADR-014 §6 and stays open until Q16, a pilot gate. **The stamp bullet stands.** §9's "cash rounding total if on" reads as ADR-014 §9: the Z's « Arrondi espèces » line, always, when not 0.
- *Note 2026-12-07 ([[ADR-013 Shop fiscal settings]] accepted, its follow-up 7):* the stamp amount stays a free value in `StoreSettings` until Q6 is answered (ADR-013 compromise C5). It then becomes dated data (ADR-013 §1), and only the opt-in stays per shop.

### 9. Z report and X report
- An **X report** reads the current totals without closing anything.
- A **Z report** closes the session (BR-002), gets a **sequence number per till**, and is immutable. It contains:
  - store, till, Z number, open and close times, cashier(s);
  - first and last ticket numbers, number of tickets, number of refunds;
  - gross sales, discounts, refunds, net sales (all TTC);
  - **per VAT rate:** HT, VAT, TTC;
  - **per payment method:** amounts; cash rounding total if on;
  - cash: opening float, cash in/out, **expected vs counted, difference**;
  - **perpetual grand total**: cumulative net sales since the till was installed, which never goes back. This makes a missing or removed Z visible.
  - *Note 2026-12-03 (Team review #3):* **self-contradictory**: net sales go down on a day when refunds exceed sales. [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §3: two perpetual totals, sales and refunds, each never decreasing. **Resolved 2026-12-06** (ADR-011 accepted; now BR-010).
  - *Note 2026-12-06 (product owner decision; reworded the same day after the review):* "per VAT rate" reads **per VAT code and rate**: one Z line per (code, rate) pair, summed from the tickets' VAT lines. So exempt sales get their own line (`EXEMPT`), two codes at the same rate after a dated change stay two lines, and one code at two rates (a refund of a ticket sold before a rate change) gives two lines ([[Data Model]] v3, `ZReportVatLine`). Reasons: the §5 note.
- 🅰️ A6: this content is enough for the accountant.

### 10. Business rules to add on acceptance
| ID | Rule |
|---|---|
| BR-007 | Prices are TTC; VAT is extracted per rate on the ticket total, with `VAT_r = round(TTC_r × rate ÷ (10000 + rate))` |
| BR-008 | All fiscal rounding is to the millime, half away from zero. *Note 2026-12-07 ([[ADR-014 Cash rounding]], accepted): settling cash to 10 millimes is BR-014, not a second rounding mode of fiscal amounts.* |
| BR-009 | A ticket discount is spread over the lines proportionally (largest remainder), so the parts sum exactly |
| BR-010 | A Z report has a per-till sequence number and a perpetual grand total that never decreases |

Each BR gets at least one named test in `Pos.Domain.Tests`, written before the code.

## Options considered
- **`decimal` for money:** simpler to write, but it lets amounts with more than 3 decimals exist, and every rounding becomes implicit. Rejected by BR-003.
- **VAT per line:** common in invoicing software, but it adds one rounding per line. Kept as a fallback if the accountant requires it (A3); the change would stay inside one domain service.
- **Prices excluding VAT (HT) as the source:** suits B2B, but grocery shelves show TTC, and the customer must pay exactly the shelf price. Rejected for the retail v1.

## Consequences
- ✅ Every amount is an exact integer; ticket, Z report and VAT totals always reconcile.
- ✅ Each rule is a small pure function in `Pos.Domain`, tested first.
- ✅ The uncertain rules (A1–A6) are settings or isolated functions, so an answer from the accountant changes one place.
- ⚠️ **A3 is the risky assumption.** If Tunisian practice requires VAT per line, the VAT service changes and the tests with it. It doesn't affect the data model, because lines still store their snapshot.
- ⚠️ The accountant questions grow by four (A1, A2/A3, A4, A6): see [[Questions for the accountant]], questions 14–17.

## Status
accepted (decided by the product owner, 2026-12-03). The assumptions marked A1-A6 stay open until the accountant answers questions 14-17.
