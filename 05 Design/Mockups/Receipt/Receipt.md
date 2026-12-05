---
type: mockup
screen: Receipt
version: V1.1
status: to validate
validated: 
---
# Mockup: Receipt

> Files next to this note: `Receipt V1.html`, `Receipt V1.1.html` (current), kept side by side, **never overwritten**.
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
| Sale | not VAT-registered: **possibly shop 01** (« n'utilise pas la TVA », interview 01 addition of 2026-12-05; regime to confirm) | Header, ticket number, date and time, cashier, 7 lines (unit, weighed at the till, scale label), ticket discount, total, cash and change. A grey placeholder where a VAT mention may be required (Q19). Barcode of the numeric payload. |
| Sale | VAT-registered | Same ticket; « TOTAL TTC »; VAT detail per rate (HT, TVA, TTC) after the discount. |
| Refund | VAT-registered | Two whole lines of the sale, negated (quantity, weight, amount); « Remise d'origine (part) +0,233 »; « REMBOURSÉ −8,114 DT »; « Espèces rendues 8,114 »; VAT computed on the refund ticket. **No barcode**: a refund can't be refunded (Refund flow). |
| Duplicate | not VAT-registered | Reprint of the sale, marked « DUPLICATA » at top and bottom with « Réimprimé le … » (Q5). Barcode kept, so a reprint can still start a refund. |

Every amount is computed by the page script from millimes with the project rules, not typed by hand. Hand check of the VAT-registered sale: discount 0,500 spread by largest remainder → TTC per rate 0,369 (0 %), 7,318 (7 %), 9,740 (19 %); VAT 0,479 and 1,555; HT 15,393 + VAT 2,034 = 17,427. Weighed line: 0,785 kg × 4,900 = 3,846.5 millimes → 3,847 (BR-008, half away from zero). The reviewer confirmed every amount and every line width (2026-12-05).

**Layout rules** (proposed for the `ReceiptDocument` renderer):
- One line « name … amount » for a unit item with quantity 1; otherwise the name, then an indented detail line (« 2 x 1,350 », « 0,785 kg x 4,900 DT/kg », « Étiquette balance ») with the amount right-aligned.
- Names wrap at word boundaries; never truncated silently.
- Shop name in double height; total, « REMBOURSEMENT » and « DUPLICATA » in double width and height. At 32 and 35 columns the double-size « TOTAL TTC » and the amount take two lines.
- Separators: `-` between blocks, `=` around the total.
- `x` instead of `×` and plain `-` for negatives, so the text survives any code page; accents need PC858 or WPC1252 (design consequence 2).
- **Signs on a refund:** lines and totals print the stored, negated values. Two lines print what the customer sees instead of the stored field: « Remise d'origine (part) » prints its **effect on the total** (+0,233; the stored `TicketDiscountShare` is −0,233), and the cash line is labelled by its direction (« Espèces rendues ») and prints the amount handed back (8,114; the stored payment is −8,114).
- **Barcode (V1.1):** a **digits-only** payload, store number + till number + sequence (`01` `01` `00000042` → `010100000042`, 12 digits), in **Code 128 set C**: 101 modules + quiet zones ≈ 30 mm at 2 dots per module, inside the 48 mm of a 58 mm roll. V1 encoded `S01-T01-00000042`, which has letters (the scanner decodes digits only, Hardware note consequence 6) and is ~422 dots wide in plain Code 128, more than the 384 of a 58 mm printer. **The bars on the page are illustrative** (right geometry, not the real symbol table) until the Sprint 3 kickoff fixes the payload.

## Flows
1. Main path: payment committed → `ReceiptDocument` built from the finalised ticket → printed (Sale finalisation, steps after COMMIT).
2. Alternatives: refund receipt (Refund flow); reprint after a print failure or on request (`Reprint`, audited, Users & Roles matrix).

## States
- [x] Sale, not VAT-registered
- [x] Sale, VAT-registered
- [x] Refund (whole lines, negated)
- [x] Duplicate / reprint
- [x] Four column counts for each
- [ ] Loading, offline, no permission: not applicable to paper. The printer states live on the Checkout mockup.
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
| prop. | Numeric payload as a Code 128 C barcode | Our proposal (Refund flow open point 4), not a legal requirement. Illustrative bars until the Sprint 3 kickoff. |

Other assumptions:
- Shop details, matricule fiscal and products are **synthetic** (realistic Tunisian brands for the look; prices are plausible, not checked).
- Shop 01's regime is **not established**: « n'utilise pas la TVA » may mean not registered, or registered but not handling it. To confirm at the visit.
- VAT rates per product (0 %, 7 %, 19 %) are **illustrative**; the rates themselves are unverified (Legal l.60, Q11).
- Print widths: 48 mm (32 col.) and ~52.5 mm (35 col.) on 58 mm paper, 72 mm on 80 mm paper. Approximate; the real values come from the printer self-test page at the shop 01 visit.
- Not printed: stamp duty (Q6, off, A5), cash rounding (Q16, off, A4), the approver of a discount or refund, Arabic, and the derived weight of a price-embedded scale label (ADR-010 §3: it can differ from the label by a gram).

## Open questions
1. **Barcode** (prop.): print the numeric payload in Code 128 C (`GS k`, supported by ESC/POS printers but unconfirmed on the shop's clone) so a refund starts with one scan? Recommendation: yes; confirm `GS k` in the Sprint 2 printer spike and the payload at the Sprint 3 kickoff.
2. **Duplicate marking** before Q5 is answered: mark reprints « DUPLICATA » anyway? Recommendation: yes. Hardware note design consequence 3 shows a queued job can print later, giving the customer **two** receipts; an unmarked second copy looks like a second sale.
3. **Q5 case, add to the accountant questions:** when the first print never came out (out of paper, printer off), the reprint is the only receipt the customer gets, and it says DUPLICATA. Is that acceptable, or must the first successful print be unmarked? The till can only tell "never printed" on a connection that reports status (Checkout note), so on a plain USB printer it can't decide this itself. Recommendation: ask the accountant; until then, mark every reprint.
4. **Cashier name** on the receipt (« Caissier Sami »): keep? Recommendation: keep the display name; it is what USER-004 stores and helps the owner trace a complaint. The label is masculine; « Caisse : Sami » is the neutral alternative.
5. **Refund presentation:** negative lines, « Remise d'origine (part) +0,233 » (the effect on the total) and « Espèces rendues 8,114 ». Readable for a customer? Recommendation: keep; the lines match the original ticket one by one, and the two "effect" lines avoid a double negative.
6. **Not-registered regime:** confirm at the visit what shop 01's current receipts show, and photograph one.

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
| Receipt.Payment.CashRefunded | Espèces rendues | Cash refunded | yes (V1.1) |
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
| V1.1 | 2026-12-05 | Barcode: 12-digit numeric payload in Code 128 C (~30 mm), illustrative until Sprint 3; none on the refund. Shop 01's regime no longer stated as fact. Refund cash line « Espèces rendues 8,114 »; sign rule for refund lines written down. Q5 case "only a DUPLICATA" added. | Reviewer, via the lead |
