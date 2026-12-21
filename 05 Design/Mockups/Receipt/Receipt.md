---
type: mockup
screen: Receipt
version: V1.4
status: validated
validated: 2026-12-20
---
# Mockup: Receipt

> Files next to this note: `Receipt V1.html`, `Receipt V1.1.html`, `Receipt V1.2.html` (validated 2026-12-06), `Receipt V1.3.html` (**validated 2026-12-07**), `Receipt V1.4.html` (current, **validated 2026-12-20**; its page still reads "to validate", files are never overwritten), kept side by side, **never overwritten**.
> **V1.4 (2026-12-08) = V1.3 minus the « RC : » header row, and minus the « en attente ADR-014 » tags and the ADR-014 switch**, nothing else. The row goes by product owner decision 2026-12-08, RC/RNE option (b), no register field anywhere ([[Receipts & Printing]] v0.7, RCPT-010, mismatch M12); the header is now the shop name, address, « MF : … », then « Tél. : … » only when filled. The tags and switch go because ADR-014 was accepted on 2026-12-07; the printed ADR-014 rows are the same as V1.3's. Until V1.4 is validated, V1.3 stays the validated reference for everything except the « RC : » row.
> A receipt is paper, not a screen: the page renders the printed text at **32, 35, 42 and 48 columns** (Hardware market options, design consequence 1; Team review #50) instead of 1366×768. Built with the `impeccable` skill.
> Open it in a browser. `?only=nonvat|vat|refund|dup|dupref|linedisc|linerefund|mixed|twocodes|bigrefund` shows one variant; in V1.3 and earlier, `?adr014=off` (or the « ADR-014 » switch) shows every receipt without ADR-014's rows (V1.4 has no switch); the scale buttons switch between real size, 1.2× and 1.5×.
> A **validated** mockup is the source of truth for Sprint 2 (`ReceiptDocument` + ESC/POS renderer). **V1.4 is the validated reference (2026-12-20, product owner at Sprint 2 gate 1)**; V1.3 (validated 2026-12-07) changes only the VAT block of V1.2 (grouped by rate, decisions V.1 and V.2 of 2026-12-06).
> V1.2 and V1.3 follow [[Receipts & Printing]] v0.5 and the product owner's decisions of 2026-12-06 (1–10, K–N, V.1–V.2). They draw [[ADR-014 Cash rounding]], which was proposed when they were made: every row it adds or changes carries the margin tag « en attente ADR-014 ».
> **2026-12-07: ADR-014 and ADR-013 accepted by the product owner** (all pending choices as written, including decision N, « Arrondi » signed). The rows tagged « en attente ADR-014 » in V1.2 and V1.3 are **final**: « Arrondi +0,003 » / « +0,004 » / « +0,003 » (ticket 61), « Rendu 2,570 », « Espèces rendues 8,110 » and « 114,370 ». The tag in the validated HTML files is history; the files are not edited (never overwritten), and the next version drops the tag and the « ADR-014 » switch. The « not applied » view no longer describes any receipt the till prints.

## Purpose and user story
- **User / role:** the customer (reads it), the cashier (hands it over, reprints it), the owner and the accountant (check it).
- **Story:** As a shop owner, I want every sale and refund to print a clear, complete receipt on whatever printer I have, so that the customer can check what they paid and I meet my obligations.
- **Requirements / BR:** RCPT-001–004, 010–013, 020–023, 030–032, 040–041, 050–053, 061, 081, 090 ([[Receipts & Printing]] v0.5); BR-001, BR-003, BR-004, BR-006, BR-007, BR-008, BR-009, BR-011 (refund sign); ADR-010 §3, §5, §6, §8; ADR-011 §2, §4; ADR-013 §2a, §2b, §2c, §4 (accepted 2026-12-07); ADR-014 §7, §8, §10 (accepted 2026-12-07); BR-014 (cash settled to 10 millimes).

## What the page shows
| Variant (`?only=`) | Regime | Content |
|---|---|---|
| Sale (`nonvat`) | not VAT-registered (**possibly shop 01**: « n'utilise pas la TVA », regime to confirm) | Reference sale S01-T01-00000042: header, ticket block « Ticket : », « Opération : Vente », « Date : », « Servi par : », 7 lines (unit, weighed at the till, scale label), ticket discount, « TOTAL 17,427 DT », 20 DT cash. **Nothing in place of the VAT block** (RCPT-041). Barcode. |
| Sale (`vat`) | VAT-registered | Same ticket; « TOTAL TTC »; VAT block per rate: « Exonéré », « 7 % », « 19 % », « Total ». One code per rate here, so each printed row is one stored row. No header word over the label column (decision L). |
| Refund (`refund`) | VAT-registered | Reference refund S01-T01-00000051: « REMBOURSEMENT », « Origine : », « Opération : Remboursement »; two whole lines negated; « Remise d'origine (part) +0,233 »; **« TOTAL TTC -8,114 DT »**; VAT on the refund ticket; cash given back « Arrondi +0,004 », « Espèces rendues 8,110 » (ADR-014 §7, BR-014). No barcode. |
| Duplicate (`dup`) | not VAT-registered | Reprint of the sale, same number, « DUPLICATA » first and last, « Réimprimé le … », tagged **Q5a**. Barcode kept. |
| Duplicate of a refund (`dupref`) | VAT-registered | Reprint of the refund: « DUPLICATA » then « REMBOURSEMENT », stacked, both double size (26 of 32 columns for « REMBOURSEMENT »). |
| Line discount, card (`linedisc`) | VAT-registered | S01-T01-00000043: milk 2 × 1,350 with a 0,200 line discount, indented « Remise -0,200 » under its amount (decision 5a); RCPT-023's long name « Thon à l'huile d'olive 160 g » (amount on its own row at 32); paid « Carte 8,680 ». No ticket discount, so no subtotal rows: the lines go straight to the « = » rule (decision K). |
| Refund of a discounted line, card (`linerefund`) | VAT-registered | S01-T01-00000052 refunds the milk line of 43: « -2 x 1,350 -2,700 », « Remise +0,200 », « TOTAL TTC -2,500 DT », « Carte remboursée 2,500 ». **Whether a card sale is refunded to the card depends on [[Refund]] open point 1, decided by the Payments spec**; the row is drawn so its text can be judged. |
| Cash + card, long name (`mixed`) | not VAT-registered | S01-T01-00000044, the reference lines paid « Espèces 10,000 » + « Carte 7,427 » (ADR-014 example 10, no rounding). Cashier « Mohamed Amine Ben Salah » (23 characters) wraps at 32 columns and continues indented under the value (decision 10a, refined by decision M); one row at 35. |
| Two codes, one rate (`twocodes`) | VAT-registered | **Hypothetical** S01-T01-00004210 dated 02/03/2027, after a dated rate raised R13 to 19 %. The ticket **stores** two VAT lines at 1900 bp (STD and R13), and the Z keeps them apart. **V1.3: the receipt prints one « 19 % » row, 9,075 / 1,725 / 10,800**, each figure the sum of the two stored rows; « Exonéré » first; no code tag. Paid by card. *(V1.2 printed two tagged rows here.)* |
| Refund ≥ 100 DT (`bigrefund`) | VAT-registered | S01-T01-00000061 refunds three lines of S01-T01-00000060 (not drawn): « Viande de veau hachée » 1,250 kg × 32,000 DT/kg, « Fromage Gouda (coupe) » 0,785 kg × 28,500 DT/kg, « Huile d'olive Zitouna 5 L » 52,000. At 32 columns it reaches the two paths no other ticket reaches: **the indented weighed rows wrap and keep their indent** (amount on a row of its own), and **the VAT block uses its fallback** (« -114,373 » is 8 characters). Cash refund under ADR-014: « Arrondi +0,003 », « Espèces rendues 114,370 ». |

**ADR-014 switch** (« drawn » by default): reference sale « Arrondi +0,003 », « Espèces 20,000 », « Rendu 2,570 »; reference refund « Arrondi +0,004 », « Espèces rendues 8,110 »; same on their duplicates. Totals and VAT unchanged (17,427 and -8,114). « not applied » restores « Rendu 2,573 » and « Espèces rendues 8,114 » with no « Arrondi » row. Card and mixed tickets don't change: a card part is exact and covers the rest. *(2026-12-07: ADR-014 accepted; « drawn » is the rule and « not applied » is kept only for comparison. V1.4 removes the switch: it always draws ADR-014.)*

Every amount is computed by the page script from millimes with the project rules (BR-006 to BR-009, half away from zero), never typed. Hand check:
- Reference sale, VAT: discount 0,500 spread by largest remainder → Exonéré 0,369 / 0,000 / 0,369; 7 % 6,839 / 0,479 / 7,318; 19 % 8,185 / 1,555 / 9,740; Total 15,393 / 2,034 / 17,427 (RCPT-040). Weighed line 0,785 kg × 4,900 = 3 846,5 millimes → 3,847.
- Reference refund: 7 % -3,495 / -0,245 / -3,740; 19 % -3,676 / -0,698 / -4,374; Total -7,171 / -0,943 / -8,114 (RCPT-053).
- ADR-014 (§1, §8): 17,427 → nearest payable 17,430; `CashRounding` −3, printed +0,003; change 20,000 − 17,430 = 2,570. Refund −8,114 → −8,110; `CashRounding` −4, printed +0,004.
- Ticket 43: 7 % 3,907 / 0,273 / 4,180; 19 % 3,782 / 0,718 / 4,500; Total 8,680. Its line refund 52: 7 % -2,336 / -0,164 / -2,500 (2 500 × 700 / 10 700 = 163,55 → 164, away from zero).
- **Ticket 4210 (grouped row):** stored STD 3,319 / 0,631 / 3,950 (3 950 × 1 900 / 11 900 = 630,67 → 631) and R13 5,756 / 1,094 / 6,850 (1 093,70 → 1 094). **Printed « 19 % » = 9,075 / 1,725 / 10,800**, the column-by-column sums. Exonéré 0,380; Total 9,455 / 1,725 / 11,180.
- Ticket 61: veal 1 250 g × 32,000 = 40,000; Gouda 785 g × 28,500 = 22 372,5 → 22,373 (away from zero); total -114,373. 7 % -58,293 / -4,080 / -62,373 (62 373 × 700 / 10 700 = 4 080,47 → 4 080); 19 % -43,697 / -8,303 / -52,000 (8 302,52 → 8 303); Total -101,990 / -12,383 / -114,373. ADR-014: −114,370 handed back, `CashRounding` −3, printed +0,003.

**Known cost of grouping (decision V.1).** Someone who checks a grouped row by hand, recomputing its VAT from its TTC, gets 10 800 × 1 900 / 11 900 = 1 724,37 → **1,724** (and HT 9,076), while the receipt prints **1,725** (HT 9,075). The receipt is right: 1,725 is the VAT actually charged and stored, one rounding per code (BR-007, A3), and it matches the Z, which keeps the codes apart. The difference can reach one millime per extra code at the same rate, and only on a ticket that has two codes at one rate, which the fixed code set allows only after a dated rate change (none known). Worth a line for the accountant with Q5 if it ever happens.

**Width check at 32 columns** (computed by the page, table at its foot; a double-size character counts for 2). No row overflows at any width.
- **Longest row: the refund's weighed detail row « -0,785 kg x 4,900 DT/kg -3,847 », 32/32, zero slack** (refund and its duplicate). Then 30/32 for the sale's weighed row; 29 for « Servi par : Mohamed Amine Ben » and « Café moulu Bondin 250 g 6,850 ».
- The grouped VAT row « 19 % 9,075 1,725 10,800 » needs 23 of 32. The VAT label column is now at most 7 characters (« Exonéré »), so the amount columns are 8 wide at 32.
- « Arrondi » rows (signed, decision N): « Arrondi +0,003 » and « Arrondi +0,004 » need 14 of 32 columns; the widest possible, « Arrondi -0,009 », also 14.
- Ticket-block rows: « Origine : S01-T01-00000042 » 26, « Opération : Remboursement » 25, « Ticket : … » 25, « Date : … » 23, as the spec's decision 9 count says.
- `bigrefund` at 32: its weighed rows would need 34, so they wrap (longest remaining row 26, « REMBOURSEMENT » double size). At 42 columns « TOTAL TTC -114,373 DT » in double size takes exactly 42/42, on one row.
- **VAT block fallback at 32 columns** (label on its own row, the three amounts under it). It is reached when an amount is wider than its 8-wide column: **any refund of 100 DT or more** (« -100,000 », 8 characters) and **any sale of 1 000 DT or more** (« 1 000,000 », 9). The thresholds apply to the « Total » row's figures. V1.2's lower thresholds for tickets with a code tag are gone with the tags. At 35 columns and wider, `bigrefund` keeps one row per rate.
- « REMBOURSEMENT » double size: 26. « TOTAL TTC -8,114 DT » double size takes two rows at 32 and 35 (19 × 2 > 32); « TOTAL 17,427 DT » fits one row at 32 (15 × 2 = 30).

**Layout rules** (for the `ReceiptDocument` renderer):
- **Ticket block:** every row « label : value » (decision 9). A value too long for the row wraps at word boundaries, never truncated (decision 10a), and **continues indented under the value** (decision M), at its column (« Servi par : Mohamed Amine Ben » / 12 spaces + « Salah »). A single word longer than the space is cut, like a product name. Order: Ticket · [Origine] · Opération · Date · Servi par (RCPT-004).
- **Lines:** one row « name … amount » for a unit item with quantity 1; otherwise the name, then an indented detail row (« 2 x 1,350 », « 0,785 kg x 4,900 DT/kg », « Étiquette balance ») with the amount right-aligned. A refunded quantity-1 line mirrors its sale row: one row, « name … -52,000 », not « -1 x 52,000 ».
- **Line discount:** one more indented row « Remise » under the line's amount, printing −stored: « -0,200 » on a sale, « +0,200 » on a refund (RCPT-022, 051).
- Names wrap at word boundaries, never truncated. **An indented detail row that doesn't fit keeps its indent when it wraps**; its amount goes on a row of its own (`bigrefund`).
- **Subtotal rows:** « Sous-total » and « Remise sur le ticket » / « Remise d'origine (part) » print only when the ticket has a ticket discount, between a `-` rule and the `=` rule. Without them the lines go straight to the `=` rule (no `-` then `=`). Decision K.
- **Signs on a refund** (cited by ADR-014 §8 and RCPT-051): the refund prints its stored, negated values, so quantities, weights and amounts carry a minus sign (« -6 x 0,750 -4,500 », « -0,785 kg x 4,900 DT/kg -3,847 »); **unit price and price per kg stay positive**. Discount rows print **their effect on the total**, −stored: the line « Remise » (+0,200) and « Remise d'origine (part) » (+0,233; the stored `TicketDiscountShare` is −0,233). « Arrondi » prints −`Amount` with its sign, money received minus amount sold (« Arrondi +0,004 », decision N; ADR-014 accepted 2026-12-07). **The total prints the stored negative** under the sale's label (« TOTAL TTC -8,114 DT », decision 3). **Payment rows print positive, labelled by direction**: « Espèces rendues 8,110 », « Carte remboursée 2,500 » (stored −8 110, −2 500); no « Rendu ». The printed column reads as a sum: -8,114 + 0,004 = -8,110 handed back.
- **Header (V1.4, RCPT-010 v0.7):** shop name, address, « MF : … », then « Tél. : … » only when filled (no blank row in its place). **No register row** (RC or RNE), and no field for it.
- Shop name in double height; total, « REMBOURSEMENT » and « DUPLICATA » in double width and height. A total whose label and amount don't fit half the columns takes two rows.
- **Total label:** the regime's label on sales and refunds alike, « TOTAL TTC » or « TOTAL », with the signed amount (decision 3).
- **Payments:** « Arrondi » first when the ticket has a `CashRounding` row (ADR-014 §10, printed −`Amount`), then the rows in stored order: « Espèces » (tendered) then « Rendu » (change > 0); « Carte ». On a refund, by direction, positive: « Espèces rendues », « Carte remboursée »; no « Rendu ». **« Arrondi » prints with its sign** (decision N): « Arrondi +0,003 », « Arrondi -0,007 », the same convention as the discount rows (ADR-014 §8). In the page script, `ARRONDI_SIGNED = true`.
- **VAT block (V1.3, decision V.1): one row per rate.**
  - The stored `TicketVatLine` rows stay one per VAT code; storage, computation and the Z stay per code.
  - « Exonéré » (`EXEMPT`) is always a row of its own. Every other row is labelled by its stored rate (« 19 % », « 12,5 % »).
  - **A row's HT, TVA and TTC are each the sum of the stored per-code rows at that rate, never recomputed** from the grouped TTC (RCPT-001: a sum of stored fields).
  - **No code tag and no code label print on the receipt.** Order: « Exonéré » first, then ascending rate. Then « Total » (the column sums of the stored rows).
  - Columns: HT, TVA, TTC, right-aligned; **no header word over the label column** (decision L). Column width = the narrower of (width − 5) / 3 and what leaves the longest label one space.
  - **Fallback:** if an amount is wider than its column, each label takes its own row and its three amounts go under it, in thirds of the width (`bigrefund` at 32).
  - Why per rate: the VAT Code art. 18 II (invoices) and decree 2019-1126 art. 7 (NACEF tickets) ask for "rates and amounts" of the taxes, not for categories (product owner, decision V.1).
- **Separators, as V1.3 draws them** *(corrected 2026-12-07, spec v0.6 mismatch M11; the bullet used to say "`-` between blocks")*:
  - a `-` rule after the shop header, and another after the ticket block;
  - a `-` rule before the subtotal rows, only when they print (decision K);
  - `=` rules above and below the total; the payment rows follow straight after, with no separator;
  - **a blank row, not a rule**, before « Détail de la TVA » (registered regime only), before « Merci de votre visite », and between « REMBOURSEMENT » or « DUPLICATA » and the shop name;
  - on a duplicate, a blank row before « Réimprimé le … ».
- `x` instead of `×` and plain `-` for negatives; accents need PC858 or WPC1252.
- **Barcode:** digits-only payload in Code 128 set C, sale receipts only (V1.1 rule, unchanged; bars illustrative until Sprint 3).

## Flows
1. Main path: payment committed → `ReceiptDocument` built from the finalised ticket → printed (Sale finalisation, steps after COMMIT).
2. Alternatives: refund receipt (Refund flow); reprint after a print failure or on request (`Reprint`, audited, Users & Roles matrix), of a sale or of a refund.

## States
- [x] Sale, not VAT-registered (cash with ADR-014 rounding; and mixed cash + card)
- [x] Sale, VAT-registered (cash; card; two codes at one rate, grouped)
- [x] Refund, cash (ADR-014 rounding) and card; a refund of 100 DT or more
- [x] Line discount on a sale and on a refund
- [x] Duplicate of a sale and of a refund
- [x] Long cashier name; wrapped weighed detail rows; VAT block fallback
- [x] Four column counts for each, with a computed width check
- [x] With ADR-014 (V1.3 also shows « without » behind a switch, for comparison only; V1.4 drops it)
- [ ] Loading, offline, no permission: not applicable to paper. The printer states live on the Checkout mockup.
- [ ] Training-mode receipt: out of the MVP (MVP Scope), not drawn.
- [ ] English receipt: texts in the table below; not rendered (EN rows are as long or shorter: « Original: » 26 at most, spec decision 9).

## Assumptions (shown as tags in the page margin)
| Tag | Row | Status |
|---|---|---|
| A8 | Shop name, address, matricule fiscal | ADR-013 assumption A8 (ADR-013 accepted 2026-12-07; A8 stays an assumption): mandatory. Until accountant Q5 and Q29a (Q1 if retail falls under NACEF). |
| A8 opt | Phone | Optional under A8; printed only when filled. *(V1.4: the « RC : » row is gone, product owner 2026-12-08; V1.3 still draws it, M12.)* |
| Q5 | « Ticket : », « Date : », VAT detail | Whether the law requires them, and in what form: accountant Q5. Printed anyway (product rule, RCPT-011). |
| Q29c | « Opération : » | Product rule modelled on decree 2019-1126 art. 7 (NACEF only), RCPT-013. Accountant Q29c. |
| Q5a | « DUPLICATA », « Réimprimé le … » | Same number, marked (decisions 1 and 8) until the accountant answers Q5a. |
| Q5c | « Exonéré » row | Exempt wording: accountant Q5c. |
| A3 | VAT detail | VAT computed per code on the ticket total: ADR-010 A3 (accountant Q15). Printed per rate as the sum of the stored per-code rows (decision V.1). |
| **en attente ADR-014** | « Arrondi », « Rendu 2,570 », « Espèces rendues 8,110 » (and 114,370) | **Resolved 2026-12-07: ADR-014 accepted; these rows are final.** The tag stays in the validated V1.2 and V1.3 files as history; **V1.4 drops it** (2026-12-08). It marked only the rows whose content depends on ADR-014 (« Espèces 20,000 » is the same with or without it). |
| prop. (grey) | Barcode | Not settled: the barcode payload (our proposal, RCPT-090, decision 2 conditional on the Sprint 2 spike; illustrative bars until Sprint 3). *(V1.2's « prop. » on the code-tagged VAT rows is gone: no tag prints in V1.3.)* |

Other assumptions:
- Shop details, matricule fiscal and products are **synthetic** (realistic Tunisian brands for the look; prices plausible, not checked).
- Shop 01's regime is **not established**: « n'utilise pas la TVA » may mean not registered, or registered but not handling it. To confirm at the visit.
- VAT codes per product are **illustrative** (at a real grocery most of these foods would be `EXEMPT`); the rates are unverified (Q11). The two-codes ticket is **hypothetical**: no law raising R13 is known.
- The cashier name « Mohamed Amine Ben Salah » is synthetic; no real display name is known (n = 0).
- Print widths: 48 mm (32 col.) and ~52.5 mm (35 col.) on 58 mm paper, 72 mm on 80 mm paper. Approximate; real values from the printer self-test at the shop 01 visit.
- Not printed: the trade register (RC or RNE; product owner 2026-12-08, option (b); added back by a release only if accountant Q5d says a ticket needs it), VAT code labels and tags (decision V.1), a VAT mention on the not-registered receipt (Q19: nothing prints, RCPT-041), stamp duty (Q6, off, A5), the approver of a discount or refund, Arabic, the derived weight of a price-embedded scale label, HT prices per line and the decree's QR code.

## Decisions
**Decided 2026-12-06 by the product owner (K–N, applied in V1.2):**
- **K. Subtotal rows print only when the ticket has a ticket discount.** Why: the « Remise » row under the line already explains a line discount, and a subtotal equal to the total explains nothing (RCPT-030 said « any discount », which would print « Remise sur le ticket 0,000 », since −0 formats as 0,000 under RCPT-002). Follow-up for the product-analyst: reword RCPT-030's first bullet and RCPT-022's criterion (« the subtotal includes −0,200 »).
- **L. No header word over the VAT label column.** Why: « Taux » is false on the « Exonéré » row (M6), the title « Détail de la TVA » names the block, and every label reads on its own; a word costs width at 32 columns.
- **M. A wrapped cashier name continues indented under the value** (refinement of decision 10a). Why: the row stays one field to the eye, and the value keeps its 20 columns at 32. Follow-up: RCPT-012's new criterion names it.
- **N. « Arrondi » prints with its sign, « Arrondi +0,003 ».** Why: the same convention as the discount rows (« Remise d'origine (part) +0,233 »), so every effect-on-total row reads alike (ADR-014 §8). Confirmed when ADR-014 was accepted on 2026-12-07.

**Decided 2026-12-06 by the product owner, after review (V.1–V.2, applied in V1.3):**
- **V.1. The receipt's VAT block groups by rate.** One row per rate; « Exonéré » always its own row; a grouped row prints the sum of the stored per-code rows (two codes at 19 %: TVA 0,631 + 1,094 = 1,725, not a recomputed 1,724); no code tag ever prints on the receipt. Storage, computation and the Z stay per code. Why: the VAT Code art. 18 II and decree 2019-1126 art. 7 ask for "rates and amounts" of the taxes, so the customer reads rates, not our internal categories. Follow-up for the product-analyst: RCPT-040 (one row per rate, sums of stored rows, no tag; the `RCPT040_Codes_sharing_a_rate_get_code_tag` test becomes "codes sharing a rate print one summed row") and RCPT-053.
- **V.2. VAT code labels from the law** ([[Legal & Fiscal Compliance]], "VAT code labels (2026-12-06)"). Labels and tags no longer print on the receipt; they serve the product picker (rate first: « 13 % · Taux de l'art. 7-3 ») and the Z. Texts in the VAT code table below.

**Texts:** the V1.2 texts were approved by the product owner on 2026-12-06 (relayed by the lead). V1.3 adds or changes no receipt text. V1.4 removes one (`Receipt.Header.TradeRegister`) and adds none.

**Decided 2026-12-08 by the product owner (applied in V1.4):** RC/RNE option (b), **no register field anywhere**. The receipt identifies the shop by its matricule fiscal ([[Receipts & Printing]] v0.7, RCPT-010; [[Legal & Fiscal Compliance]], "Trade register: RC or RNE").

**ADR-014 rows: condition met 2026-12-07.** [[ADR-014 Cash rounding]] was accepted by the product owner on 2026-12-07, so « Arrondi » (« +0,003 », « +0,004 »), « Rendu 2,570 » and « Espèces rendues 8,110 » / « 114,370 » are **reference for Sprint 2**. The « not applied » view (« Rendu 2,573 », « Espèces rendues 8,114 », no « Arrondi ») describes no receipt the till prints. *(Until 2026-12-07 these rows were conditional on the acceptance.)*

## Open questions
1. *(Closed 2026-12-06: barcode in the MVP, decision 2a, conditional on `GS k` in the Sprint 2 spike; payload at the Sprint 3 kickoff.)*
2. *(Closed 2026-12-06: every reprint marked « DUPLICATA », decision 1a; same number, decision 8a.)*
3. *(Closed: the "only a DUPLICATA" case is accountant Q5b in [[Questions for the accountant]].)*
4. *(Closed 2026-12-06: « Servi par : », decision 4b and 9a; a long name wraps, decision 10a.)*
5. *(Closed 2026-12-06: refund total « TOTAL TTC -8,114 DT », decision 3b; the effect-on-total rows stay, RCPT-051. Cash given back: « Arrondi +0,004 », « Espèces rendues 8,110 », ADR-014 accepted 2026-12-07.)*
6. **Not-registered regime:** confirm at the visit what shop 01's current receipts show, and photograph one ([[Interview guide]]).
7. **Zero slack at 32 columns:** the reference refund's weighed row is exactly 32. Any refunded weighed item priced 10 DT/kg or more wraps (drawn in `bigrefund`). Acceptable; worth snapshot cases in RCPT-073 for the wrapped weighed row and the VAT fallback.
8. **Card refund:** whether a card sale is refunded to the card at all is [[Refund]] open point 1 (Payments spec). « Carte remboursée » is drawn in case it is.

## Texts (resource files)
FR is what the page prints; EN is for the English receipt (MVP: FR/EN). The texts new or changed in V1.2 were **approved by the product owner on 2026-12-06** (relayed by the lead); `Receipt.Payment.Rounding` was approved pending ADR-014, and is final since ADR-014's acceptance on 2026-12-07. **V1.3 changes no receipt text.** Ticket-block labels carry their colon in the resource text, because French and English punctuate differently (FR « Ticket : », EN "Ticket:"); the renderer adds one space and the value.

| Resource key | FR | EN | Status |
|---|---|---|---|
| Receipt.Header.TaxId | MF : {0} | Tax ID: {0} | new (V1) |
| ~~Receipt.Header.TradeRegister~~ | ~~RC : {0}~~ | ~~Trade reg.: {0}~~ | **removed in V1.4** (product owner 2026-12-08, option (b); RCPT-010 v0.7, M12): no register row |
| Receipt.Header.Phone | Tél. : {0} | Tel.: {0} | new (V1) |
| Receipt.Info.Ticket | Ticket : | Ticket: | **approved 2026-12-06**: colon added (M10) |
| Receipt.Info.Original | Origine : | Original: | **approved 2026-12-06**: colon added (M10) |
| Receipt.Info.Operation | Opération : | Operation: | **approved 2026-12-06**: new (M9, RCPT-013) |
| Receipt.Info.Operation.Sale | Vente | Sale | **approved 2026-12-06**: new |
| Receipt.Info.Operation.Refund | Remboursement | Refund | **approved 2026-12-06**: new |
| Receipt.Info.Date | Date : | Date: | **approved 2026-12-06**: colon added (M10) |
| Receipt.Info.ServedBy | Servi par : | Served by: | **approved 2026-12-06**: new, replaces `Receipt.Info.Cashier` « Caissier » (removed; M7) |
| Receipt.Line.ScaleLabel | Étiquette balance | Scale label | new (V1) |
| Receipt.Line.PerKg | {0} kg x {1} DT/kg | {0} kg x {1} DT/kg | new (V1) |
| Receipt.Line.Discount | Remise | Discount | **approved 2026-12-06**: new (M1, RCPT-022) |
| Receipt.Totals.Subtotal | Sous-total | Subtotal | new (V1) |
| Receipt.Totals.TicketDiscount | Remise sur le ticket | Ticket discount | new (V1) |
| Receipt.Totals.OriginalDiscountShare | Remise d'origine (part) | Original discount (share) | new (V1) |
| Receipt.Totals.Total | TOTAL | TOTAL | new (V1); also on a not-registered refund |
| Receipt.Totals.TotalInclVat | TOTAL TTC | TOTAL INCL. VAT | new (V1); also on a registered refund |
| ~~Receipt.Totals.Refunded~~ | ~~REMBOURSÉ~~ | ~~REFUNDED~~ | **removed in V1.2** (decision 3, M2): nothing uses it |
| Receipt.Payment.Rounding | Arrondi | Rounding | **approved 2026-12-06; final 2026-12-07** (ADR-014 accepted; its Changes item 9); its amount prints signed, « Arrondi +0,003 » (decision N; the sign comes from the invariant money formatter, not from the text) |
| Receipt.Payment.Cash | Espèces | Cash | new (V1) |
| Receipt.Payment.CashRefunded | Espèces rendues | Cash refunded | new (V1.1) |
| Receipt.Payment.Card | Carte | Card | new (V1); drawn since V1.2 |
| Receipt.Payment.CardRefunded | Carte remboursée | Card refunded | **approved 2026-12-06**: new (M3, RCPT-052); used only if [[Refund]] open point 1 allows card refunds |
| Receipt.Payment.Change | Rendu | Change | new (V1) |
| Receipt.Vat.Title | Détail de la TVA | VAT breakdown | new (V1) |
| Receipt.Vat.Column.Excl | HT | Excl. | **approved 2026-12-06**: split from `Receipt.Vat.Columns` (removed); no key for the label column: no header word there (decision L) |
| Receipt.Vat.Column.Vat | TVA | VAT | **approved 2026-12-06**: split from `Receipt.Vat.Columns` |
| Receipt.Vat.Column.Incl | TTC | Incl. | **approved 2026-12-06**: split from `Receipt.Vat.Columns` |
| Receipt.Vat.Total | Total | Total | new (V1) |
| Receipt.Footer.Thanks | Merci de votre visite | Thank you for your visit | new (V1) |
| Receipt.Refund.Title | REMBOURSEMENT | REFUND | new (V1) |
| Receipt.Duplicate.Title | DUPLICATA | DUPLICATE | new (V1) (Q5a) |
| Receipt.Duplicate.ReprintedAt | Réimprimé le {0} {1} | Reprinted on {0} {1} | new (V1) (Q5a) |
| ~~Receipt.Vat.NotRegisteredMention~~ | — | — | **removed in V1.2** (RCPT-041, M5): nothing prints until Q19 gives a wording |

**VAT code texts** ([[ADR-013 Shop fiscal settings]] §4; status: **decided 2026-12-06 (V.2); used in the product picker and the Z, not on the receipt**). The receipt prints only the stored rate, and « Exonéré » for `EXEMPT`, whose label is that same text. Labels and their sources: [[Legal & Fiscal Compliance]], "VAT code labels (2026-12-06)".

| Resource key | FR | EN | Status |
|---|---|---|---|
| VatCode.STD.Label | Taux général | General rate | decided 2026-12-06 (V.2); picker and Z only. Source: VAT Code art. 7 defines 19 % as the rate for operations not subject to another rate; the term « taux général » itself comes from a Ministry overview page (🟡). *(V1.2 wrongly cited a DGELF consolidation for the term.)* |
| VatCode.STD.Tag | gén. | gen. | decided 2026-12-06 (V.2); Z only |
| VatCode.R13.Label | Taux de l'art. 7-3 | Art. 7-3 rate | decided 2026-12-06 (V.2); picker and Z only |
| VatCode.R13.Tag | a7-3 | a7-3 | decided 2026-12-06 (V.2); our shorthand; Z only |
| VatCode.R7.Label | Taux du tableau B | Table B rate | decided 2026-12-06 (V.2); picker and Z only |
| VatCode.R7.Tag | tab.B | tab.B | decided 2026-12-06 (V.2); Z only |
| VatCode.EXEMPT.Label | Exonéré | Exempt | decided 2026-12-06 (V.2); printed on the receipt as the exempt row's label (RCPT-040; wording also accountant Q5c) |

No `VatCode.EXEMPT.Tag`: `EXEMPT` is the only 0 bp code and no taxed code can get 0 bp (ADR-013 §4), so its tag could never be needed. In the product picker the rate comes first: « 13 % · Taux de l'art. 7-3 ».

**ADR-014 in the page script:** the rows come from one function (`settle`), the « Arrondi » format from one constant (`ARRONDI_SIGNED = true`). **V1.4 (2026-12-08):** `settle` always rounds; the `adr014` switch and the « en attente ADR-014 » tags are removed. *(V1.2 and V1.3 still carry both, as history.)*

**Older version, 2026-12-07 (ADR-014 Changes item 11):** `Receipt V1.1.html` still lists « Arrondi » under "Not printed in V1.1, on purpose", and its script computes « Rendu » as `paid - total` (« Rendu 2,573 », « Espèces rendues 8,114 », no « Arrondi » row). Item 11 asks for that file to be corrected; it is **not edited**, because mockup files are never overwritten and V1.2 and V1.3 (validated) already draw the accepted rule. V1.1 and V1 are history: read their payment rows as superseded by V1.3.

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: sale (two regimes), refund, duplicate, at 32/35/42/48 columns; legal unknowns tagged | — |
| V1.1 | 2026-12-05 | Barcode: 12-digit numeric payload in Code 128 C (~30 mm), illustrative until Sprint 3; none on the refund. Shop 01's regime no longer stated as fact. Refund cash line « Espèces rendues 8,114 » (superseded: 8,110 with « Arrondi +0,004 » since ADR-014, accepted 2026-12-07); sign rule for refund lines written down. Q5 case "only a DUPLICATA" added. | Reviewer, via the lead |
| V1.2 | 2026-12-06 | Spec v0.5 and decisions 1–10: « label : value » ticket block with « Opération : » and « Servi par : » (M7, M9, M10); long cashier name wraps (decision 10a); refund total « TOTAL TTC -8,114 DT » (M2); line « Remise » rows on a sale and a refund (M1); VAT block per code, « Exonéré », no « Taux » header, code tag when two codes share a rate (M6); DUPLICATA tagged Q5a (M4); card, mixed, card refund and reprint of a refund drawn (M3); no placeholder on the not-registered receipt (M5); ADR-014 rows drawn behind a switch, tagged « en attente ADR-014 ». Revised after the reviewer's pass: « Signs on a refund » rule; refund ≥ 100 DT variant (wrapped weighed rows, VAT fallback); a refunded quantity-1 line mirrors its sale row; VAT column keys split; BR-011. Then decisions K–N: subtotal rows only with a ticket discount; no VAT label-column header; wrapped name indented under the value; « Arrondi » signed. Texts approved 2026-12-06; ADR-014 rows conditional on its acceptance. | Reviewer (two rounds), product owner decisions K–N; validated by the product owner 2026-12-06 (« yes to both »: mockup and texts; status set by the lead) |
| V1.3 | 2026-12-06 | Decisions V.1 and V.2: the VAT block groups by rate. One row per rate, « Exonéré » always its own row, each figure the sum of the stored per-code rows (two-codes ticket: « 19 % 9,075 1,725 10,800 », V1.2 printed two tagged rows); no code tag or label on the receipt; the tag path removed from the layout. VAT code labels from the law, for the picker and the Z; the « Taux général » source corrected. Known cost of grouping named (a hand recomputation gives 1,724, the receipt prints the charged 1,725). Everything else unchanged from V1.2. | Product owner decisions V.1–V.2 (reviewed), via the lead; reviewer: ready; **validated by the product owner 2026-12-07** (status set by the lead) |
| V1.4 | 2026-12-08 | The « RC : » header row and `Receipt.Header.TradeRegister` removed (product owner decision 2026-12-08, RC/RNE option (b); [[Receipts & Printing]] v0.7 RCPT-010, M12). Header: name, address, « MF : … », « Tél. : … » only when filled (the page now skips an empty phone). Tag « A8 opt » covers the phone only. **Then, the same day (edited in place, not validated yet):** the « en attente ADR-014 » tags and the « not applied » switch removed, ADR-014 being accepted since 2026-12-07; `settle` always rounds. Checked: the ADR-014 rows print the same as in V1.3 (« Arrondi +0,003 » / « +0,004 », « Rendu 2,570 », « Espèces rendues 8,110 » / « 114,370 »). Everything else unchanged from V1.3. | Product owner decision via the lead, 2026-12-08; reviewer's recheck via the lead, 2026-12-08 |
