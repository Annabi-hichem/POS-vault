---
type: mockup
screen: Receipt
version: V1
status: to validate
validated: 
---
# Mockup: Receipt

> Files next to this note: `Receipt V1.html` (V1.1, V2… are added side by side, **never overwritten**).
> A receipt is paper, not a screen: the page renders the printed text at **32, 35, 42 and 48 columns** (Hardware market options, design consequence 1; Team review #50) instead of 1366×768. Built with the `impeccable` skill.
> Open it in a browser. `?only=nonvat|vat|refund|dup` shows one variant; the scale buttons switch between real size, 1.2× and 1.5×.
> A **validated** mockup is the source of truth for Sprint 2 (`ReceiptDocument` + ESC/POS renderer).

## Purpose and user story
- **User / role:** the customer (reads it), the cashier (hands it over, reprints it), the owner and the accountant (check it).
- **Story:** As a shop owner, I want every sale and refund to print a clear, complete receipt on whatever printer I have, so that the customer can check what they paid and I meet my obligations.
- **Requirements / BR:** BR-001, BR-003, BR-004 (ADR-011 §2 number format), BR-006, BR-007, BR-008, BR-009; ADR-010 §3, §5, §6, §8; ADR-011 §4 (refund sign); ADR-013 §2a (receipt details, A8), §2b (regime), §2c (printer profile); Refund flow open point 4; Sale finalisation open point 2.

## What the page shows
| Variant | Regime | Content |
|---|---|---|
| Sale | not VAT-registered (shop 01's case: « n'utilise pas la TVA », interview 01, 2026-12-05) | Header, ticket number, date and time, cashier, 7 lines (unit, weighed at the till, scale label), ticket discount, total, cash and change. A grey placeholder where a VAT mention may be required (Q19). |
| Sale | VAT-registered | Same ticket; « TOTAL TTC »; VAT detail per rate (HT, TVA, TTC) after the discount. |
| Refund | VAT-registered | Two whole lines of the sale, negated (quantity, weight, amount); the discount share comes back as « Remise d'origine (part) +0,233 »; « REMBOURSÉ −8,114 DT »; VAT computed on the refund ticket. |
| Duplicate | not VAT-registered | Reprint of the sale, marked « DUPLICATA » at top and bottom with « Réimprimé le … » (Q5). |

Every amount is computed by the page script from millimes with the project rules, not typed by hand. Hand check of the VAT-registered sale: discount 0,500 spread by largest remainder → TTC per rate 0,369 (0 %), 7,318 (7 %), 9,740 (19 %); VAT 0,479 and 1,555; HT 15,393 + VAT 2,034 = 17,427. Weighed line: 0,785 kg × 4,900 = 3,846.5 millimes → 3,847 (BR-008, half away from zero).

**Layout rules** (proposed for the `ReceiptDocument` renderer):
- One line « name … amount » for a unit item with quantity 1; otherwise the name, then an indented detail line (« 2 x 1,350 », « 0,785 kg x 4,900 DT/kg », « Étiquette balance ») with the amount right-aligned.
- Names wrap at word boundaries; never truncated silently.
- Shop name in double height; total, « REMBOURSEMENT » and « DUPLICATA » in double width and height. At 32 and 35 columns the double-size « TOTAL TTC » and the amount take two lines.
- Separators: `-` between blocks, `=` around the total.
- `x` instead of `×` and plain `-` for negatives, so the text survives any code page; accents need PC858 or WPC1252 (design consequence 2).

## Flows
1. Main path: payment committed → `ReceiptDocument` built from the finalised ticket → printed (Sale finalisation, steps after COMMIT).
2. Alternatives: refund receipt (Refund flow); reprint after a print failure or on request (`Reprint`, audited, Users & Roles matrix).

## States
- [x] Sale, not VAT-registered
- [x] Sale, VAT-registered
- [x] Refund (whole lines, negated)
- [x] Duplicate / reprint
- [x] Four column counts for each
- [ ] Loading, offline, no permission: not applicable to paper. The printer states (out of paper, offline) live on the Checkout mockup.
- [ ] Training-mode receipt (Team review #50): training mode is out of the MVP (MVP Scope l.40), so not drawn.
- [ ] Card payment line: not drawn; it is one more « Carte … » payment line, same layout as « Espèces ».

## Assumptions (shown as tags in the page margin)
| Tag | Line | Status |
|---|---|---|
| A8 | Shop name, address, matricule fiscal | ADR-013 assumption A8 (proposed): mandatory. Until accountant Q5, and Q1 if retail falls under NACEF. |
| A8 opt | RC, phone | Optional under A8; printed only when filled. |
| Q5 | Ticket number, date and time, VAT detail, DUPLICATA marking | Whether the law requires them, and in what form: accountant Q5. Printed anyway: they cost nothing and help refunds and the Z. |
| A3 | VAT detail per rate on the ticket total | ADR-010 A3 (accountant Q15). |
| Q19 | Grey placeholder on the not-registered receipt | What a non-registered shop must print, if anything. **No wording is proposed**; the placeholder only reserves the place. |
| prop. | Ticket number as a barcode | Our proposal (Refund flow open point 4), not a legal requirement. The bars on the page are illustrative. |

Other assumptions:
- Shop details, matricule fiscal and products are **synthetic** (realistic Tunisian brands for the look; prices are plausible, not checked).
- VAT rates per product (0 %, 7 %, 19 %) are **illustrative**; the rates themselves are unverified (Legal l.60, Q11).
- Print widths: 48 mm (32 col.) and ~52.5 mm (35 col.) on 58 mm paper, 72 mm on 80 mm paper. Approximate; the real values come from the printer self-test page at the shop 01 visit.
- Not printed in V1: stamp duty (Q6, off, A5), cash rounding (Q16, off, A4), the approver of a discount or refund, Arabic, and the derived weight of a price-embedded scale label (ADR-010 §3: it can differ from the label by a gram).

## Open questions
1. **Ticket number as a barcode** (prop.): print it (Code 128 via `GS k`, supported by ESC/POS printers but unconfirmed on the shop's clone) so a refund starts with one scan? Recommendation: yes, it removes the only typing step of the Refund flow; confirm `GS k` in the Sprint 2 printer spike.
2. **Duplicate marking** before Q5 is answered: mark reprints « DUPLICATA » anyway? Recommendation: yes. Hardware note design consequence 3 shows a queued job can print later, giving the customer **two** receipts; an unmarked second copy looks like a second sale.
3. **Cashier name** on the receipt (« Caissier Sami »): keep? Recommendation: keep the display name; it is what USER-004 stores and helps the owner trace a complaint. Note the label is masculine; « Caisse : Sami » is the neutral alternative.
4. **Refund presentation:** negative amounts plus « Remise d'origine (part) +0,233 », as the Refund flow stores them. Is that readable for a customer, or should the receipt print only net negative lines? Recommendation: keep the mirrored form; it matches the stored rows and the original ticket line by line, so the cashier and the accountant can check it.
5. **Not-registered regime:** confirm with the owner at the visit that his current receipts show no VAT, and photograph one.

## Texts (resource files)
All are new and need the product owner's OK. FR is what the page prints; EN is for the English receipt (MVP: FR/EN).

| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Receipt.Header.TaxId | MF : {0} | Tax ID: {0} | yes |
| Receipt.Header.TradeRegister | RC : {0} | Trade reg.: {0} | yes |
| Receipt.Header.Phone | Tél. : {0} | Tel.: {0} | yes |
| Receipt.Info.Ticket | Ticket | Ticket | yes |
| Receipt.Info.Original | Origine | Original | yes |
| Receipt.Info.Date | Date | Date | yes |
| Receipt.Info.Cashier | Caissier | Cashier | yes |
| Receipt.Line.ScaleLabel | Étiquette balance | Scale label | yes |
| Receipt.Line.PerKg | {0} kg x {1} DT/kg | {0} kg x {1} DT/kg | yes |
| Receipt.Totals.Subtotal | Sous-total | Subtotal | yes |
| Receipt.Totals.TicketDiscount | Remise sur le ticket | Ticket discount | yes |
| Receipt.Totals.OriginalDiscountShare | Remise d'origine (part) | Original discount (share) | yes |
| Receipt.Totals.Total | TOTAL | TOTAL | yes |
| Receipt.Totals.TotalInclVat | TOTAL TTC | TOTAL INCL. VAT | yes |
| Receipt.Totals.Refunded | REMBOURSÉ | REFUNDED | yes |
| Receipt.Payment.Cash | Espèces | Cash | yes |
| Receipt.Payment.Card | Carte | Card | yes (not drawn) |
| Receipt.Payment.Change | Rendu | Change | yes |
| Receipt.Vat.Title | Détail de la TVA | VAT breakdown | yes |
| Receipt.Vat.Columns | Taux / HT / TVA / TTC | Rate / Excl. / VAT / Incl. | yes |
| Receipt.Vat.Total | Total | Total | yes |
| Receipt.Footer.Thanks | Merci de votre visite | Thank you for your visit | yes |
| Receipt.Refund.Title | REMBOURSEMENT | REFUND | yes |
| Receipt.Duplicate.Title | DUPLICATA | DUPLICATE | yes (Q5) |
| Receipt.Duplicate.ReprintedAt | Réimprimé le {0} {1} | Reprinted on {0} {1} | yes (Q5) |
| Receipt.Vat.NotRegisteredMention | *(wording from the accountant, Q19)* | — | placeholder |

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: sale (two regimes), refund, duplicate, at 32/35/42/48 columns; legal unknowns tagged | — |
