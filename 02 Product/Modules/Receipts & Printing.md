---
type: module-spec
version: 0.1
status: proposed
validated: 
updated: 2026-12-05
---
# Receipts & Printing: functional spec

## Changelog
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-05 | First spec. It replaces the empty module note, which had no requirement IDs. It is written before the Receipt mockup is validated (product owner's decision, 2026-12-05). Prefix RCPT ([[Team review 2026-12-03]] #34). It covers the sale receipt, the refund receipt, reprints, the failure path, printer status, the printer profile (58/80 mm, code page), characters and the ticket barcode. |

## Purpose
Say **what the till prints for a sale or a refund, when, on which printer, and what it tells the cashier about it**. The mechanism belongs to the ADRs and flows:
- `ReceiptDocument` and `IReceiptPrinter`: [[ADR-008 Hardware abstraction]] §1, l.21 and l.26;
- commit before print: ADR-008 §3, l.35;
- the session's fiscal profile: [[ADR-013 Shop fiscal settings]] §2 and §5;
- the steps: [[Sale finalisation]] and [[Refund]].

This note decides **behaviour and content**. The [[Receipt]] mockup (V1.1, to validate) decides **look**. Where the two disagree, the disagreement is listed under "Mismatches with Receipt V1.1"; the mockup is not followed silently.

**Depends on proposed ADRs.** RCPT-010, 040, 041, 053 and 060 rest on ADR-013 (proposed). RCPT-011 and 050–053 rest on [[ADR-011 Ticket lifecycle numbering refunds and data folder]] (proposed). If either ADR changes, these requirements change with it.

## What we know (evidence, n = shops)
| Fact | Evidence | n |
|---|---|---|
| Shop 01 has a USB printer that « ressemble au modèle Zebra » (« à vérifier : ticket ou étiquettes ? ») | [[2026-12-03 Entretien 01 - epicerie]] l.12 | 1 |
| Paper width, columns, code page and cutter of shop 01's printer | **Not recorded**; to get at the visit (self-test page, [[Interview guide]] l.40) | 0 |
| Whether shop 01 hands a printed receipt to every customer today | **Not recorded**; the guide doesn't ask | 0 |
| What shop 01's current receipts show | **Not recorded** (Receipt mockup, open question 6) | 0 |
| Shop 01 « n'utilise pas la TVA »: regime unknown | Interview 01 l.51 ("Ajout 2026-12-05", reported by the product owner) | 1, meaning unclear |
| Whether product names are written in Arabic in shops' catalogues | Not asked | 0 |
| Customers per day: 20–50 | Interview 01 l.17 | 1 |

**Inference, not fact:** the MVP assumes every sale prints a receipt ([[MVP Scope]] l.16). No interview shows that shops print one for every customer (n = 0).

## Legal mentions: what is sourced
The brief rule: a mention is a **legal requirement** only if a graded source in `03 Domain/` backs it. **None does.** [[Legal & Fiscal Compliance]] l.67: « Mandatory mentions on a till receipt: Not found ⚠️ ».

So **no requirement below is a legal requirement.** Each printed item is either a product rule, with its reason given, or an ADR assumption, named as such. Every legal point is a question for the accountant.

| Candidate mention | What `03 Domain/` says | Grade | Treatment in this spec |
|---|---|---|---|
| Shop name, address | Nothing for receipts (l.67) | ⚠️ not found | Printed from the session profile (RCPT-010). Which fields are mandatory follows ADR-013 assumption **A8** (proposed), not law. Q5 |
| Matricule fiscal | Listed among **invoice** mentions, VAT Code art. 18 (l.66), from secondary sources | ⚠️ | Same as above (A8). Q5 |
| Ticket number | Invoice numbering continuous (l.68) | ⚠️ | Printed: product rule, needed to find the ticket for a refund (RCPT-011). Q5 |
| Date and time | Invoice mentions (l.66) | ⚠️ | Printed: product rule (RCPT-011). Q5 |
| VAT detail per rate | Invoice mentions (l.66) | ⚠️ | Printed when the shop is VAT-registered: ADR-013 §2b (RCPT-040). Q5, Q19 |
| A mention for a shop that is not VAT-registered | Nothing | — | **Not printed**, no wording proposed (RCPT-041). Q19 |
| « Droit sur les tickets de vente » | Exists, CDET art. 117-I n° 10, cited by LF 2026 art. 20(7) (l.54); **amount and scope not read** | ✅ exists, ⚠️ amount and scope | **Not printed**: off by default ([[ADR-010 Money VAT rounding and Z report]] §8, A5). Out of scope until Q6 |
| « DUPLICATA » on a reprint | Nothing | — | Printed: product rule, so a second copy never looks like a second sale (RCPT-061). **Not asked yet**: Q5 doesn't mention it (see Open questions) |
| An obligation to hand over a receipt at all | Nothing | — | Not asked yet (see Open questions) |

## Requirements
> Test names cite the ID, e.g. `RCPT061_Every_reprint_marked_duplicata`. The **Source** column grades the evidence: *accepted* / *proposed* for ADRs, ✅ 🟡 ⚠️ for legal claims ([[Legal & Fiscal Compliance]] scale), A/B/C + *extract* for hardware claims ([[Hardware market options (Tunisia)]] scale).
>
> **Reference tickets** used in the criteria are the mockup's synthetic data, whose amounts the reviewer checked (Receipt mockup l.28):
> - **Reference sale** `S01-T01-00000042`, committed 2026-12-05 09:42 UTC: seven lines with a gross total of 17,927, a ticket discount of 0,500 (BR-009), a total of 17,427, and 20,000 cash tendered.
> - **Reference refund** `S01-T01-00000051`: the water line (6 × 0,750) and the chickpeas line (0,785 kg × 4,900) of the reference sale.

### A. The document
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-001 | The receipt is a device-neutral `ReceiptDocument`, built in the domain **from the finalised ticket's stored rows** (Ticket, TicketLine, TicketVatLine, Payment, session profile). It is never built from the cart, and no figure is recomputed. | Given the reference sale is finalised, when its `ReceiptDocument` is built, then every printed amount equals a stored field (line `GrossAmount`, `LineDiscount`, `TicketDiscount`, `Total`, the `TicketVatLine` rows, `Tendered`, `Change`), and building it needs no cart object. Given a `TicketVatLine` is stored with a value that differs from a recomputation, then the printed value is the stored one. | BR-001; ADR-008 §1 l.26 (accepted); Sale finalisation l.180; Data Model l.220 | Receipt V1.1 (all variants) | MVP | draft |
| RCPT-002 | **Money and quantity format, the same in every language:** dinars with 3 decimals, a comma as decimal separator, an ASCII space (0x20) as thousands separator, a plain hyphen-minus for negatives, and « DT » after the total. Weights print in kg with 3 decimals. The format is written explicitly, **never taken from the .NET culture**: with ICU, .NET's fr-FR group separator is a narrow no-break space (U+202F), which no receipt code page holds (to confirm in the test). | Given 1 234 500 millimes, then « 1 234,500 ». Given −8 114, then « -8,114 ». Given 0, then « 0,000 ». Given 785 g, then « 0,785 kg ». Given any amount, then every byte sent is in the profile's code page (RCPT-082). | BR-003; Receipt mockup layout rules l.35 | V1.1 | MVP | draft (decision 6: the EN format) |
| RCPT-003 | **Language:** labels come from the resource files in the store's receipt language, FR or EN ([[Data Model]] l.115). Product names print as stored (snapshot), never translated. | Given the receipt language is EN, then « TOTAL INCL. VAT », « Cash » and « Change » print, and the product names are the same as on the FR receipt. Given a label missing from the EN file, then the build fails in CI, not at the till. | MVP Scope l.16; [[ADR-004 Languages French and English]] (accepted); ADR-013 C3 (proposed) | V1.1 Texts table | MVP | draft |
| RCPT-004 | **Block order**, top to bottom: [« DUPLICATA »] · [« REMBOURSEMENT »] · header (RCPT-010) · ticket block (RCPT-011, 012) · lines (RCPT-020–023) · totals (RCPT-030) · payments (RCPT-031) · VAT block (RCPT-040, 041) · footer (RCPT-032) · barcode (RCPT-090) · [« Réimprimé le … » · « DUPLICATA »]. Separators: `-` between blocks, `=` above and below the total. Bracketed blocks print only when they apply. | Given each of the four mockup variants, then the blocks appear in this order and no others. | Receipt mockup l.30–36 | V1.1 | MVP | draft |

### B. Header and ticket block
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-010 | The header prints the receipt details of the **profile of the ticket's session**: shop name (double height, centred), address, « MF : … », then « RC : … » and « Tél. : … » **only when filled**. Which fields are mandatory is the code list of ADR-013 A8, **an assumption, not a legal fact** (Legal l.67). | Given session 1 opened with profile v1 and the Manager saves v2 during session 1, then every ticket of session 1 prints v1, and the first ticket after the next session opens prints v2. Given an empty RC, then no RC line and no blank line. | ADR-013 §2a l.59–63, §5 l.126–129 (proposed); BR-013 (proposed); A8 | V1.1, tags A8, A8 opt | MVP | draft (depends on ADR-013) |
| RCPT-011 | The ticket block prints « Ticket » with the stored `Number`, as written, and « Date » with the commit time (`CreatedAtUtc`) converted to **Africa/Tunis** local time, as `dd/MM/yyyy HH:mm`. Use the time-zone database, not a fixed offset. **Product rule** (the refund lookup needs the number); whether the law requires them is Q5. | Given the reference sale committed at 2026-12-05T09:42:00Z, then « Ticket S01-T01-00000042 » and « Date 05/12/2026 10:42 ». | BR-004; ADR-011 §2 l.39 (proposed); Data Model l.184, l.189; ADR-013 §4 (Africa/Tunis) | V1.1, tag Q5 | MVP | draft |
| RCPT-012 | The ticket block prints the **display name of the ticket's cashier** (`CashierId`: the user logged in at payment, USER-016). This holds for reprints too because `UserManagement` has no rename ([[Users & Roles]] l.89). If a rename is ever added, the name must be snapshotted on the ticket. | Given Sami logged in at payment, then the cashier row shows « Sami ». Given the Manager switched in before payment, then it shows the Manager's name. | USER-004, USER-016 | V1.1 « Caissier » | MVP | draft (decision 4: the label) |

### C. Lines
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-020 | One entry per ticket line, in `LineNo` order. The name is the line's **snapshot** `ProductName`, never today's catalogue. | Given "Harissa Sicam 135 g" renamed in the catalogue after the sale, when the ticket is reprinted, then the old name prints. | ADR-005 (accepted); Data Model l.205 | V1.1 | MVP | draft |
| RCPT-021 | **Line layout:**<br>• a unit line with quantity 1: one row, « name … amount »;<br>• a unit line with quantity > 1: the name, then an indented row « {qty} x {unit price} … amount »;<br>• a line weighed at the till or typed by hand: the name, then « {kg} kg x {price} DT/kg … amount »;<br>• a scale-label line (`WeightSource = Label`): the name, then « Étiquette balance … amount ».<br>The amount on the line is `GrossAmount`. **Every** label line prints « Étiquette balance », including weight-embedded labels: the stored line can't tell a derived weight from a read one, and a derived weight can be a gram off the label (ADR-010 §3). | Given the reference sale at 42 columns:<br>• « Spaghetti Randa 500 g » is on one row with « 0,980 »;<br>• « Lait Délice demi-écrémé 1 L » is followed by « 2 x 1,350 » and « 2,700 »;<br>• « Pois chiches (vrac) » is followed by « 0,785 kg x 4,900 DT/kg » and « 3,847 »;<br>• « Olives noires » is followed by « Étiquette balance » and « 4,320 ». | BR-006, BR-008; ADR-010 §3 (accepted); Data Model l.210 | V1.1 | MVP | draft |
| RCPT-022 | **Line discount:** a line with `LineDiscount` ≠ 0 gets one more indented row, « Remise » with the negative amount, under its amount row. **Not drawn in V1.1** (mismatch M1). | Given 2 × 1,350 with a 0,200 line discount, then the rows are « Lait Délice… », « 2 x 1,350 … 2,700 » and « Remise … -0,200 »; and the subtotal (RCPT-030) includes −0,200. | MVP Scope l.14; ADR-010 §3 | **missing** | MVP | draft (decision 5: the layout) |
| RCPT-023 | Names wrap at word boundaries and are **never truncated**. A single word longer than the line is cut across rows. The amount goes on the last row of the name if it fits, otherwise on a row of its own, right-aligned. | Given « Lait Délice demi-écrémé 1 L » at 32 columns, then every character of the name prints and no row exceeds 32 columns. | Receipt mockup l.32 | V1.1 | MVP | draft |

### D. Totals, payments, footer
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-030 | **Totals:**<br>• When the ticket has any discount, print « Sous-total » (sum of `GrossAmount − LineDiscount`), then « Remise sur le ticket » (−`TicketDiscount`).<br>• Then the total, double width and height, between `=` rules: « TOTAL TTC » if the session profile is VAT-registered, « TOTAL » if not, with `Total` and « DT ».<br>• At a width where label + amount don't fit in half the columns, the label and the amount take one row each. | Given the reference sale, VAT-registered, then « Sous-total 17,927 », « Remise sur le ticket -0,500 », « TOTAL TTC 17,427 DT ». Given the same sale, not registered, then « TOTAL 17,427 DT ». Given no discount, then no « Sous-total » row. Given 32 or 35 columns, then « TOTAL TTC » and « 17,427 DT » are on two rows; given 42 or 48, one row. | BR-009; ADR-010 §6; ADR-013 §2b (proposed) | V1.1 | MVP | draft |
| RCPT-031 | **Payments:** one row per stored `Payment`.<br>• Cash: « Espèces » with `Tendered`, then « Rendu » with `Change` when > 0.<br>• Card: « Carte » with `Amount`.<br>• `CashRounding`, if present: « Arrondi » with `Amount` (off by default, A4).<br>A mixed payment prints both rows. | Given the reference sale, then « Espèces 20,000 » and « Rendu 2,573 ». Given 10,000 cash and 7,427 card, then « Espèces 10,000 », « Carte 7,427 » and no « Rendu ». | Data Model l.226–228; ADR-010 §8 | V1.1 (cash only; card, mixed and rounding **not drawn**) | MVP | draft |
| RCPT-032 | **Footer:** « Merci de votre visite », centred, from the resource files. No shop-editable footer in the MVP. | Given any sale, then the footer is the resource text in the receipt language. | — (product choice) | V1.1 | MVP | draft |

### E. VAT block and regime
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-040 | **VAT-registered profile:**<br>• print « Détail de la TVA », then one row per stored `TicketVatLine`, by ascending rate: rate, HT, TVA, TTC;<br>• then a « Total » row with the sums;<br>• the rate prints from basis points as a percentage, with decimals only when needed (« 19 % », « 12,5 % »).<br>**Never recomputed** (RCPT-001). Whether the law requires this block is Q5; VAT per rate on the ticket total is assumption A3 (Q15). | Given the reference sale, then:<br>• 0 %: 0,369 / 0,000 / 0,369;<br>• 7 %: 6,839 / 0,479 / 7,318;<br>• 19 %: 8,185 / 1,555 / 9,740;<br>• Total: 15,393 / 2,034 / 17,427.<br>Test: `BR007_…` figures equal the printed ones. | BR-007, BR-008; ADR-010 §5 (accepted, A3); ADR-013 §2b (proposed) | V1.1, tags Q5, A3 | MVP | draft |
| RCPT-041 | **Not VAT-registered profile:**<br>• no VAT block, and the total is labelled « TOTAL »;<br>• the `TicketVatLine` rows are **still stored** (ADR-013 §2b);<br>• **nothing is printed in place of the block**: no placeholder, no blank lines, until Q19 gives a wording. | Given the reference sale in a not-registered session, then no « TVA » text prints, no line reads « [mention TVA, si exigée] », and the ticket still has 3 `TicketVatLine` rows. | ADR-013 §2b l.65–68, test `BR013_Not_registered_receipt_hides_VAT_but_lines_stored` (proposed) | V1.1 grey placeholder (mismatch M5) | MVP | draft (wording: Q19) |

### F. Refund receipt
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-050 | A refund receipt starts with « REMBOURSEMENT » (double size, centred). The ticket block adds « Origine » with the original ticket's number, under « Ticket ». | Given the reference refund, then « REMBOURSEMENT » is the first printed row and « Origine S01-T01-00000042 » follows « Ticket S01-T01-00000051 ». | BR-001; ADR-011 §4 (proposed); Refund flow | V1.1 refund | MVP | draft |
| RCPT-051 | **Lines and totals print the stored, negated values** (ADR-011 §4): quantity, weight and amounts carry a minus sign. Unit price and price per kg stay positive. Two exceptions print the effect on the total:<br>• the discount row is labelled « Remise d'origine (part) » and prints −(sum of the shares), so it is positive;<br>• the total row (decision 3). | Given the reference refund, then the rows are:<br>• « -6 x 0,750 … -4,500 »;<br>• « -0,785 kg x 4,900 DT/kg … -3,847 »;<br>• « Sous-total -8,347 »;<br>• « Remise d'origine (part) +0,233 »;<br>• a total of « -8,114 DT ». | BR-008, BR-009; ADR-011 §4 l.55–59 (proposed); Receipt mockup l.36 | V1.1 refund | MVP | draft (decision 3) |
| RCPT-052 | **Refund payment rows are labelled by direction and print the amount handed back, as a positive number:** « Espèces rendues 8,114 » for a stored cash payment of −8 114; « Carte remboursée » for a card refund (label not drawn, needs OK). No « Rendu » row on a refund. | Given the reference refund paid in cash, then « Espèces rendues 8,114 » and no « Rendu ». | Refund flow l.73, open point 1 | V1.1 refund (card **not drawn**) | MVP | draft |
| RCPT-053 | The VAT block of a refund prints **the refund's own stored `TicketVatLine` rows** (negative), under the **current** session's regime (assumption A10). | Given the reference refund, VAT-registered, then:<br>• 7 %: -3,495 / -0,245 / -3,740;<br>• 19 %: -3,676 / -0,698 / -4,374;<br>• Total: -7,171 / -0,943 / -8,114.<br>Given the original was sold under "not registered" and the refund is made in a "registered" session, then the VAT block prints (test `BR013_A10_Refund_after_regime_change_uses_current_profile`). | BR-007; ADR-011 §4; ADR-013 §5 l.137, A10 (proposed), Q21 | V1.1 refund | MVP | draft (A10) |

### G. Reprint
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-060 | **Reprint** of any sale or refund (the last ticket, or one found by number). Rules:<br>• **content** comes from the stored ticket and **its session's profile**;<br>• **layout** comes from the **current** printer profile;<br>• allowed to both roles;<br>• one audit entry per reprint, targeting the ticket Id, written before printing; **no entry, no print** (USER-052). | Given the reference sale, when it is reprinted after the receipt details changed and after the printer profile moved from 48 to 32 columns, then:<br>• the old details print;<br>• the layout is 32 columns;<br>• the figures are unchanged;<br>• one `Reprint` audit entry exists.<br>Given the audit write fails, then nothing prints and an error is shown. Test `BR013_Reprint_uses_profile_of_ticket_session`. | Users & Roles l.77, USER-050, USER-052; ADR-013 §2c l.74, §5 (proposed); Sale finalisation l.143–147 | V1.1 duplicate | MVP | draft |
| RCPT-061 | **Every reprint is marked**:<br>• « DUPLICATA » in double size as the first and last rows;<br>• « Réimprimé le {dd/MM/yyyy} {HH:mm} » (time of the reprint) above the last one.<br>The original prints once, unmarked. Every later job of the same ticket is a duplicate, **whatever the transport reports**. This keeps a late-printing queued job (spooler) from giving the customer two unmarked receipts.<br>A reprinted refund prints both « DUPLICATA » and « REMBOURSEMENT ». | Given the reference sale whose first job was sent to a spooler printer, when the cashier reprints at 10:47, then the second job starts and ends with « DUPLICATA », shows « Réimprimé le 05/12/2026 10:47 », and has the same number and figures. Given a reprinted refund, then « DUPLICATA » is followed by « REMBOURSEMENT ». | Product rule (no legal source); Hardware market l.125 (C, *extract*); Receipt mockup open question 2 | V1.1 duplicate (refund duplicate **not drawn**) | MVP | draft (decision 1; accountant Q5 extension) |

### H. Print path, failures, printer status
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-070 | **The ticket is committed before anything is printed.** A print failure never rolls back, blocks or hides a paid sale. The cashier gets « Réimprimer ». | Given the printer simulator set to fail, when the reference sale is paid, then the ticket exists with its number, the next ticket gets the next number, and the screen offers « Réimprimer ». | BR-001; ADR-008 §3 l.35 (accepted); Sale finalisation l.136–148, l.195 | Checkout V1.1 states « Vente enregistrée… », « plus de papier » | MVP | draft |
| RCPT-071 | **The till claims only what the transport can report.**<br>• **Without read-back** (e.g. the Windows spooler with a generic driver): after sending, the till says « Ticket envoyé à l'imprimante » with « Réimprimer ». It never says "printed", and shows no spinner.<br>• **With read-back:** « Imprimante : plus de papier » or « Imprimante non connectée » when reported.<br>Which transports read back is the **Sprint 2 spike's** output. Until then, only TCP 9100 and serial are assumed able to (`DLE EOT`). | Given a spooler profile, when a sale is paid, then the screen shows « Ticket envoyé à l'imprimante » and no "printed" text in any state. Given the simulator on a status transport reporting paper end, then « Imprimante : plus de papier » shows and the sale stays saved. | ADR-008 §1 l.21; Checkout mockup l.37–39; Hardware market l.122–126 (A for `DLE EOT`; C *extract* for the spooler) | Checkout V1.1 | MVP | draft (spike) |
| RCPT-072 | Printing is **asynchronous, with a timeout**. A printer that doesn't answer never stops the next sale. | Given the simulator never answers, when the reference sale is paid, then the cashier can scan the next item at once, and the failure state shows once the timeout ends (value set by the spike). | ADR-008 §3 l.38 (accepted) | Checkout V1.1 | MVP | draft |
| RCPT-073 | The **printer simulator** writes the receipt as plain text at the profile's column count. That text is the test oracle for layout (snapshot tests, Verify, Sprint 2). | Given the reference sale at 32, 35, 42 and 48 columns, then the simulator text equals the approved snapshot for each width. | ADR-008 §5 l.47 (accepted); Sprint Plan l.28 | V1.1 (the four widths) | MVP | draft |

### I. Printer profile, width, characters
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-080 | **Printer profile** (a till device setting, Manager, audited; not fiscal, not versioned). Fields:<br>• **transport**: spooler printer name, TCP host and port (9100), or COM port and speed;<br>• **columns per line**: an integer, set explicitly and **never derived from paper width**;<br>• **code page**: PC858 or WPC1252, with its `ESC t` value;<br>• **cutter**: yes/no;<br>• **prints barcodes**: yes/no.<br>No drawer fields while the drawer is out of the MVP. Named presets per model are a UX matter. After the receipt: a partial cut if the cutter is "yes", otherwise a feed long enough to tear off. | Given a profile with columns 35, PC858, `ESC t` 19 and cutter yes, then the bytes start with `ESC t 19`, and every row is ≤ 35 columns and ends with a cut. Given cutter no, then no cut command is sent. Given a Cashier, then the profile isn't offered (USER-026). | ADR-013 §2c l.70–74 (proposed); ADR-008 §5 (accepted); Hardware market l.111–121, l.146 (B/C, *extract*); Users & Roles `Settings` | — (settings screen not drawn) | MVP | draft |
| RCPT-081 | **The 58/80 mm question: both are supported**, through the column count. The tested widths are **32, 35, 42 and 48 columns**. The pilot's width is unknown until the shop 01 visit, so **no default**: first-run setup asks for it (or a preset). | Given each of the four widths and the four mockup variants, then no row exceeds the width; a double-size character counts for 2; the barcode fits the print width (RCPT-090). | Hardware market l.111–115 (C/B, *extract*); interview 01 l.12; Receipt mockup l.11 | V1.1 (four widths) | MVP | draft |
| RCPT-082 | **Characters:**<br>• text is encoded in the profile's code page, never sent as UTF-8;<br>• a character outside the code page is transliterated when a Latin equivalent exists (« œ » → « oe »), otherwise it prints as « ? »;<br>• the renderer itself only emits `x`, `-` and ASCII spaces (no `×`, no `−`, no U+202F). | Given « Délice », then « é » is 0x82 on PC858 and 0xE9 on WPC1252. Given « Bœuf haché » on PC858, then « Boeuf haché ». Given an Arabic-only name, then « ? » characters and no exception (open question 7). | Hardware market l.117–121 (A, *extract*: Epson code tables); Receipt mockup l.35 | V1.1 | MVP | draft |

### J. Ticket barcode
| ID | Requirement | Acceptance criteria | BR / source | Mockup | MVP | Status |
|---|---|---|---|---|---|---|
| RCPT-090 | **Sale receipts, originals and duplicates**, print the ticket's **digits-only payload** as **Code 128 set C**, centred, with the digits printed below. The payload is store number + till number + sequence, e.g. `010100000042`: 12 digits, 101 modules, about 30 mm at 2 dots per module.<br>• **No barcode on a refund receipt** (a refund can't be refunded).<br>• No barcode when the profile says "prints barcodes: no"; the number in the ticket block still allows typing it.<br>**Proposal, not a legal mention.** The payload is fixed at the Sprint 3 kickoff, and `GS k` is confirmed on the pilot's printer in the Sprint 2 spike. | Given the reference sale at 32 columns (48 mm print width), then the barcode decodes to `010100000042` with the till's own scanner, and its width ≤ 48 mm. Given the reference refund, then no barcode. Given "prints barcodes: no", then no barcode, the rest is unchanged. | Refund flow l.136, open point 4; Hardware market l.133 (digits-only scanner); Receipt mockup l.37 | V1.1 (illustrative bars) | MVP | draft (decision 2) |

