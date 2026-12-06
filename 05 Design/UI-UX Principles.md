---
status: idea
---
# UI / UX Principles

- Checkout optimized for **touch** and **keyboard/scanner** — big targets, minimal clicks
- Most common action (scan → pay) in ≤ 3 interactions
- Readable from a distance, works in bright light
- Errors recoverable without a manager when possible

- **Calm colour:** neutral surfaces; colour only for meaning (main action, error, warning); no colour-coded categories (CLAUDE.md)
- Designed for **1366×768 touch**, checked at **1024×768**; must fit the screen (interview 01's current tool doesn't)
- **Touch targets ≥ 48 px** in both directions *(proposed 2026-12-05, from the Checkout V1 review)*
- **Colour, one rule per meaning** *(proposed 2026-12-05)*: green = the main action only; red = what the user asked for did not happen; amber = a device needs attention; destructive actions stay neutral (protected by undo or confirmation)
- **No violet** *(product owner, 2026-12-06)*: no violet, purple, lavender, plum, mauve or violet-leaning indigo anywhere (accent, ground, gradient, tint); it reads as "not human"
- **Status only when the till can know it** *(proposed 2026-12-05)*: no "ready" or "printing" claim a device can't report (CLAUDE.md: motion only when it tells the truth)

### Direction G3 rules (product owner chose G3, 2026-12-06; reference: `Mockups/Checkout/Checkout V2.3.html`)
- **Brand blue on four non-interactive surfaces only** *(agreed by the product owner 2026-12-06, not yet written in CLAUDE.md)*: a light sky wash on the ground (OKLCH chroma ≤ 0.035), the logo tile, the user's avatar, the total card. Never on a control, a category or a state; green, red and amber keep their meanings. The total card is neutral only in the sold state (blue everywhere else, an empty cart included), so the change leads (Checkout V2.3).
- **Tabular figures on numbers only, never on names** *(agreed 2026-12-06)*: amounts, quantities, weights, codes, prices, clock. Rubik's `tnum` also widens « ( ) », so names keep proportional glyphs.
- **The pay slot stays empty during payment** *(agreed 2026-12-06)*: a double tap on « Encaisser » lands on nothing.
- **Pay slot rule, extended** *(proposed 2026-12-06, Checkout V2)*: « Encaisser » only when something is due; empty while a task is open in the right column (payment, weighing, Manager approval) and on an empty cart; « Nouveau ticket » (neutral) after a sale. No greyed « Encaisser ».
- **One green per screen** *(proposed 2026-12-06)*: the action that moves the sale forward (« Encaisser », or inside a task « Valider », « Ajouter au ticket »).
- **One fixed notice slot per panel** *(proposed 2026-12-06)*: an error notice replaces what sits in its slot (the ticket's action row, 76 px; the payment sheet's message slot); it never pushes lines or keys. A newer notice replaces an older one at once; an undo the older one carried is lost.
- **Tender and task keys say what they will do, at till distance** *(proposed 2026-12-06)*: words ≥ 18 px, figures ≥ 24 px in ink. Scope: tender keys (« Compte juste », notes, « Carte », « Autre montant ») and task buttons; quick keys and ticket buttons name a thing and stay at 16–17 px. Safety text (one-tap hint, notice bodies, card hint) at 18 px. Units « DT » / « kg » at 42 % of their figure, never under 14 px.
- **Show only the tenders that finish the sale** *(proposed 2026-12-06, en attente ADR-014)*: banknote keys only for notes that reach the nearest payable amount, from a data list of notes in service, each in a fixed cell of the 2 × 2 drawer grid `5 10 / 20 50` (an empty cell when it doesn't reach; a one-row 1 × 4 was tried in Checkout V2.2 and doesn't fit a five-figure change at 1024); partial cash goes through « Autre montant ».
- **Message slot in a task sheet** *(proposed 2026-12-06, Checkout V2.3)*: fixed height (the tallest thing it can hold, the error notice), the sheet-wide line at its top under the title, the label of the keys below at its bottom.
- G3 tokens: edge `#5F6B75` (3.26:1 with glare on the darkest ground), secondary `#404D57`, ink `#161E24`, green `#128357`→`#0D6E4C`, red `#B42318`, amber `#8A5800`; radius 12 (keys, buttons, card) and 16 (panels); pill only for « Encaisser »; Rubik.

## Screen inventory (proposed 2026-12-03)
> Mockups live in `05 Design/Mockups/<Screen>/` (template **Mockup**). A screen is coded only after its mockup is **validated**.

| Screen | User / role | Sprint | Mockup version | Status |
|---|---|---|---|---|
| Checkout (scan, weigh, quick keys, discount) | Cashier | 5 | V2.3 (2026-12-06, direction G3) | v2.3 to validate |
| Payment (cash with change and rounding, card recorded) | Cashier | 5 | in Checkout V2.3 (2026-12-06) | v2.3 to validate; cash rounding en attente ADR-014 |
| Receipt (printed layout) | Customer | 2 | V1.1 (2026-12-05) | v1.1 to validate |
| Product management (barcode, price, VAT, by weight, min. stock) | Manager | 3 | — | to do |
| Register open / cash in-out / close + Z report | Cashier, manager | 6 | — | to do |
| Goods receipt (purchase entry) | Manager | 7 | — | to do |
| Low-stock list ("to reorder") | Manager | 7 | — | to do |
| Login (PIN) and users | All / manager | 8 | — | to do |
| Device settings (printer, scanner, scales, label format) | Manager | 2–4 | — | to do |
| Backup and restore | Manager | 8 | — | to do |
