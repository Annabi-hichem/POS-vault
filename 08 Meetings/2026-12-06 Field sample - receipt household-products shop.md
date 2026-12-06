---
type: field-sample
date: 2026-12-06
source: product owner, photo of a till receipt from his own purchase
---
# Field sample: receipt from shop 02, a household-products shop (2026-12-06)

> One receipt from **shop 02** (product owner, 2026-12-06), from its own POS software, n = 1. Shop 02 sells cleaning products, shampoo, tissues and similar: not a grocery, so outside the v1 business type of [[ADR-006 First business type - grocery and superette]] but close to it. Paid by card. Evidence of **one shop's practice**, not of what the law requires. The shop's address and phone are left out on purpose.

## What the receipt shows
- Header: logo, shop name, address, phone, « TICKET ».
- Number `20261206-4177` (date + a counter), date and time `06/12/2026 12:25`.
- Lines: « 2x energizer pile LR44 76 B2 … 12.000 DT ». Quantity, name, **line total only** (no unit price, even for 2x). Names are typed by the shop, mixed case, cut at the line width.
- 10 lines, ~47 characters per line: an **80 mm printer (48 columns)**.
- `Total HT 164.034 DT`, `TVA 31.167 DT`, `TOTAL: 195.201 DT`, payment `Carte bancaire 195.201 DT`, « MERCI ET A BIENTOT ».
- **Decimal point**, not comma: `195.201 DT`.
- **Not printed:** tax ID (matricule fiscal), VAT rate, VAT per rate, cashier, barcode, customer details.

## Checks (lead)
- Lines sum to 195.201 DT; 164.034 + 31.167 = 195.201. ✔
- **VAT is extracted once on the ticket total**: 195 201 × 1900 ÷ 11 900 = 31 166.55 → **31.167**. Line by line it would be 31.165. So this software uses the method of BR-007 (per rate on the ticket total), assuming every line is at 19 % (no rate is printed, so that is not certain).
- A shelf price ends in 1 millime: `29.901 DT`. Totals that don't end in 0 exist outside weighed goods too (relevant to ADR-014's frequency claim, M4).

## What it bears on
| Topic | Note | What this sample adds |
|---|---|---|
| VAT method, A1/A3 | [[ADR-010 Money VAT rounding and Z report]], accountant Q14/Q15 | Another POS in use computes VAT on the total, as we do. Practice, not a ruling. |
| Mandatory receipt fields, A8 | [[ADR-013 Shop fiscal settings]], accountant questions | A receipt in use carries no matricule fiscal and no rate. Practice only; doesn't tell us what is required. |
| Decimal separator | [[Receipts & Printing]], receipt decision 6 | This receipt uses a point (195.201); our mockups use a comma (17,427). |
| Cash rounding frequency | [[ADR-014 Cash rounding]] | Odd-millime shelf prices exist (29.901). |
| Print width | Receipt mockup (32–48 columns) | 48 columns on 80 mm, names cut at the width. |