**Count: 30 requirements**, RCPT-001 to RCPT-090. Numbering leaves gaps per block, as in [[Users & Roles]], so later IDs never force a renumber.

### Delivery by sprint
| Sprint | Requirements | Why then |
|---|---|---|
| 2 (printing) | RCPT-001–004, 010–012, 020–023, 030–032, 040–041, 050–053, 060–061 (domain), 070, 072, 073, 080–082 | The `ReceiptDocument`, the ESC/POS renderer, the simulator and the spike ([[Sprint Plan]] l.28) |
| 2 spike, then 3 kickoff | RCPT-071 (which transports read back), RCPT-090 (`GS k` in the spike; payload at the Sprint 3 kickoff) | Need a real printer and the scanner decision |
| 3 | Receipt details and regime entry ([[ADR-013 Shop fiscal settings]] §4 gap: Shop settings screen) | RCPT-010 needs data to print |
| 5 | The screen half of RCPT-060 (« Réimprimer », last ticket) and RCPT-071 (printer states) | Checkout screens |

## Traceability (requirement ↔ BR ↔ test ↔ mockup)
> Kept in this note: the accepted method has **no separate traceability note** ([[Sprint Plan]] l.18; [[Team review 2026-12-03]] decision 1). Test names are proposals for the test-engineer.

