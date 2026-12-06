---
type: mockup
screen: Checkout
version: V2
status: to validate
validated: 
---
# Mockup: Checkout (and Payment)

> Files next to this note: `Checkout V1.html`, `Checkout V1.1.html`, `Checkout V2.html` (current, direction G3, Checkout **and** Payment), kept side by side, **never overwritten**. Renders of V2: `png/V2-<state>.png` (1366×768, every state) and `png/V2-<state>-1024.png` (six key states at 1024×768; every state was rendered and checked at 1024).
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill.
> Open it in a browser. The strip at the top (outside the till) picks the state and the screen size, with a one-line French caption for the shop owner; arrow keys step through the states. `#state=pret&w=1024&clean` opens one state without the strip, at its real pixel size.
> A **validated** mockup is the source of truth for Sprint 5.

## V2: Checkout and Payment in direction G3 (2026-12-06)
> The product owner chose **G3** on 2026-12-06 (`05 Design/Directions/Direction G3.html`, `Directions.md` G3 section). V2 redraws Checkout and Payment in G3 as **the reference every later screen follows**, fixes the four weak points of the lead's G3 critique, and adds **cash rounding** (ADR-014, being written as proposed). Sections after this one describe V1.1; where they disagree with V2, V2 is the proposal.
> **Open it:** the strip picks the state (grouped Caisse / Paiement / Vendu), the banknote set (« 5 · 10 · 20 · 50 » or « 10 · 20 · 50 ») and the screen size. `#state=paiement&w=1024&clean` opens one state at real size; `&notes=3` switches to the 3-note set. `#audit` opens a review-only page that renders **every state at both sizes and both note sets** (58 renders) and measures them in the page with Rubik loaded: overflow, elements outside their panel, key or button, clipped text, targets under 48 px, smallest text, newest line visible, key and figure sizes, plus a contrast table with the glare model.
> Built with the `impeccable` skill. Brief: the lead, 2026-12-06 (G3 batch 1), plus the cash-rounding review update the same day.

### Kept from G3 (not reopened)
Sky ground wash (OKLCH chroma ≤ 0.035), blue logo tile, blue avatar, blue total card, and **nothing else blue**; 3:1 edges `#5F6B75`; secondary `#404D57`; no blur; oldest-first lines with the newest highlighted at the bottom; drawer-ordered banknotes; tabular figures on figures only; the pay slot empty during payment; green / red / amber keep their meanings; motion only for the sheet rising and the new line arriving, none with reduced motion.

### The four weak points, what changed and what it measures
1. **Banknote keys: only the notes that cover what is still due.** The note set is **data** (`NOTE_SETS` in the file): default `5, 10, 20, 50` (press source, ⚠️ unconfirmed), alternative `10, 20, 50`. A note gets a key only if it covers what is still due (from the lower « Compte juste » amount up); partial cash goes through « Autre montant ».
   - **Layout:** two columns, filled from the end in the drawer's order: `5 10 / 20 50` (with three notes: `· 10 / 20 50`). So **20 and 50 always share the last row and each note keeps its column**; a row with no key is not drawn, so no empty slot sits in the sheet. On 17,427 the sheet shows « 20 » and « 50 »; on 4,927 all four (`petit`); on 8,780 « 10 », « 20 », « 50 » (`rond`); on 1 234,567 none, with one line pointing to « Autre montant » (`grand`).
   - **Measured** (audit): note keys 229 × 150 px (two keys) / 229 × 71 (four keys) at 1366; 169 × 128 / 169 × 60 at 1024. The largest change a covering note can show is 49,990, so G3's 7-digit « reste » problem is gone and the 1024 fold is no longer a special case. Overflow 0 at both sizes and both sets.
   - **What it trades:** a note's row can move up when the small notes don't cover (17,427: one row; 4,927: two rows). Its column never changes. G3's 2 × 2 at 1024 already moved notes between rows.
2. **Sold state: the change leads.** After the sale the total card **loses its blue** (it becomes a hairline box on the ticket sheet) and its figure steps down from 64 px to **40 px** (52 → 34 px at 1024) in secondary ink. The change is **104 px** (80 px at 1024) in ink. The card keeps its height, so the lines don't jump at commit.
   - **Measured** (ink boxes of the figures): change « 2,570 » 283 × 123 px against total « 17,427 » 136 × 47 px at 1366, **5.4 × the area**; 218 × 95 against 116 × 41 at 1024, 4.4 ×. G3 had 88 px change against a 64 px total on the saturated card. Contrast: change ink on the sold panel 15.76:1 (9.19:1 with glare); stepped-back total `#404D57` on the ticket sheet 8.12:1 (6.04:1).
   - **Why the blue goes:** the card exists to show what has to be paid. After the sale nothing is due, and a saturated block would compete with the change. Removing colour after the sale is not using blue *for* a state; the rule "never on a state" holds.
