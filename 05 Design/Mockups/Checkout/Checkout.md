---
type: mockup
screen: Checkout
version: V2.3
status: validated
validated: 2026-12-06
---
# Mockup: Checkout (and Payment)

> Files next to this note: `Checkout V1.html`, `Checkout V1.1.html`, `Checkout V2.html`, `Checkout V2.1.html` (the reviewer's pass), `Checkout V2.2.html` (variant: notes in one row of four, **not chosen**, see "V2.2" below), `Checkout V2.3.html` (**current**: V2.1's 2 × 2 note grid with V2.2's message slot), kept side by side, **never overwritten**. V2.3 changes only the payment sheet: `png/V2.3-<payment state>.png`; V2.2: `png/V2.2-<payment state>.png`. Other renders: `png/V2.1-<state>.png` (1366×768, all 27 states; every state was also rendered and checked at 1024×768), and V2's `png/V2-<state>.png` kept for comparison.
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill.
> Open it in a browser. The strip at the top (outside the till) picks the state and the screen size, with a one-line French caption for the shop owner; arrow keys step through the states. `#state=pret&w=1024&clean` opens one state without the strip, at its real pixel size.
> A **validated** mockup is the source of truth for Sprint 5.
> **Validated 2026-12-06 by the product owner: V2.3**, with the 8 decisions as recommended (V2.1 decisions 1–7, plus the 16 px after-sale line at 1024 until the texts are final) and the new texts (`Payment.Cash.MultipleOf10`, `Payment.SaveFailed.Body`, `Checkout.Done.Next`, `Checkout.LastTicket`, `Payment.Exact.A11y`, `Checkout.Done.PrintFailed.Offline`). The cash-rounding parts marked « en attente ADR-014 » become final only when ADR-014 is accepted; if it changes, those states are redrawn.
> **2026-12-07: ADR-014 and ADR-013 accepted by the product owner** (all pending choices as written, including decision N, « Arrondi » signed; M5: a note or typed amount below the nearest payable amount stays partial; Point 1: an exact typed amount is accepted). The cash-rounding parts of V2.3 are **final**, with one difference, below. The validated HTML files are not edited (never overwritten).
> **Conflict with the validated V2.3 HTML (2026-12-07):** V2.3 shows « Arrondi » **unsigned when positive and with a Unicode minus when negative** (« Arrondi 0,003 », « Arrondi −0,007 »: its captions for `vendu-1750` and `vendu-exact`, its sold list and its audit table; the page's money format writes U+2212). ADR-014 as accepted (§8, decision N, test `BR014_Rounding_printed_as_received_minus_sold`) prints it **always signed, with the ASCII hyphen**: « Arrondi +0,003 », « Arrondi -0,007 », as on the receipt. **The rule is ADR-014's**; the screen follows it so that screen and paper read the same (V2.1 decision 5's own reason). Sprint 5 builds the sold list from the same invariant money formatter as the receipt, signed; the next Checkout version redraws the sold list and captions. Every other figure of V2.3 (kept 17,430, rendu 2,570, the two « Compte juste » keys, partial « reste 0,008 ») matches the accepted ADR.
> **Wider than « Arrondi » (2026-12-07, reviewer):** V2.3's money format (`fmt` in the page script) writes U+2212 for **every negative amount on screen**, not only « Arrondi ». [[Receipts & Printing]] v0.6 RCPT-002 requires **one money formatter for the screen, the receipt and the Z, with the ASCII hyphen** `-`. So every negative figure V2.3 draws reads with `-` in Sprint 5. Two resource texts in this note also carry a literal U+2212 before a placeholder: `Checkout.Line.Removed` « (−{1} DT) » and `Checkout.Subtotal` « Remise sur le ticket −{1} DT ». Rule: **the sign comes from the formatter, never from the text**. These texts pass the signed amount and drop their own minus. The States table's « stock : −1 » is a quantity, not money; I recommend the same hyphen there, so the screen has one minus sign; the texts table below is not re-approved for this, because it is a formatting rule, not a wording change. The next Checkout version redraws them.
> **Older files (2026-12-07, ADR-014 Changes item 12):** `Checkout V1.1.html` still shows « Rendu 2,573 » in its after-sale view (`doneBody`), and `Checkout V1.html` too. Item 12 asks for V1.1 to be corrected; it is **not edited**, because mockup files are never overwritten and V2.3 (validated) already draws 2,570. Read V1 and V1.1's change as superseded.

## V2: Checkout and Payment in direction G3 (2026-12-06)
> The product owner chose **G3** on 2026-12-06 (`05 Design/Directions/Direction G3.html`, `Directions.md` G3 section). V2 redraws Checkout and Payment in G3 as **the reference every later screen follows**, fixes the four weak points of the lead's G3 critique, and adds **cash rounding** (ADR-014, being written as proposed; accepted 2026-12-07). Sections after this one describe V1.1; where they disagree with V2, V2 is the proposal.
> **Open it:** the strip picks the state (grouped Caisse / Paiement / Vendu), the banknote set (« 5 · 10 · 20 · 50 » or « 10 · 20 · 50 ») and the screen size. `#state=paiement&w=1024&clean` opens one state at real size; `&notes=3` switches to the 3-note set. `#audit` opens a review-only page that renders **every state at both sizes and both note sets** (68 renders) and measures them in the page with Rubik loaded: overflow, elements outside their panel, key or button, clipped text, targets under 48 px, smallest text, newest line visible, key and figure sizes, tender positions compared between states, ADR-014's worked examples recomputed, plus a contrast table with the glare model.
> Built with the `impeccable` skill. Brief: the lead, 2026-12-06 (G3 batch 1), plus the cash-rounding review update the same day.
> **V2.1 (same day, the reviewer's pass).** The text below describes V2.1; V2 is kept as delivered. Asked as "update V2 in place"; written as a new file because versions are never overwritten. What changed:
> - **Settlement follows ADR-014 §2–§4.** `nearest` = cash still due rounded to 10 millimes, half away from zero, never 0 when something is due. A note or a typed amount settles when it **reaches the nearest payable amount**; the cash kept is that amount, the change is `handed over − kept`. 20 DT on 17,425 → kept 17,430, rendu **2,570** (V2 showed 2,580). The exact due is accepted as is. The audit page recomputes ADR-014's worked examples 1, 4–9 with the mockup's own functions; all match.
> - **Cash due under 10 millimes** (`reste8`: 5,008 due, 5,000 typed in « Autre montant », reste 0,008; there is no « 5 DT » key on 5,008, since 5 DT doesn't reach 5,010): only the upper « Compte juste » key « 0,010 », never « 0,000 ».
> - **Fixed 2 × 2 note grid** (`5 10 / 20 50`): a note's cell never moves or resizes; a note that doesn't reach the nearest amount leaves its cell empty (plain sheet, no greyed key). Note keys 229 × 59 px at 1366, 169 × 56 at 1024, in every state.
> - **« Vente non enregistrée » moves into the payment sheet**, in a fixed message slot (96 px at 1366, 116 px at 1024) that otherwise holds the hint and the « Compte juste » label, or the partial line. Body: « Le panier est gardé. Touchez à nouveau le moyen de paiement. Si cela continue, appelez le responsable. » at 18 px, not shortened (2 lines at 1366, 3 at 1024). **Every tender key keeps its exact position and size between `paiement` and `erreur`** (audit compares the rectangles: identical at both sizes).
> - **Refused typed amount drawn** (`refus`: 17,425 on 17,427): red field edge, `Payment.Cash.MultipleOf10` under the field, after « Valider ». An exact typed 17,427 shows « Rien à rendre » (`exact`). The message sits in a fixed 68 px slot: keypad and « Valider » don't move between `montant`, `exact` and `refus` (audit: identical).
> - **18 px** for the one-tap hint, the notice body (ticket and sheet) and the card hint at both sizes. The card key is two rows (« Carte » + amount, then the hint), so the hint never wraps beside a 7-digit amount (V2 wrapped it on 17,427 at 1024).
> - **Sold list** reads like the receipt (ADR-014 §8): Total, Arrondi, Espèces reçues; Total + Arrondi = cash kept. Last ticket on the empty screen: « Dernier ticket S01-T01-00000042 » / « 17,427 DT · rendu 2,570 DT · 10:41 » (two lines, so no separator dangles at 1024). `Checkout.Done.Next` reworded. Text selection colour neutral grey (`#D5DADD`), blue stays on its four surfaces.

### V2.3: the current version (2026-12-06)
> V2.1 with one change to the payment sheet, taken from V2.2: in the fixed message slot the sheet-wide line (hint, or « Espèces reçues … Reste ») sits at the **top**, under the title, and the « Compte juste » label at the **bottom**, on its keys. V2.1 bottom-aligned both, so the hint floated in blank space. The note grid stays V2.1's fixed 2 × 2; the gap between a note and its change is 12 px (was 16) so the widest change sits inside the key's content box.
> - **Measured** (audit, both sizes, both note sets, every payment state): note keys **229 × 59 at 1366, 169 × 56 at 1024**; widest change « 32,570 » at 26 px is 92 px with **3 px** to spare at 1366, at 24 px 85 px with **2 px** at 1024. Each note keeps one rectangle in every state. Tenders identical between `paiement` and `erreur`; keypad identical across `montant`, `exact`, `refus`. Overflow, clipping, targets under 48 px: 0. ADR-014 examples unchanged.
> - **Why not V2.2:** see below. Same key area, it breaks at 1024, and the empty area is the same size.
> - **Reviewer's fixes, in place (2026-12-06, no layout change):** (1) `reste8` captioned as « 5,000 tapés dans « Autre montant » » (no « 5 DT » key exists on 5,008), also in the audit row and this note; (2) the note set is a subset of 5 / 10 / 20 / 50, a new denomination is a layout change (weak point 1); (3) the cost of the smaller 20 / 50 keys is stated (Costs); (4) the ticket's after-sale line (`.actions .meta`: last ticket with « rendu », printed / printer-failure line) is **18 px at 1366**. **Written exception: 16 px at 1024**, where at 18 px the printer-offline line takes 4 lines and overflows the 76 px slot (audit caught it); at 16 px it takes 3. (5) `typed()` now derives the refusal from the rule, `refused = value % 10 !== 0 && value !== due`, with `due` = the cash still due after any partial payment, so Sprint 5 copies the rule, not a flag. Audit re-run: 0 overflow, 0 outside, 0 clipped, 0 targets under 48 px.

### V2.2: notes in one row of four (variant, lead's request, 2026-12-06; **not chosen**)
> Same as V2.1 except the payment sheet. Notes sit in **one row of four fixed columns, 5 | 10 | 20 | 50**; a note that doesn't reach the nearest amount leaves its column as plain sheet. Inside a key: the note, « rendu », the change. The message slot now puts the sheet-wide line (hint, or « Espèces reçues … Reste ») at its **top**, under the title, and the « Compte juste » label at its **bottom**, on its keys. The slot keeps its height (96 / 116 px): shrinking it when it only holds the hint would move every tender between `paiement` and `erreur`, because the keys sit below it.

| Note key | 1366 | 1024 | Widest change figure vs the key's inner width |
|---|---|---|---|
| V2 (rows collapsed) | 229 × 150 (2 keys) / 229 × 71 (4 keys) | 169 × 128 / 169 × 60 | fits |
| V2.1 (fixed 2 × 2) | 229 × 59 | 169 × 56 | fits |
| V2.2 (fixed 1 × 4) | 111 × 125 | 82 × 105 | 1366: « 32,570 » at 26 px is 90 px in 101 px · **1024: 82 px in 76 px, it doesn't fit** |

- **What breaks: 1024.** A five-figure change (« 15,070 », « 32,570 », « 45,070 ») at 24 px is 82 px of ink; the key is 82 px wide with 76 px inside. The audit doesn't flag it (the ink stays within the key's border box), but the renders show the figure touching both edges (`petit`, `erreur` at 1024). To fit it needs one of: figures at 21 px at 1024 (breaks the ≥ 24 px rule), a right column about 30 px wider at 1024 (the ticket loses 30 px), or a 2 × 2 at 1024 only.
- **Key area is the same**: 111 × 125 = 13 900 px² against V2.1's 229 × 59 = 13 500 px². V2.2 trades width for height. The empty area is also the same: two cells either way (V2.1 a 466 × 59 band, V2.2 a 230 × 125 block on the left, under « 17,420 »).
- Every note keeps one rectangle across all payment states and both note sets (audit, both widths). Tenders identical between `paiement` and `erreur`. Overflow, clipping, targets under 48 px: 0.

### Kept from G3 (not reopened)
Sky ground wash (OKLCH chroma ≤ 0.035), blue logo tile, blue avatar, blue total card, and **nothing else blue**; 3:1 edges `#5F6B75`; secondary `#404D57`; no blur; oldest-first lines with the newest highlighted at the bottom; drawer-ordered banknotes; tabular figures on figures only; the pay slot empty during payment; green / red / amber keep their meanings; motion only for the sheet rising and the new line arriving, none with reduced motion.

### The four weak points, what changed and what it measures
1. **Banknote keys: only the notes that reach the nearest payable amount.** The note set is **data** (`NOTE_SETS` in the file): default `5, 10, 20, 50` (press source, ⚠️ unconfirmed), alternative `10, 20, 50`. The data can only be a **subset of 5 / 10 / 20 / 50**: the grid has exactly those four cells. A new denomination, or a 200 DT note (its change can reach 6 figures, 199,990), is a **layout change**, not a data change. A note gets a key only if `note × 1000 ≥ nearest` (ADR-014 §4); its change is `note × 1000 − nearest`. Partial cash goes through « Autre montant ».
   - **Layout:** a **fixed 2 × 2 grid** in the drawer's order: `5 10 / 20 50` (with three notes: `· 10 / 20 50`). A note's cell never moves or resizes; a note that doesn't reach the nearest amount leaves **its cell empty** (plain sheet, no greyed key). On 17,427 the sheet shows « 20 » and « 50 » on the second row, the first row is empty; on 4,927 all four (`petit`); on 8,780 « 10 », « 20 », « 50 » (`rond`); on 1 234,567 none, with one line across the grid pointing to « Autre montant » (`grand`).
   - **Measured** (audit, both sizes, both sets, all payment states): note keys **229 × 59 px at 1366, 169 × 56 at 1024, in every state**. The largest change a note can show is 49,990, so G3's 7-digit « reste » problem is gone. Overflow 0.
   - **What it trades:** on most real totals (above 10 DT) the first row is an empty band of about 60 px between « Compte juste » and the notes. It reads as space, not as missing keys, in the renders; test it with cashiers.
2. **Sold state: the change leads.** The total card is blue in every state except the sold state: after the sale it **loses its blue** (it becomes a hairline box on the ticket sheet) and its figure steps down from 64 px to **40 px** (52 → 34 px at 1024) in secondary ink. The change is **104 px** (80 px at 1024) in ink. The card keeps its height, so the lines don't jump at commit.
   - **Measured** (ink boxes of the figures): change « 2,570 » 283 × 123 px against total « 17,427 » 136 × 47 px at 1366, **5.4 × the area**; 218 × 95 against 116 × 41 at 1024, 4.4 ×. G3 had 88 px change against a 64 px total on the saturated card. Contrast: change ink on the sold panel 15.76:1 (9.19:1 with glare); stepped-back total `#404D57` on the ticket sheet 8.12:1 (6.04:1).
   - **Why the blue goes:** the card exists to show what has to be paid. After the sale nothing is due, and a saturated block would compete with the change. Removing colour after the sale is not using blue *for* a state; the rule "never on a state" holds.
3. **What a key will do, readable at arm's length.** On every note key: the word « rendu » **18 px** secondary (`#404D57` on the key fill 8.08:1, 6.01:1 with glare), the figure **26 px semibold in ink** (24 px at 1024; 15.69:1, 9.15:1 with glare). G3 set both at 16 px secondary, the figure only bold on covering keys. « Compte juste » amounts 30 px (26 px at 1024, 21 px for 7 digits), « Carte » 22 px with its hint at **18 px at both sizes** on its own row (V2 dropped it to 16 px at 1024 and it already wrapped on 17,427 there; the two-row card key fixes that).
   - **Physical size.** Assumptions: a **15.6" 1366 × 768 panel** (0.252 mm per px) read at **70 cm**; Rubik's capitals ≈ 0.7 em. The 26 px figure has capitals ≈ 4.6 mm, about 23 arcmin; G3's 16 px ≈ 2.8 mm, about 14 arcmin. ⚠️ **Unverified, from memory:** ANSI/HFES 100 is said to put the minimum near 16 arcmin and the preferred size at 20 to 22. If that holds, the old size sat below the minimum at till distance and the new one at the preferred size; the compliance researcher or the lead should check the source before anyone quotes it.
   - The smallest text left on any till screen is **14 px**, only for the « DT » unit next to a larger figure (rule: 42 % of the figure, never under 14 px; 7-digit keys used to drop it to 8.8 px).
4. **Minor points.**
   - **Greyed « Encaisser » after a sale: replaced.** The pay slot now follows one rule: **« Encaisser » only when there is something to pay**; empty while a task is open in the column (payment, weighing, Manager approval) and on an empty cart; **« Nouveau ticket »** (neutral key, 64 px) after a sale. It brings back the quick keys for a ticket that starts with a loose item (G2 cost 4); a scan does the same without it. Double-tap distance: « Nouveau ticket » sits 52 px below the sold panel, about 69 px below where « Carte » was; a stray second tap on it only clears the after-sale view (the sale is saved; « Dernier ticket … Réimprimer » stays on the empty screen).
   - **Unknown-barcode notice: lines no longer move.** The ticket's action row is a **fixed 76 px slot**: it holds the two ticket buttons, or the after-sale line, or the unknown-barcode notice (72 px box, body at 18 px). Measured: the last line's top is at **555 px (1366) / 543 px (1024) with and without the notice**. Cost: « Remise sur le ticket » and « Annuler le ticket » are hidden while a notice shows; « OK » or the next scan brings them back. At 1024 the notice body takes two lines (code, then « Rien n'a été ajouté. »). « Vente non enregistrée » is not in this slot any more: it belongs to the payment, so it shows in the payment sheet (V2.1).
   - **A notice replacing a notice:** the newer replaces the older at once, never queued. If the older one carried an undo (« Remettre » after a removed line), that undo is lost; the cashier can still scan or tap the item again. Queuing was rejected: the cashier must see what the last scan did, now.

### Cash rounding (drawn **en attente ADR-014**; final since ADR-014's acceptance on 2026-12-07)
- **Smallest coin 10 millimes** (`COIN_STEP`, data). The ticket total stays exact; the difference is an « Arrondi » payment line.
- **« Compte juste » = two keys**, the payable amounts around what is due: 17,420 and 17,430 on 17,427. One tap commits either. **One key when the amount ends in 0** (`rond`, 8,780), **only the upper key when the cash due is under 10 millimes** (`reste8`: 0,010, never 0,000).
- **The cash kept is the nearest payable amount, the change derives from it** (ADR-014 §4): `nearest` = cash due rounded to 10 millimes, half away from zero, never 0. 17,500 on 17,427 → kept 17,430, rendu 0,070, Arrondi +0,003. **20 DT on 17,427 → kept 17,430, Arrondi +0,003, Rendu 2,570** (the reference sale). 20 DT on 17,425 → kept 17,430, rendu 2,570; on 17,423 → kept 17,420, rendu 2,580.
- **A typed amount** settles the same way if it is a multiple of 10 millimes and reaches the nearest amount, or if it is exactly the due (17,427 typed → « Rien à rendre », `exact`). Anything else is refused on « Valider » with `Payment.Cash.MultipleOf10` (`refus`). A typed amount below the nearest amount stays partial (« Reste à payer », `montant`).
- **Sold state shows**, under the big change, the receipt's sum (ADR-014 §8): « Total », « Arrondi » (only when not zero), « Espèces reçues », in a quiet two-column list at 20 px. Total + Arrondi = the cash kept; Espèces reçues − cash kept = the change shown above. 17,420 on 17,427: « Rien à rendre », Arrondi -0,007.
- **Arrondi as ADR-014 §8 prints it:** money received − amount sold, **always signed** (decision N, accepted with ADR-014 on 2026-12-07): « Arrondi +0,003 » when the shop keeps 3 millimes more, « Arrondi -0,007 » when 7 less, with the ASCII hyphen. *(V2.1–V2.3 drew « 0,003 » and « −0,007 », no « + » and a Unicode minus; superseded, see the 2026-12-07 note at the top.)*
- **Card is exact, never rounded.** A mixed payment (10 DT cash + card) leaves the card the exact rest (7,427) and needs no Arrondi (`vendu-mixte`).
- **One-tap hint reworded.** « dès que le total est couvert » is false now: « 17,420 » commits below the total. Since only notes that reach the nearest amount are shown, every one-tap key on the sheet records the sale. **« Un appui enregistre la vente, sauf « Autre montant ». »** (`Payment.OneTapHint`; kept by the lead, ADR-014 is aligned to it).

### Rules this mockup sets for later screens (proposed, also in `UI-UX Principles.md`)
- **One green per screen:** the action that moves the sale forward (« Encaisser », or inside a task: « Valider », « Ajouter au ticket »). While a task is open, the pay slot is empty, so there is never a second green.
- **One notice slot per panel**, fixed height: a notice replaces what was there, it never pushes content; a newer notice replaces an older one (an undo it carried is lost). A payment error shows in the payment sheet, a scan error in the ticket.
- **Tender and task keys say what they will do** at ≥ 18 px for words and ≥ 24 px for figures, figures in ink. Scope: tender keys, « Compte juste », notes, « Carte », task buttons (« Valider », « Ajouter au ticket »). Quick keys (16 px names at 1024, 16 px prices) and ticket buttons (`.btn`, 17 px, 16 at 1024) are outside it: they name a thing, they don't state a result.
- **Safety text** (the one-tap hint, notice bodies, the card hint) at 18 px.
- **Units « DT » / « kg »:** 42 % of their figure, never under 14 px.

### States (V2.1)
| Group | State in the page | Template state |
|---|---|---|
| Caisse | Panier vide (pay slot empty, « Dernier ticket … Réimprimer ») | Empty |
| Caisse | Prêt à encaisser | — |
| Caisse | Scan en cours (control for the notice: same ticket, no notice) | — |
| Caisse | Code-barres inconnu (notice in the fixed slot) | Error (input) |
| Caisse | Pesée : poids stable / poids instable / surcharge / délai (manual weight) | Scale stable, unstable, overload, timeout |
| Caisse | Balance non connectée (amber in the bar and the panel) | Scale offline |
| Caisse | Remise : code PIN incorrect | No permission |
| Paiement | Paiement 17,427 (two « Compte juste », 20 and 50) | — |
| Paiement | Paiement 4,927 (all four notes) · 8,780 (one « Compte juste », cell of 5 empty) | — |
| Paiement | Reste 0,008 après 5,000 tapés dans « Autre montant » (only « 0,010 »; ADR-014 example 8; partial-rest choice M5 decided 2026-12-07: it stays partial) | Partial |
| Paiement | Autre montant : 10 DT tapés (« Reste à payer 7,427 ») · Reste 7,427 après 10 DT | Partial |
| Paiement | Autre montant : 17,427 tapés (« Rien à rendre ») · 17,425 tapés, refusé (`Payment.Cash.MultipleOf10`) | Error (input) |
| Paiement | Erreur : vente non enregistrée (notice in the sheet's message slot, tenders unmoved for a retry) | Error (system) |
| Paiement | Contrôle : total à 7 chiffres (no note reaches it) | — |
| Vendu | 20 DT (rendu 2,570, Arrondi +0,003) · 17,500 (rendu 0,070, Arrondi +0,003) · compte juste 17,420 (Rien à rendre, Arrondi -0,007) · carte · 10 DT + carte. *(V2.3 draws « 0,003 » and « −0,007 »: see the 2026-12-07 note at the top.)* | Done |
| Vendu | Imprimante : plus de papier · Imprimante non connectée | Printer out of paper / offline |

- [x] Empty · [x] Error · [x] Printer out of paper / offline · [x] Scale unstable / overload / offline / timeout · [x] No permission · Loading: no spinner anywhere, the after-sale line says « envoyé à l'imprimante », never "printed" (V1.1 rule kept).
- [ ] **Offline (no server): not applicable** (MVP has no server, as V1.1).
- **Not redrawn in V2** (V1.1 layout carries over in G3's look, no new decision): scan in progress with highlight timing, search results, line touched (quantity, line discount, remove), line removed with « Remettre », scale zero, missing price, removal refused, the abandon confirmation, the typed-weight keypad. They take the same slots: right-column panels as the weighing sheet, notices in the fixed slot.

### Texts, V2.1 (new or changed; everything else as V1.1 and `Directions.md` round 1)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Payment.OneTapHint | Un appui enregistre la vente, sauf « Autre montant ». | One tap saves the sale, except "Other amount". | **changed** (was « … dès que le total est couvert. ») |
| Payment.Exact | Compte juste | Exact amount | no (now the label above the two keys) |
| Payment.Exact.A11y | Compte juste, {0} DT | Exact amount, {0} DT | yes (spoken name of each key; comma added in V2.1) |
| Payment.Cash.MultipleOf10 | Montant en espèces : un multiple de 10 millimes, ou le montant exact dû. | Cash amount: a multiple of 10 millimes, or the exact amount due. | yes (§2); approved 2026-12-06, final 2026-12-07 (ADR-014 accepted) |
| Payment.Typed.NoChange | Rien à rendre | No change to give | no (reuses Payment.Done.NoChange's text) |
| Checkout.Done.Next | Scannez l'article suivant ou touchez « Nouveau ticket ». | Scan the next item or tap "New ticket". | **changed in V2.1** |
| Checkout.LastTicket | Dernier ticket {0} (line 2) {1} DT · rendu {2} DT · {3} | Last ticket {0} (line 2) {1} DT · change {2} DT · {3} | **changed in V2.1** (adds the change; « rendu » part only for a cash sale with change) |
| Payment.Banknote.A11y | {0} DT, rendu {1} DT (« 20 DT, rendu 2,570 DT ») | {0} DT, change {1} DT | **changed** (no « reste » any more) |
| Payment.Key.Remaining | reste | left | **dropped** (no partial note key) |
| Payment.NoBanknote | Aucun billet ne couvre ce montant. Pour plusieurs billets, touchez « Autre montant ». | No banknote covers this amount. For several banknotes, tap "Other amount". | yes |
| Payment.Partial.Received | Espèces reçues {0} DT | Cash received {0} DT | yes |
| Payment.Partial.Left | Reste | Left | yes |
| Payment.Done.Mixed | Payé en espèces et par carte | Paid in cash and by card | yes |
| Payment.Done.NoChange | Rien à rendre | No change to give | **changed** (was « Pas de rendu. ») |
| Payment.Done.Rounding | Arrondi | Rounding | yes (same word as the receipt, RCPT-031); final 2026-12-07 (ADR-014 accepted); its amount always signed, « +0,003 » / « -0,007 » (decision N) |
| Checkout.Done.PaidByCard | Payé par carte · Total {0} DT | | **superseded** by Payment.Done.Card + the « Carte » row (Sale finalisation's proposed text) |
| Checkout.NewTicket | Nouveau ticket | New ticket | yes |
| Checkout.Scan.Unknown.Title | Code-barres inconnu | Unknown barcode | **changed** (the code moves to the body) |
| Checkout.Scan.Unknown.Body | {0} · Rien n'a été ajouté. | {0} · Nothing was added. | **changed** (the search advice is the button's job) |
| Payment.SaveFailed.Title | Vente non enregistrée | Sale not saved | yes |
| Payment.SaveFailed.Body | Le panier est gardé. Touchez à nouveau le moyen de paiement. Si cela continue, appelez le responsable. | The cart is kept. Tap the payment method again. If it keeps happening, call the manager. | yes (last sentence added in V2.1) |
| Checkout.Done.PrintFailed.Offline | Impression impossible : imprimante non connectée | Can't print: printer not connected | yes (key named in V2.1) |
| Checkout.Done.PrintFailedBody.Offline | La vente est bien enregistrée. Vérifiez le câble et l'alimentation, puis réimprimez. | The sale is saved. Check the cable and power, then reprint. | yes |
| Checkout.Weigh.Amount | Montant {0} DT | Amount {0} DT | yes |

### Decisions for the product owner (V2.1)
1. **Only the notes that reach the nearest payable amount, in a fixed 2 × 2 drawer grid** (`5 10 / 20 50`, an empty cell where a note doesn't reach). Recommendation: **yes**. A key that can't finish the sale was a mis-tap waiting to happen, and each note always sits in the same cell. The press-sourced set (5, 10, 20, 50) is ⚠️ until the compliance researcher confirms it; it is one line of data either way.
2. **The total card goes neutral after the sale.** Recommendation: **yes**. It is the only way the change wins without shrinking it, and the card's job ends when nothing is due.
3. **« Nouveau ticket » in the pay slot after a sale** (instead of a greyed « Encaisser » or an empty slot). Recommendation: **yes**. It brings back the quick keys for a ticket that starts with a loose item; with an empty slot, the only way back to them is to scan something.
4. **One fixed notice slot per panel** (ticket buttons hidden while a scan notice shows; the payment error in the payment sheet's message slot). Recommendation: **yes**. The cashier's place in the lines and her finger's place on the tenders matter more than two buttons that are one « OK » away.
5. **« Arrondi » as ADR-014 §8 prints it** (money received − amount sold: « 0,003 », « −0,007 »), and the sold list in the receipt's order (Total, Arrondi, Espèces reçues). Recommendation: **yes**: the screen and the paper then read the same. *(2026-12-07: ADR-014 §8 as accepted, with decision N, signs it: « +0,003 », « -0,007 ». Same reason, so the screen follows.)*
6. **One-tap hint wording** (above). Recommendation: **« Un appui enregistre la vente, sauf « Autre montant ». »**
7. **One green per screen** (task « Valider » / « Ajouter au ticket » green, pay slot empty during tasks). Recommendation: **yes**; it is how V1.1's "green = main action only" survives a screen with tasks.

### Costs, stated
- **The 20 and 50 DT keys shrank.** On tickets above 10 DT (most tickets) they went from 229 × 150 px (V2, rows collapsed) to **229 × 59** (V2.3), with about **110 px of the sheet left blank** (the empty 5 / 10 row and the slot's spare space). Still above the 48 px floor. That is the price of a note never moving; test with cashiers whether the smaller keys or the blank read worse than a moving note.
- The payment sheet's message slot is 96 px (116 at 1024) even when it only holds the one-line hint: that is the price of tenders that never move when the error shows.
- In the error state the « Compte juste » label gives its place to the notice; the two amount keys stand alone for that moment.
- « Nouveau ticket » is a live control where the pay button lives; a sloppy double tap on « Carte » can't reach it (≈ 69 px away), but a habit of tapping that slot "to pay" could clear the change before it's read. Watch it in the test.
- Brand-blue rule bent? No. Blue stays on the four agreed surfaces; V2 removes the card's blue after the sale.

## Purpose and user story
- **User / role:** Cashier (and the owner when he is at the till; a logged-in Manager is never prompted, USER-020).
- **Story:** As a cashier with a queue, I want to scan, weigh and tap items and take payment in a few touches on a screen that fits, so that customers don't wait and I don't make mistakes.
- **Requirements / BR:** MVP Scope, "In scope (MVP)" (Checkout, Weighed items, Discount, Payment); USER-016, USER-020, USER-021, USER-026, USER-027, USER-050, USER-052; matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `ManualWeight`, `Reprint`; BR-006, BR-008, BR-014 (cash settled to 10 millimes); ADR-005 (negative stock warns); ADR-008 §3; ADR-014 (accepted 2026-12-07); Sale finalisation ("Diagram", the weighing branch; "Design points fixed here", weighing; "Failure cases"; open point 4 « last ticket »).

## Layout (one pattern for every state)
- **Status bar** (56 px): user and role, « Changer d'utilisateur » (one tap, USER-016), device problems only, day and time, « Menu » (Manager-only entries are not shown to a Cashier, USER-026).
- **Left, the ticket:** « Ticket en cours » with « Remise sur le ticket » and « Annuler le ticket » at the top, away from the pay button. Lines of 64 px: name, detail (« 2 × 1,350 DT », « 0,785 kg × 4,900 DT/kg », « Étiquette balance »), amount. Touching a line opens its actions in place: − / quantity / +, « Remise sur la ligne », « Supprimer la ligne ».
- **Right, the task column:** by default the search field and 12 **quick keys** (3 × 4, same neutral style for every key; a small scale icon marks items sold by weight). Weighing, search and the Manager approval open **in this column**, never as a modal, so the ticket stays visible.
- **Bottom:** the total (50 px figures, readable from the customer's side) and **« Encaisser »**.
- **Touch targets:** every control at least 48 px (V1.1: bar buttons 44 → 48, search clear button 40 → 48).

**Colour, one rule per meaning (V1.1):**
- **Green:** the main action, « Encaisser », only.
- **Red:** what the cashier asked for did not happen (unknown barcode, article refused, wrong PIN, removal refused).
- **Amber:** a device needs attention (printer out of paper, printer not connected, scale not connected, overload, no stable weight). The sale itself is safe. Both printer states stop printing, so they share amber.
- **Neutral:** everything else, **destructive actions included**. « Supprimer la ligne » (red in V1) and « Annuler le ticket » are both neutral; they are protected by placement, undo (« Remettre ») and a confirmation (abandon, not drawn), not by colour.

**Motion:** a newly scanned line arrives with a short background fade and stays marked until the next scan; static under `prefers-reduced-motion`. **No spinner for printing** (V1.1): the till usually can't know when a ticket is printed (below).

**Sound (to specify, not in a static mockup):** a short, distinct **error sound** for an unknown barcode, a refused article and a scale label not recognised; the cashier looks at the goods, not the screen. The beep on a good scan is the scanner's own. No sound for warnings (negative stock).

## Printer status: what the till can know
- Through the Windows spooler, a USB printer usually reports **nothing** (Hardware note, design consequence 3). The default after-sale state is therefore « **Ticket envoyé à l'imprimante** » + « Réimprimer », with no spinner and no "printed" claim.
- « Imprimante : plus de papier » and « Imprimante non connectée » are drawn **only for connections that report status** (network TCP 9100, serial, Epson virtual COM port, direct `usbprint` I/O). Which ones work is the Sprint 2 spike's answer.

## Flows
1. **Main path, scan → pay in ≤ 3 interactions, if Payment commits in one tap:** scan the items (1) → « Encaisser » (2) → one tender on the Payment screen (3). Sale finalisation ("One-tap tenders and mis-taps (decision 4)", "The rule") now has no separate confirm for a one-tap tender (decision 4), so the main path is 3. **Payment brief:** a one-tap tender (« Compte juste », « 20 DT », « Carte ») commits without a separate confirm; a typed amount keeps « Valider ». Scanner path: the wedge burst works whatever has focus (ADR-008 §4).
2. **Weighed item without a barcode:** quick key (1) → reading appears; when stable, « Ajouter au ticket » (2). **Decision 1 (2026-12-05): one tap**, no automatic add on a stable weight.
3. **No stable weight** (Sale finalisation, "Diagram", the weighing loop: no stable weight after the timeout, or scale offline): unstable reading (« Ajouter » disabled) → after a **timeout** (10 s, assumption) or when the scale is offline, « Saisir le poids à la main » appears, « Code du responsable requis. » (Sprint 1 rule, USER-027). The typed-weight keypad itself is not drawn.
4. **Scale label:** scanned like any barcode; the line shows « Étiquette balance ».
5. **Unknown barcode:** nothing added, red notice with the code, error sound; « Chercher par nom » opens the search; the next scan clears the notice.
6. **Remove a line:** touch the line → « Supprimer la ligne ». No PIN, no confirmation; a neutral notice « Ligne supprimée : … » says it is recorded. **« Remettre » only for a unit line without a discount** (a normal `Sale` re-add; both audit entries stay). A weighed line needs a new stable reading (ADR-008 §3) and a discounted line needed the Manager, so their notice has no « Remettre ».
7. **Ticket discount by a Cashier:** « Remise sur le ticket » → amount (keypad, not drawn) → « Autorisation du responsable » in the right column with the effect, the Manager's name (no list when there is one Manager, USER-021) and the PIN keypad. « Encaisser » is disabled while the approval is open.
8. **After payment:** the change due stays large (« Rendu 2,570 DT », ADR-014: 17,430 kept on 20 DT; V1.1 showed 2,573) with « Ticket envoyé à l'imprimante » and « Réimprimer », until the next scan starts a new ticket.

## States (each one shown in the mockup)
| State in the page | Template state |
|---|---|
| Panier vide (with « Dernier ticket … Réimprimer ») | Empty |
| Scan en cours | — |
| Article pesé (decision 1: one tap « Ajouter au ticket ») | — |
| Code-barres inconnu | Error (input) |
| Recherche par nom | — |
| Ligne touchée : quantité, remise, suppression | — |
| Ligne supprimée (unit line, with « Remettre ») | — |
| Remise sur le ticket : code du responsable | — |
| Prêt à encaisser | — |
| Vente enregistrée, ticket envoyé à l'imprimante | Loading (no progress claimed) |
| Imprimante : plus de papier (status-reporting connection only) | Printer out of paper |
| Imprimante non connectée (status-reporting connection only) | Printer offline |
| Balance : en attente de l'article (zéro) | Scale zero (ADR-008 §1, `ICheckoutScale` row) |
| Balance : poids instable | Scale unstable |
| Balance : pas de poids stable (délai dépassé) → saisie à la main | Scale timeout |
| Balance : surcharge | Scale overload |
| Balance non connectée | Scale offline |
| Ligne pesée supprimée (no « Remettre ») | — |
| Stock négatif (« stock : −1 » in the line detail, no colour, no sound, never blocks) | Warning |
| Article refusé : prix manquant (Sale finalisation, "Failure cases", product price 0) | Error (catalogue) |
| Pas d'autorisation : code PIN incorrect | No permission |
| Erreur : suppression refusée (journal, USER-052) | Error (system) |

- [x] Empty · [x] Loading · [x] Error · [x] Printer out of paper / offline · [x] Scale zero / unstable / timeout / overload / offline · [x] No permission
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001, MVP Scope "In scope (MVP)", "Compromise: one till per shop"); the till never shows a network indicator. To revisit with the sync phase.
- **Not drawn** (same patterns): missing VAT code at add (same notice as the missing price, text below); « Étiquette non reconnue » (same notice as an unknown barcode); confirmation of « Annuler le ticket »; the discount amount keypad; the typed-weight keypad; a Manager logged in (no prompt); line discount approval; Windows touch keyboard over the search.

## Assumptions
- **Device status only when something is wrong, and only when the till can know it** (see Printer status). A keyboard-wedge scanner can't report that it is connected either.
- **Negative stock warning:** quiet text on the line only. Without opening stock it would fire on almost every scan, so **recommendation: show it only for products whose stock has been counted** (opening stock or a stock count, MVP Scope "In scope (MVP)", "Stock adjustment").
- **Manual-weight timeout: 10 seconds**, a guess to check at the visit.
- **Manual weight follows the Sprint 1 rule** (Manager override, USER-027, ADR-008 §3); final rule by the Sprint 4 kickoff (Users & Roles open question 2).
- **Quick keys:** 12 keys, set by the Manager (`ProductEdit` holds the quick-key position). Products and prices are plausible examples, not shop 01's list.
- **One Manager** (« Mounir »), so the approval shows no Manager list; cashier « Sami ». Synthetic names and data. Date: Saturday 5 December 2026.
- The last-ticket line on the empty screen answers Sale finalisation open point 4.
- Arabic is out of the MVP; no right-to-left layout yet.

## Open questions and decisions for the product owner
1. **Add a stable weight automatically?** **Décidé 2026-12-05 par le product owner : (a) un tap** « Ajouter au ticket », no automatic add. Reason kept: a reading can be stable while the customer is still adding tomatoes, and a wrong weighed line can't be put back without weighing again.
2. **« Remettre » after removing a unit line:** keep the undo? Recommendation: yes; a mis-tap on « Supprimer » otherwise means finding and rescanning the item.
3. **Confirm « Annuler le ticket »?** Recommendation: yes, an inline « Annuler les 7 lignes ? » with « Oui, annuler » / « Non »; it wipes the whole cart and is the only checkout action with no way back.
4. **Payment inline or on its own screen, and no confirm for one-tap tenders.** Confirm part **decided 2026-12-05 by the product owner: yes**, a one-tap tender (« Compte juste », a banknote, « Carte ») commits the sale with no separate confirm; a typed cash amount keeps its confirm (« Valider »). Placement (right column) still open: first draft of Payment in `05 Design/Directions/`.
5. **Quick keys count and layout:** 12 keys in a 3 × 4 grid at both sizes. Ask the owner how many loose or unbarcoded products he sells.
6. **Negative stock warning only for counted products?** Recommendation: yes (Assumptions).

## Texts (resource files)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Checkout.Bar.SwitchUser | Changer d'utilisateur | Switch user | no (USER-016) |
| Checkout.Bar.Menu | Menu | Menu | yes |
| Checkout.Bar.RoleCashier | Caissier | Cashier | yes |
| Checkout.Device.PrinterOutOfPaper | Imprimante : plus de papier | Printer: out of paper | yes |
| Checkout.Device.PrinterOffline | Imprimante non connectée | Printer not connected | yes |
| Checkout.Device.ScaleOffline | Balance non connectée | Scale not connected | yes |
| Checkout.Cart.Title | Ticket en cours | Current ticket | yes |
| Checkout.Cart.TicketDiscount | Remise sur le ticket | Ticket discount | yes |
| Checkout.Cart.Abandon | Annuler le ticket | Cancel ticket | yes |
| Checkout.Cart.Empty.Title | Scannez un article | Scan an item | yes |
| Checkout.Cart.Empty.Hint | ou touchez une touche rapide. | or tap a quick key. | yes |
| Checkout.Cart.LastTicket | Dernier ticket {0} · {1} DT · {2} | Last ticket {0} · {1} DT · {2} | yes |
| Checkout.Cart.NotPrinted | Ticket {0} non imprimé · {1} DT | Ticket {0} not printed · {1} DT | yes |
| Checkout.Reprint | Réimprimer | Reprint | no (Sale finalisation, "Diagram", the print and reprint steps after COMMIT) |
| Checkout.Line.Decrease / Increase | Diminuer / Augmenter | Decrease / Increase | yes (accessible names) |
| Checkout.Line.Discount | Remise sur la ligne | Line discount | yes |
| Checkout.Line.Remove | Supprimer la ligne | Remove line | yes |
| Checkout.Line.ScaleLabel | Étiquette balance | Scale label | yes |
| Checkout.Line.Removed | Ligne supprimée : {0} (−{1} DT) | Line removed: {0} (−{1} DT) | yes (V1.1 wording) |
| Checkout.Line.RemovedAudited | Suppression enregistrée au journal. | Removal recorded in the log. | yes |
| Checkout.Line.RemovedWeighed | Suppression enregistrée au journal. Pour la remettre, pesez à nouveau. | Removal recorded in the log. To put it back, weigh it again. | yes (V1.1) |
| Checkout.Line.Restore | Remettre | Put back | yes |
| Checkout.Line.Stock | stock : {0} | stock: {0} | yes (V1.1) |
| Checkout.Error.AuditWrite.Title | Suppression impossible | Can't remove the line | yes |
| Checkout.Error.AuditWrite.Body | Le journal n'a pas pu être enregistré. La ligne reste dans le ticket. Si cela continue, appelez le responsable. | The log couldn't be written. The line stays on the ticket. If this keeps happening, call the manager. | yes |
| Common.Retry | Réessayer | Try again | yes |
| Checkout.Scan.Unknown.Title | Code-barres inconnu : {0} | Unknown barcode: {0} | yes |
| Checkout.Scan.Unknown.Body | Rien n'a été ajouté. Cherchez l'article par son nom. | Nothing was added. Search for the item by name. | yes |
| Checkout.Scan.Unknown.Search | Chercher par nom | Search by name | yes |
| Checkout.Scan.LabelUnknown | Étiquette non reconnue | Label not recognised | no (Hardware note, consequence 5); not drawn |
| Checkout.Item.NoPrice.Title | Article sans prix : {0} | Item has no price: {0} | yes (V1.1) |
| Checkout.Item.NoVat.Title | Article sans taux de TVA : {0} | Item has no VAT rate: {0} | yes (V1.1, not drawn) |
| Checkout.Item.Incomplete.Body | Rien n'a été ajouté. Le responsable doit compléter la fiche de l'article. | Nothing was added. The manager must complete the item's record. | yes (V1.1) |
| Common.Ok | OK | OK | yes |
| Checkout.Search.Placeholder | Chercher un article (nom ou code) | Search an item (name or code) | yes |
| Checkout.Search.Clear | Effacer la recherche | Clear search | yes (accessible name) |
| Checkout.Search.Results | {0} articles. Touchez un article pour l'ajouter ; un article au poids ouvre la pesée. | {0} items. Tap one to add it; an item sold by weight opens the scale. | yes |
| Checkout.QuickKeys.Title | Touches rapides | Quick keys | yes |
| Checkout.Weigh.Prompt | {0} DT/kg · posez l'article sur la balance | {0} DT/kg · put the item on the scale | yes |
| Checkout.Weigh.Zero | En attente de l'article | Waiting for the item | yes (V1.1) |
| Checkout.Weigh.ZeroHint | Posez l'article sur le plateau de la balance. | Put the item on the scale. | yes (V1.1) |
| Checkout.Weigh.Stable | Poids stable | Stable weight | yes |
| Checkout.Weigh.Unstable | Le poids bouge… | The weight is moving… | yes |
| Checkout.Weigh.UnstableHint | Laissez l'article immobile sur le plateau. L'ajout est possible dès que le poids est stable. | Keep the item still on the scale. You can add it once the weight is stable. | yes |
| Checkout.Weigh.Timeout | Pas de poids stable après {0} secondes | No stable weight after {0} seconds | yes (V1.1) |
| Checkout.Weigh.TimeoutHint | Vérifiez que rien ne touche le plateau, ou saisissez le poids lu sur l'afficheur de la balance. | Check nothing touches the scale, or type the weight shown on the scale's display. | yes (V1.1) |
| Checkout.Weigh.Overload | Surcharge | Overload | yes |
| Checkout.Weigh.OverloadHint | Trop lourd pour la balance. Retirez une partie des articles et pesez en deux fois. | Too heavy for the scale. Remove some items and weigh in two goes. | yes |
| Checkout.Weigh.Offline | Balance non connectée | Scale not connected | yes |
| Checkout.Weigh.OfflineHint | Vérifiez le câble et l'alimentation de la balance. La pesée reprend dès qu'elle répond. | Check the scale's cable and power. Weighing resumes as soon as it answers. | yes |
| Checkout.Weigh.Add | Ajouter au ticket | Add to ticket | yes |
| Checkout.Weigh.Manual | Saisir le poids à la main | Enter the weight by hand | yes |
| Checkout.ManagerRequired | Code du responsable requis. | Manager's PIN required. | yes (V1.1 wording) |
| Common.Cancel | Annuler | Cancel | yes |
| Override.Title | Autorisation du responsable | Manager approval | no (USER-021) |
| Override.Effect.TicketDiscount | Remise de {0} DT sur le ticket | {0} DT discount on the ticket | yes (USER-021 gives « Remise 0,500 DT sur Sucre 1 kg » for a line) |
| Override.Effect.Totals | Total {0} DT → {1} DT · demandée par {2} | Total {0} DT → {1} DT · asked by {2} | yes |
| Override.Manager | Responsable : {0} | Manager: {0} | yes |
| Override.PinPlaceholder | Code PIN (4 à 6 chiffres) | PIN (4 to 6 digits) | yes |
| Override.WrongPin | Code PIN incorrect. | Wrong PIN. | no (USER-010) |
| Override.Confirm | Valider | Confirm | yes |
| Checkout.Total | Total | Total | yes |
| Checkout.Subtotal | Sous-total {0} DT · Remise sur le ticket −{1} DT | Subtotal {0} DT · Ticket discount −{1} DT | yes |
| Checkout.Lines | {0} lignes | {0} lines | yes |
| Checkout.NoItems | Aucun article | No items | yes |
| Checkout.Pay | Encaisser | Take payment | yes |
| Checkout.Done.Change | Rendu | Change | yes |
| Checkout.Done.Received | Espèces reçues {0} DT · Total {1} DT | Cash received {0} DT · Total {1} DT | **superseded** by the V2.1 sold list (Total / Arrondi / Espèces reçues rows) |
| Checkout.Done.Sent | Ticket envoyé à l'imprimante | Receipt sent to the printer | yes (V1.1, replaces « Impression du ticket… ») |
| Checkout.Done.SentBody | Ticket {0} · vente enregistrée. Rien n'est sorti ? Réimprimez. | Ticket {0} · sale saved. Nothing came out? Reprint. | yes (V1.1) |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | **changed** from Sale finalisation, "Diagram", the print-failure step after COMMIT (« Vente enregistrée. Impression impossible : (cause) »): split in a title and the line below |
| Checkout.Done.PrintFailedBody | La vente est bien enregistrée. Changez le rouleau, puis réimprimez. | The sale is saved. Change the roll, then reprint. | yes |
| Checkout.Done.Next | Scannez l'article suivant pour commencer un nouveau ticket. | Scan the next item to start a new ticket. | **changed in V2.1** (see the V2.1 texts table) |

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: 10 walkthrough states for the shop 01 visit + 7 device, error and permission states, at 1366×768 and 1024×768 | — |
| V2.3 | 2026-12-06 | Current. V2.1's fixed 2 × 2 note grid with V2.2's message slot (hint at its top, « Compte juste » at its bottom); note-to-change gap 16 → 12 px. Note keys 229 × 59 / 169 × 56; widest change fits with 3 / 2 px to spare. Audit adds the change figure's fit. | Lead (chose option (a)) |
| V2.2 | 2026-12-06 | **Not chosen.** Variant of the payment sheet only: notes in one row of four fixed columns (5 · 10 · 20 · 50), key stacked (note, « rendu », change); message slot with the hint at its top and « Compte juste » at its bottom. Fits at 1366 (keys 111 × 125), breaks at 1024 (« 32,570 » at 24 px is 82 px in a 76 px key). Audit adds each note's rectangle across states and the change figure's fit. | Lead (look at V2.1-paiement) |
| V2.1 | 2026-12-06 | Reviewer's pass, new file (V2 kept). Settlement on the nearest payable amount (ADR-014 §2–§4): cash kept rounded half away from zero, change derived from it (20 DT on 17,425 → 2,570); only the upper « Compte juste » key under 10 millimes (`reste8`). Fixed 2 × 2 note grid, empty cells for notes that don't reach the amount. « Vente non enregistrée » in the payment sheet's fixed message slot, with « Si cela continue, appelez le responsable. »; tenders identical in position with and without it. Refused typed amount (`refus`) and exact typed amount (`exact`). Hint, notice bodies and card hint 18 px; two-row card key. Sold list Total / Arrondi / Espèces reçues (§8). Last-ticket line with the change; `Checkout.Done.Next` reworded; neutral text selection. Audit: ADR-014 examples recomputed, tender positions compared. 27 states. | Reviewer, via the lead |
| V2 | 2026-12-06 | Checkout **and Payment** redrawn in direction G3 (product owner's choice), 24 states. Weak points fixed: covering banknotes only, set as data (5/10/20/50, press ⚠️), two-column drawer grid; change leads after the sale (total card neutral, 40 px vs change 104 px); key consequences 18 px word / 26 px ink figure; pay slot rule (« Encaisser » only when something is due, « Nouveau ticket » after a sale); fixed 72 px notice slot (lines measured at the same y with and without a notice). Cash rounding en attente ADR-014: two « Compte juste » keys, change rounded to 10 millimes, « Arrondi » in the sold state. New states: small ticket, round total, typed amount, partial, save failed, card, mixed, printer offline, weighing set and PIN in G3. In-page audit (`#audit`). | Lead (G3 critique, cash-rounding review), product owner (G3, 2026-12-06) |
| V1.1 | 2026-12-05 | Default after-sale « Ticket envoyé à l'imprimante » (no spinner); printer states only for status-reporting connections. « Remettre » only for unit lines without discount; weighed removal state. Scale zero and timeout → manual weight. Weighing state marked pending decision 1. « ≤ 3 » caption and Payment brief. Negative stock and missing-price states. Error sound. Copy: « Ligne supprimée : … », « Code du responsable requis. », « sam. 5 déc. ». Targets ≥ 48 px. One colour rule per meaning; destructive actions neutral; panel close « × » removed (« Annuler » kept). | Reviewer, via the lead |