| Req | BR / ADR | Test name(s) | Mockup |
|---|---|---|---|
| RCPT-001 | BR-001; ADR-008 §1 | `RCPT001_Receipt_amounts_come_from_stored_ticket_rows` | Receipt V1.1 |
| RCPT-002 | BR-003 | `RCPT002_Money_format_comma_decimals_ascii_space_groups` | Receipt V1.1 |
| RCPT-003 | ADR-004 | `RCPT003_Receipt_labels_follow_receipt_language` | Receipt V1.1 |
| RCPT-004 | — | `RCPT004_Blocks_print_in_order_per_variant` | Receipt V1.1 |
| RCPT-010 | BR-013 (proposed), ADR-013 A8 | `BR013_Receipt_details_change_applies_from_next_session`, `RCPT010_Optional_fields_print_only_when_filled` | Receipt V1.1 |
| RCPT-011 | BR-004 | `RCPT011_Number_and_local_Tunis_time_printed` | Receipt V1.1 |
| RCPT-012 | USER-016 | `RCPT012_Cashier_is_user_at_payment` | Receipt V1.1 |
| RCPT-020 | ADR-005 | `RCPT020_Reprint_uses_snapshot_product_name` | Receipt V1.1 |
| RCPT-021 | BR-006, BR-008 | `RCPT021_Line_layout_unit_quantity_weight_label` | Receipt V1.1 |
| RCPT-022 | ADR-010 §3 | `RCPT022_Line_discount_row_under_line` | missing (M1) |
| RCPT-023 | — | `RCPT023_Names_wrap_never_truncate` | Receipt V1.1 |
| RCPT-030 | BR-009; ADR-013 §2b | `RCPT030_Totals_label_by_regime_and_width` | Receipt V1.1 |
| RCPT-031 | ADR-010 §8 | `RCPT031_Payment_rows_cash_change_card_mixed` | Receipt V1.1 (cash) |
| RCPT-032 | — | `RCPT032_Footer_from_resources` | Receipt V1.1 |
| RCPT-040 | BR-007, BR-008 | `RCPT040_Vat_block_prints_stored_lines` | Receipt V1.1 |
| RCPT-041 | BR-013 (proposed) | `BR013_Not_registered_receipt_hides_VAT_but_lines_stored`, `RCPT041_No_placeholder_printed` | Receipt V1.1 |
| RCPT-050 | BR-001 | `RCPT050_Refund_title_and_origin_number` | Receipt V1.1 |
| RCPT-051 | BR-008, BR-009; ADR-011 §4 | `RCPT051_Refund_lines_print_negated_values` | Receipt V1.1 |
| RCPT-052 | ADR-011 §4 | `RCPT052_Refund_payment_rows_positive_by_direction` | Receipt V1.1 (cash) |
| RCPT-053 | BR-007; ADR-013 A10 | `BR013_A10_Refund_after_regime_change_uses_current_profile`, `RCPT053_Refund_vat_block_from_refund_lines` | Receipt V1.1 |
| RCPT-060 | BR-013 (proposed); USER-052 | `BR013_Reprint_uses_profile_of_ticket_session`, `RCPT060_Reprint_audited_before_print` | Receipt V1.1 |
| RCPT-061 | — | `RCPT061_Every_reprint_marked_duplicata` | Receipt V1.1 |
| RCPT-070 | BR-001; ADR-008 §3 | `RCPT070_Print_failure_keeps_sale` | Checkout V1.1 |
| RCPT-071 | ADR-008 §1 | `RCPT071_No_printed_claim_without_readback` | Checkout V1.1 |
| RCPT-072 | ADR-008 §3 | `RCPT072_Printer_timeout_never_blocks_next_sale` | Checkout V1.1 |
| RCPT-073 | ADR-008 §5 | `RCPT073_Simulator_text_matches_snapshot_{32,35,42,48}` | Receipt V1.1 |
| RCPT-080 | ADR-013 §2c | `RCPT080_Profile_code_page_and_cutter_bytes` | — |
| RCPT-081 | — | `RCPT081_No_row_exceeds_columns_at_each_width` | Receipt V1.1 |
| RCPT-082 | — | `RCPT082_Encoding_and_transliteration` | Receipt V1.1 |
| RCPT-090 | — | `RCPT090_Sale_barcode_payload_none_on_refund` | Receipt V1.1 |