3. **What a key will do, readable at arm's length.** On every note key: the word « rendu » **18 px** secondary (`#404D57` on the key fill 8.08:1, 6.01:1 with glare), the figure **26 px semibold in ink** (24 px at 1024; 15.69:1, 9.15:1 with glare). G3 set both at 16 px secondary, the figure only bold on covering keys. « Compte juste » amounts 30 px (26 px at 1024, 21 px for 7 digits), « Carte » 22 px with its hint at 18 px (16 px at 1024, where it must fit 2 lines next to a 7-digit amount).
   - **Physical size** (15.6" 1366 × 768 panel, 0.252 mm per px; Rubik's capitals ≈ 0.7 em): the 26 px figure has capitals ≈ 4.6 mm, about **23 arcmin at 70 cm**; G3's 16 px ≈ 2.8 mm, about 14 arcmin. Ergonomic guidance for screen reading, from memory (ANSI/HFES 100, to verify), puts the minimum near 16 arcmin and the preferred size at 20 to 22. So the old size sat below the minimum at till distance and the new one sits at the preferred size.
   - The smallest text left on any till screen is **14 px**, only for the « DT » unit next to a larger figure (rule: 42 % of the figure, never under 14 px; 7-digit keys used to drop it to 8.8 px).
4. **Minor points.**
   - **Greyed « Encaisser » after a sale: replaced.** The pay slot now follows one rule: **« Encaisser » only when there is something to pay**; empty while a task is open in the column (payment, weighing, Manager approval) and on an empty cart; **« Nouveau ticket »** (neutral key, 64 px) after a sale. It brings back the quick keys for a ticket that starts with a loose item (G2 cost 4); a scan does the same without it. Double-tap distance: « Nouveau ticket » sits 52 px below the sold panel, about 69 px below where « Carte » was; a stray second tap on it only clears the after-sale view (the sale is saved; « Dernier ticket … Réimprimer » stays on the empty screen).
   - **Unknown-barcode notice: lines no longer move.** The ticket's action row is now a **fixed 72 px slot**: it holds the two ticket buttons, or the after-sale line, or **any error notice** (unknown barcode, sale not saved). Measured: the last line's top is at **551 px (1366) / 539 px (1024) with and without the notice**. Cost: « Remise sur le ticket » and « Annuler le ticket » are hidden while a notice shows; « OK » or the next scan brings them back. At 1024 the notice body takes two lines (code, then « Rien n'a été ajouté. ») inside the same 68 px box.

### Cash rounding (all of it **en attente ADR-014**)
- **Smallest coin 10 millimes** (`COIN_STEP`, data). The ticket total stays exact; the difference is an « Arrondi » payment line.
- **« Compte juste » = two keys**, the payable amounts around what is due: 17,420 and 17,430 on 17,427. One tap commits either. **One key when the amount ends in 0** (`rond`, 8,780).
- **Change is rounded to the nearest 10 millimes**: 17,500 on 17,427 → change 0,070, Arrondi +0,003. **20 DT on 17,427 → cash kept 17,430, Arrondi +0,003, Rendu 2,570** (the reference sale; « Rendu 2,573 » is no longer possible). A half (a 5-millime remainder) rounds up for the customer in the mockup: BR-008's half away from zero. ADR-014 decides.
- **Sold state shows**, under the big change: « Espèces reçues », « Total », « Arrondi » (only when not zero), in a quiet two-column list at 20 px. 17,420 on 17,427: « Rien à rendre », Arrondi −0,007.
- **Sign shown from the shop's side:** + when the customer paid a few millimes more, − when less. Whether the stored payment line carries this sign or the opposite is ADR-014's call; the screen can keep this reading either way.
- **Card is exact, never rounded.** A mixed payment (10 DT cash + card) leaves the card the exact rest (7,427) and needs no Arrondi (`vendu-mixte`).
- **One-tap hint reworded.** « dès que le total est couvert » is false now: « 17,420 » commits below the total. Since only covering notes are shown, every one-tap key on the sheet records the sale. **Proposal: « Un appui enregistre la vente, sauf « Autre montant ». »** (`Payment.OneTapHint`).

### Rules this mockup sets for later screens (proposed, also in `UI-UX Principles.md`)
- **One green per screen:** the action that moves the sale forward (« Encaisser », or inside a task: « Valider », « Ajouter au ticket »). While a task is open, the pay slot is empty, so there is never a second green.
- **One notice slot per panel**, fixed height: a notice replaces what was there, it never pushes content.
- **A key says what it will do** at ≥ 18 px for words and ≥ 24 px for figures, figures in ink.
- **Units « DT » / « kg »:** 42 % of their figure, never under 14 px.

### States (V2)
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
| Paiement | Paiement 4,927 (all four notes) · 8,780 (one « Compte juste ») | — |
| Paiement | Autre montant : 10 DT tapés (« Reste à payer 7,427 ») · Reste 7,427 après 10 DT | Partial |
| Paiement | Erreur : vente non enregistrée (cart kept, tenders live for a retry) | Error (system) |
| Paiement | Contrôle : total à 7 chiffres (no covering note) | — |
| Vendu | 20 DT (rendu 2,570, Arrondi +0,003) · 17,500 (rendu 0,070, +0,003) · compte juste 17,420 (Rien à rendre, −0,007) · carte · 10 DT + carte | Done |
| Vendu | Imprimante : plus de papier · Imprimante non connectée | Printer out of paper / offline |

- [x] Empty · [x] Error · [x] Printer out of paper / offline · [x] Scale unstable / overload / offline / timeout · [x] No permission · Loading: no spinner anywhere, the after-sale line says « envoyé à l'imprimante », never "printed" (V1.1 rule kept).
- [ ] **Offline (no server): not applicable** (MVP has no server, as V1.1).
- **Not redrawn in V2** (V1.1 layout carries over in G3's look, no new decision): scan in progress with highlight timing, search results, line touched (quantity, line discount, remove), line removed with « Remettre », scale zero, missing price, removal refused, the abandon confirmation, the typed-weight keypad. They take the same slots: right-column panels as the weighing sheet, notices in the fixed slot.

### Texts, V2 (new or changed; everything else as V1.1 and `Directions.md` round 1)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Payment.OneTapHint | Un appui enregistre la vente, sauf « Autre montant ». | One tap saves the sale, except "Other amount". | **changed** (was « … dès que le total est couvert. ») |
| Payment.Exact | Compte juste | Exact amount | no (now the label above the two keys) |
| Payment.Exact.A11y | Compte juste {0} DT | Exact amount {0} DT | yes (spoken name of each key) |
| Payment.Banknote.A11y | {0} DT, rendu {1} DT (« 20 DT, rendu 2,570 DT ») | {0} DT, change {1} DT | **changed** (no « reste » any more) |
| Payment.Key.Remaining | reste | left | **dropped** (no partial note key) |
| Payment.NoBanknote | Aucun billet ne couvre ce montant. Pour plusieurs billets, touchez « Autre montant ». | No banknote covers this amount. For several banknotes, tap "Other amount". | yes |
| Payment.Partial.Received | Espèces reçues {0} DT | Cash received {0} DT | yes |
| Payment.Partial.Left | Reste | Left | yes |
| Payment.Done.Mixed | Payé en espèces et par carte | Paid in cash and by card | yes |
| Payment.Done.NoChange | Rien à rendre | No change to give | **changed** (was « Pas de rendu. ») |
| Payment.Done.Rounding | Arrondi | Rounding | yes, **en attente ADR-014** (same word as the receipt, RCPT-031) |
| Checkout.Done.PaidByCard | Payé par carte · Total {0} DT | | **superseded** by Payment.Done.Card + the « Carte » row (Sale finalisation's proposed text) |
| Checkout.NewTicket | Nouveau ticket | New ticket | yes |
| Checkout.Scan.Unknown.Title | Code-barres inconnu | Unknown barcode | **changed** (the code moves to the body) |
| Checkout.Scan.Unknown.Body | {0} · Rien n'a été ajouté. | {0} · Nothing was added. | **changed** (the search advice is the button's job) |
| Payment.SaveFailed.Title | Vente non enregistrée | Sale not saved | yes |
| Payment.SaveFailed.Body | Le panier est gardé. Touchez à nouveau le moyen de paiement. | The cart is kept. Tap the payment method again. | yes |
| Checkout.Done.PrintFailed (cause « imprimante non connectée ») | Impression impossible : imprimante non connectée | Can't print: printer not connected | yes |
| Checkout.Done.PrintFailedBody.Offline | La vente est bien enregistrée. Vérifiez le câble et l'alimentation, puis réimprimez. | The sale is saved. Check the cable and power, then reprint. | yes |
| Checkout.Weigh.Amount | Montant {0} DT | Amount {0} DT | yes |

### Decisions for the product owner (V2)
1. **Covering notes only, in a two-column drawer grid** (`5 10 / 20 50`, rows without a key not drawn). Recommendation: **yes**. A key that can't finish the sale was a mis-tap waiting to happen, and the column of each note never moves. The press-sourced set (5, 10, 20, 50) is ⚠️ until the compliance researcher confirms it; it is one line of data either way.
2. **The total card goes neutral after the sale.** Recommendation: **yes**. It is the only way the change wins without shrinking it, and the card's job ends when nothing is due.
3. **« Nouveau ticket » in the pay slot after a sale** (instead of a greyed « Encaisser » or an empty slot). Recommendation: **yes**. It answers the loose-item-first ticket; the alternative (an empty slot) is safer by 0 taps but leaves no way to the quick keys except scanning.
4. **One fixed notice slot in the ticket** (buttons hidden while a notice shows). Recommendation: **yes**. The cashier's place in the lines matters more than two buttons that are one « OK » away.
5. **« Arrondi » shown signed from the shop's side** (+0,003 / −0,007). Recommendation: **yes**, whatever sign ADR-014 stores.
6. **One-tap hint wording** (above). Recommendation: **« Un appui enregistre la vente, sauf « Autre montant ». »**
7. **One green per screen** (task « Valider » / « Ajouter au ticket » green, pay slot empty during tasks). Recommendation: **yes**; it is how V1.1's "green = main action only" survives a screen with tasks.

### Costs, stated
- The fixed slots and covering-only notes make the sheet change shape with the amount (one row or two). Test with cashiers whether the moving row matters; the column doesn't move.
- « Nouveau ticket » is a live control where the pay button lives; a sloppy double tap on « Carte » can't reach it (≈ 69 px away), but a habit of tapping that slot "to pay" could clear the change before it's read. Watch it in the test.
- Brand-blue rule bent? No. Blue stays on the four agreed surfaces; V2 removes the card's blue after the sale.

## Purpose and user story
- **User / role:** Cashier (and the owner when he is at the till; a logged-in Manager is never prompted, USER-020).
- **Story:** As a cashier with a queue, I want to scan, weigh and tap items and take payment in a few touches on a screen that fits, so that customers don't wait and I don't make mistakes.
- **Requirements / BR:** MVP Scope l.12–15; USER-016, USER-020, USER-021, USER-026, USER-027, USER-050, USER-052; matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `ManualWeight`, `Reprint`; BR-006, BR-008; ADR-005 (negative stock warns); ADR-008 §3; Sale finalisation (l.57–89 weighing, failure cases, open point 4 « last ticket »).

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
1. **Main path, scan → pay in ≤ 3 interactions, if Payment commits in one tap:** scan the items (1) → « Encaisser » (2) → one tender on the Payment screen (3). Sale finalisation (l.122–141) now has no separate confirm for a one-tap tender (decision 4), so the main path is 3. **Payment brief:** a one-tap tender (« Compte juste », « 20 DT », « Carte ») commits without a separate confirm; a typed amount keeps « Valider ». Scanner path: the wedge burst works whatever has focus (ADR-008 §4).
2. **Weighed item without a barcode:** quick key (1) → reading appears; when stable, « Ajouter au ticket » (2). **Decision 1 (2026-12-05): one tap**, no automatic add on a stable weight.
3. **No stable weight** (flow l.62–79): unstable reading (« Ajouter » disabled) → after a **timeout** (10 s, assumption) or when the scale is offline, « Saisir le poids à la main » appears, « Code du responsable requis. » (Sprint 1 rule, USER-027). The typed-weight keypad itself is not drawn.
4. **Scale label:** scanned like any barcode; the line shows « Étiquette balance ».
5. **Unknown barcode:** nothing added, red notice with the code, error sound; « Chercher par nom » opens the search; the next scan clears the notice.
6. **Remove a line:** touch the line → « Supprimer la ligne ». No PIN, no confirmation; a neutral notice « Ligne supprimée : … » says it is recorded. **« Remettre » only for a unit line without a discount** (a normal `Sale` re-add; both audit entries stay). A weighed line needs a new stable reading (ADR-008 §3) and a discounted line needed the Manager, so their notice has no « Remettre ».
7. **Ticket discount by a Cashier:** « Remise sur le ticket » → amount (keypad, not drawn) → « Autorisation du responsable » in the right column with the effect, the Manager's name (no list when there is one Manager, USER-021) and the PIN keypad. « Encaisser » is disabled while the approval is open.
8. **After payment:** the change due stays large (« Rendu 2,573 DT ») with « Ticket envoyé à l'imprimante » and « Réimprimer », until the next scan starts a new ticket.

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
| Balance : en attente de l'article (zéro) | Scale zero (ADR-008 l.23) |
| Balance : poids instable | Scale unstable |
| Balance : pas de poids stable (délai dépassé) → saisie à la main | Scale timeout |
| Balance : surcharge | Scale overload |
| Balance non connectée | Scale offline |
| Ligne pesée supprimée (no « Remettre ») | — |
| Stock négatif (« stock : −1 » in the line detail, no colour, no sound, never blocks) | Warning |
| Article refusé : prix manquant (Sale finalisation l.244) | Error (catalogue) |
| Pas d'autorisation : code PIN incorrect | No permission |
| Erreur : suppression refusée (journal, USER-052) | Error (system) |

- [x] Empty · [x] Loading · [x] Error · [x] Printer out of paper / offline · [x] Scale zero / unstable / timeout / overload / offline · [x] No permission
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001, MVP Scope l.26); the till never shows a network indicator. To revisit with the sync phase.
- **Not drawn** (same patterns): missing VAT code at add (same notice as the missing price, text below); « Étiquette non reconnue » (same notice as an unknown barcode); confirmation of « Annuler le ticket »; the discount amount keypad; the typed-weight keypad; a Manager logged in (no prompt); line discount approval; Windows touch keyboard over the search.

## Assumptions
- **Device status only when something is wrong, and only when the till can know it** (see Printer status). A keyboard-wedge scanner can't report that it is connected either.
- **Negative stock warning:** quiet text on the line only. Without opening stock it would fire on almost every scan, so **recommendation: show it only for products whose stock has been counted** (opening stock or a stock count, MVP Scope l.20).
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
| Checkout.Reprint | Réimprimer | Reprint | no (Sale finalisation l.166) |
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
| Checkout.Done.Received | Espèces reçues {0} DT · Total {1} DT | Cash received {0} DT · Total {1} DT | yes |
| Checkout.Done.Sent | Ticket envoyé à l'imprimante | Receipt sent to the printer | yes (V1.1, replaces « Impression du ticket… ») |
| Checkout.Done.SentBody | Ticket {0} · vente enregistrée. Rien n'est sorti ? Réimprimez. | Ticket {0} · sale saved. Nothing came out? Reprint. | yes (V1.1) |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | **changed** from Sale finalisation l.166 (« Vente enregistrée. Impression impossible : (cause) »): split in a title and the line below |
| Checkout.Done.PrintFailedBody | La vente est bien enregistrée. Changez le rouleau, puis réimprimez. | The sale is saved. Change the roll, then reprint. | yes |
| Checkout.Done.Next | Scannez l'article suivant pour commencer un nouveau ticket. | Scan the next item to start a new ticket. | yes |

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: 10 walkthrough states for the shop 01 visit + 7 device, error and permission states, at 1366×768 and 1024×768 | — |
| V2 | 2026-12-06 | Checkout **and Payment** redrawn in direction G3 (product owner's choice), 24 states. Weak points fixed: covering banknotes only, set as data (5/10/20/50, press ⚠️), two-column drawer grid; change leads after the sale (total card neutral, 40 px vs change 104 px); key consequences 18 px word / 26 px ink figure; pay slot rule (« Encaisser » only when something is due, « Nouveau ticket » after a sale); fixed 72 px notice slot (lines measured at the same y with and without a notice). Cash rounding en attente ADR-014: two « Compte juste » keys, change rounded to 10 millimes, « Arrondi » in the sold state. New states: small ticket, round total, typed amount, partial, save failed, card, mixed, printer offline, weighing set and PIN in G3. In-page audit (`#audit`). | Lead (G3 critique, cash-rounding review), product owner (G3, 2026-12-06) |
| V1.1 | 2026-12-05 | Default after-sale « Ticket envoyé à l'imprimante » (no spinner); printer states only for status-reporting connections. « Remettre » only for unit lines without discount; weighed removal state. Scale zero and timeout → manual weight. Weighing state marked pending decision 1. « ≤ 3 » caption and Payment brief. Negative stock and missing-price states. Error sound. Copy: « Ligne supprimée : … », « Code du responsable requis. », « sam. 5 déc. ». Targets ≥ 48 px. One colour rule per meaning; destructive actions neutral; panel close « × » removed (« Annuler » kept). | Reviewer, via the lead |