## Mismatches with Receipt V1.1
| # | What | Which side is right | Why |
|---|---|---|---|
| M1 | **Line discounts aren't drawn.** The renderer has no layout for them. | **Spec** (RCPT-022). The mockup needs a variant. | MVP Scope l.14 puts line discounts in the MVP. A receipt that shows a lower total with no line saying why can't be checked by the customer. |
| M2 | Refund total « **REMBOURSÉ −8,114 DT** » | **Neither yet** (decision 3). Recommendation: « TOTAL TTC -8,114 DT » (« TOTAL » when not registered). | A direction label plus a minus reads as "refunded minus 8,114", which is the double negative the mockup itself avoids on the cash line (open question 5). The neutral label keeps the column sum (-8,347 + 0,233 = -8,114), and the title already says REMBOURSEMENT. |
| M3 | Card, mixed cash + card, card refund, « Arrondi », and the **reprint of a refund** aren't drawn | **Spec** (RCPT-031, 052, 061). Minor. | The same patterns, but « Carte remboursée » has no resource key, and the DUPLICATA + REMBOURSEMENT stack has never been seen at 32 columns. |
| M4 | The mockup tags DUPLICATA, ticket number, date and VAT detail as « Q5 », and [[Sale finalisation]] l.200 says "Is a reprint marked DUPLICATA? Accountant Q5". | **Neither.** [[Questions for the accountant]] Q5 (l.23) asks about MF, VAT detail, number and date, **not duplicates**. | Unless Q5 is extended, the accountant is never asked about duplicates. Follow-up for the compliance-researcher. |
| M5 | Grey line « [mention TVA, si exigée] » on the not-registered receipt | **Agree in substance; the spec states it.** RCPT-041: nothing prints and no space is reserved. | The mockup says it is a placeholder; the renderer must not take it as a text. |
| M6 | VAT row « 0 % » for exempt goods | **Open** (open question 4). Keep « 0 % » until the accountant answers. | The [[Data Model]] l.253 makes "exempt" a code with 0 bp. "Exempt" and "zero-rated" can be different legal notions; no source says which wording a receipt needs. |
| M7 | Label « Caissier » (masculine) | **Open** (decision 4). | The mockup's open question 4 already names it. |

**Agreements worth stating:** the barcode payload and Code 128 C geometry; no barcode on refunds; every scale-label line prints « Étiquette balance »; `x` and `-` instead of `×` and `−`; content from the session profile and layout from the current profile on a reprint; the refund sign rule. All are covered above.

## Out of scope (v1)
| Item | Why | Trigger |
|---|---|---|
| **Ticket stamp line** (« droit sur les tickets de vente ») | It exists (✅), but its amount and scope are unknown (⚠️ Legal l.54). Off by default (ADR-010 §8, A5) | Q6 answered |
| **Training-mode receipt** (« FORMATION – SANS VALEUR FISCALE ») | Training mode is out of the MVP (MVP Scope l.40) | [[Feature Backlog]] "Training mode" |
| **Arabic text on receipts** | v1 receipts are FR/EN (MVP Scope l.16). Real fix: raster printing (`GS v 0`). **Not on the Feature Backlog yet** (follow-up). | Arabic UI (ADR-004), or a shop with Arabic product names |
| **Digital or e-mailed receipt** | n = 0; no customer data in the MVP | An interview asks for it |
| **Invoice from a ticket** | Already on the [[Feature Backlog]] (C) | As there |
| **Drawer kick** | Belongs to [[Hardware]] and the conditional [[MVP Scope]] proposal | As there |
| **Shop logo, editable footer, promotional text** | n = 0 | A pilot shop asks |
| **Z report print** | [[Cash Register & Shifts]] spec, Sprint 6. It reuses RCPT-002, 010, 080–082 | Sprint 6 |
| **"Original = first job the printer accepted"** (an unmarked print after a failure on a status-reporting transport) | Needs a print-job record (architect) and helps only some transports. RCPT-061 marks every reprint instead (named compromise) | Q5 says the customer must get an unmarked receipt |

## Decisions needed from the product owner
1. **Mark every reprint « DUPLICATA » before Q5 is answered?** Options: (a) yes, every reprint (RCPT-061); (b) no marking until the accountant answers; (c) mark only when the till knows the first job came out. **Recommendation: (a).** On a spooler printer the till can't know whether the first job printed (RCPT-071), and a queued job can print later. Unmarked, the customer would hold two identical receipts. (c) works only on some transports and needs a print record.
2. **Ticket barcode in the MVP?** Options: (a) yes, Code 128 C, digits-only payload, switchable per profile (RCPT-090); (b) no, refunds are found by typing the number. **Recommendation: (a)**, conditional on `GS k` working in the Sprint 2 spike. It costs one command and turns the refund lookup into one scan. The profile switch covers a printer that can't print it.
3. **Refund total label.** Options: (a) « REMBOURSÉ -8,114 DT » (mockup); (b) « TOTAL TTC -8,114 DT » / « TOTAL -8,114 DT »; (c) « REMBOURSÉ 8,114 DT » (positive). **Recommendation: (b).** No double negative, and the printed column still adds up. (c) breaks the column sum.
4. **Cashier label.** Options: (a) « Caissier : Sami » (mockup); (b) « Servi par : Sami »; (c) no cashier on the receipt. **Recommendation: (b).** Gender-neutral, and the name still helps trace a complaint. « Caisse : Sami » reads like a till number.
5. **Line discount layout** (RCPT-022). Options: (a) an indented « Remise -0,200 » row under the line; (b) the line amount printed net, with the gross on the detail row. **Recommendation: (a).** Every printed row is a stored figure, and the subtotal is the plain sum of the rows above it.
6. **Number and date format on an English receipt.** Options: (a) the same as FR (« 17,427 », « 05/12/2026 »); (b) English style (« 17.427 »). **Recommendation: (a).** The currency and the shop are Tunisian, the customer is the same whatever the language, and one format means one test.

## Open questions
1. **Accountant (compliance-researcher to add; I can't edit that note):**
   - extend **Q5** to duplicates: « Une réimpression doit-elle porter une mention (« DUPLICATA ») ? Si le premier ticket n'est jamais sorti (plus de papier), le client peut-il recevoir seulement un duplicata ? »;
   - add: « Le commerçant doit-il remettre un ticket à chaque client, même s'il ne le demande pas ? ». A "no" would allow a "print receipt: no" option;
   - add to Q5: « Pour les produits exonérés, le ticket doit-il indiquer « Exonéré » plutôt que « 0 % » ? »;
   - ADR-013 follow-up 11 (the Q19 extension, Q20, Q21) is **not yet** in the questions note; RCPT-041 and RCPT-053 depend on it.
2. **Shop 01 visit** (Interview guide, product-analyst follow-up):
   - photograph a current receipt (mockup open question 6);
   - ask « Donnez-vous un ticket à chaque client ? »;
   - ask whether product names are typed in Arabic in the current software.
   - All three are n = 0 today.
3. **Sprint 2 spike** (architect/devops): which transports read status back; whether a reprint cancels the pending spooler job; `GS k` and the code pages on the pilot's printer or its closest clone; the print timeout value.
4. **Exempt label** « 0 % » vs « Exonéré »: open question 1, third point.
5. **Payload from codes** (architect): `S01` and `T01` become `01` and `01` only if store and till codes are fixed-width with a numeric part. The [[Data Model]] l.103 says the code is set at first-run setup; it must also be constrained so the payload maps back to exactly one `Number`. Sprint 3 kickoff.
6. **Receipt language changed between print and reprint:** the figures stay, the labels change (ADR-013 C3, accepted compromise). No action unless the accountant says a reprint must match.
7. **Arabic product names** print as « ? » in v1 (RCPT-082). If the visit shows Arabic names, the Products spec needs a warning at entry, or the raster item moves up.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| Shop 01's printer may be a **label printer** (interview 01 l.12) | No ESC/POS receipt at the pilot without new hardware | Model plate and self-test at the visit; Hardware open question |
| **No interview shows receipt practice** (n = 0) | The MVP may build a receipt the shop doesn't hand out | Visit question (open question 2); accountant question (open question 1) |
| Spooler gives no status: the customer may get **only a DUPLICATA** | Possibly non-compliant, unknown | Q5 extension; named compromise in Out of scope |
| `GS k` and the code pages are **unconfirmed on clones** (*extract*, C) | Garbage barcode, or wrong accents | Profile switch "prints barcodes"; code page per profile; spike on the clone |
| .NET culture formatting leaks **U+202F** or other non-code-page characters | « ? » in every amount over 999 | RCPT-002 explicit format; RCPT-082 byte test |
| ADR-011 and ADR-013 are **proposed** | RCPT-010, 011, 040, 041, 050–053 and 060 change if they do | Accept them before Sprint 1 (Sprint Plan l.27) |
