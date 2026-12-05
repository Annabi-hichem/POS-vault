---
type: design-direction
screens: Checkout, Payment (first draft)
status: proposed
date: 2026-12-05
validated: 
---
# Visual directions (round 1)

> The product owner finds Checkout V1.1 right in substance but too plain. This round shows **three visual directions on the same screens, data and texts**, so he can pick one. After his pick, every screen is redone in that direction. Nothing here is validated.
> Files next to this note: `Direction A.html`, `Direction B.html`, `Direction C.html` (state strip + `#state=…&w=…&clean`, arrow keys step through the states), `Directions.html` (side-by-side comparison, plus the contrast ratios computed live), `png/` (1366×768, 7 states × 3 directions). Each file was also rendered and checked at 1024×768.
> Built with the `impeccable` and `frontend-design` skills. There is no PRODUCT.md in the vault, so the visual brief came from this round's brief, CLAUDE.md (Design) and the validated Checkout V1.1 content.

## What stays the same in all three
- The Checkout V1.1 layout, texts, 48 px targets and the « Encaisser » slot bottom right. The ticket, total and pay slot sit in the same places.
- **Colour for meaning:** green = the main action (« Encaisser », « Valider »), red = what was asked did not happen, amber = a device needs attention. In all three, green, red and amber never share a hue with the brand.
- **Payment opens in the right column** (Checkout decision 4 placement), the ticket stays visible, and its buttons are disabled while paying.

## States drawn (each direction)
| State id | Screen | What it proves |
|---|---|---|
| `pret` | Checkout, 7 lines, ticket discount | identity on the everyday screen |
| `inconnu` | Checkout, unknown barcode | red stays distinct from the brand |
| `paiement` | Payment, choose the tender | one tap commits; « Carte » set apart |
| `partiel` | Payment after « 10 DT » on 17,427 | a tender below the total only shows what remains |
| `montant` | Payment, typed 25,000 | the typed amount keeps « Valider » |
| `rendu` | After a cash sale | method named in words, change large, no control where the tenders were |
| `carte` | After a card sale | « Payé par carte » named while the customer is there |

## Direction A: « Calme raffiné » (keeps the rule)
- **Look:** limestone ground, the ticket and the keys as raised off-white sheets with soft elevation, a figue (aubergine) wordmark used only for the logo, focus and selected states. Quiet, precise, layered.
- **Font:** **IBM Plex Sans** + **IBM Plex Sans Arabic** (OFL). Real tabular figures; the Arabic was designed with the Latin, so the metrics match.
- **Palette and contrast** (WCAG 2, computed in `Directions.html`):

| Role | Hex | Contrast |
|---|---|---|
| Ground (limestone) | `#E6E3DD` | secondary text on it 5.34:1 |
| Sheet (ticket, keys) | `#FCFBF9` | ink 15.98:1, secondary 6.61:1 |
| Ticket foot | `#F3F1EC` | secondary 6.06:1 |
| Ink / secondary | `#1C1F24` / `#565B63` | |
| Brand figue | `#5A2A54` | on the ground 8.66:1 |
| Main action green | `#1D6B4C` | white on it 6.44:1 |
| Error red | `#B3261E` | on the sheet 6.32:1 |
| Warning amber | `#8C5A00` | on the sheet 5.68:1 |

- **What it costs:** the least identity. It is the refined version of what the owner already called "too plain", so he may still find it plain. Elevation (shadows) is the only "richness" and some cheap TN panels flatten it.

## Direction B: « Couleur de marque, Sidi Bou Saïd » (keeps the rule)
- **Look:** a deep Sidi Bou Saïd blue carries the frame (status bar, quick-key column, payment column). The ticket and the keys are white, like whitewashed walls. No ornaments, no tiles or mashrabiya motifs: the sense of place is the blue and white alone. Green « Encaisser » with a white rim.
- **Why blue:** of the colours with a Tunisian sense of place, only blue leaves green, red and amber free for meaning. Terracotta sits next to red and amber; olive sits next to the action green.
- **Font:** **Readex Pro** (OFL, Latin and Arabic in one family, built on Lexend's readability work). Wide, open figures that read well from the customer's side.
- **Palette and contrast:**

| Role | Hex | Contrast |
|---|---|---|
| Frame blue | `#14508F` | white on it 8.16:1 |
| Secondary text on blue | `#C9DAEE` | 5.73:1 |
| Sheet / ticket foot | `#FFFFFF` / `#F1F5F9` | ink 16.12:1, secondary 6.87:1 / 6.27:1 |
| Ink / secondary | `#0F2236` / `#4A5C70` | |
| Ticket title (blue on white) | `#14508F` | 8.16:1 |
| Main action green | `#177A4B` | white on it 5.35:1 |
| Error red | `#B42318` | on white 6.57:1 |
| Warning amber (on white) | `#8A5800` | 6.04:1 |
| Warning amber (in the blue bar) | `#FFC861` | 5.32:1 |

- **What it costs:**
  1. **Green against the blue is only 1.52:1**: without the white rim, « Encaisser » sinks into the frame. Every green control on the blue needs the rim (drawn).
  2. **A second amber** (`#FFC861`) for device warnings in the blue status bar. Dark amber fails on blue. Two tokens for one meaning, to keep in sync.
  3. A large saturated area all day. It is calmer than C, but less neutral than A. Check it on the real screen under the shop's lights.
  4. Readex Pro is wide: at 1024 the long quick-key names wrap to 3 lines unless set at 16 px (done). Whether Readex Pro has true tabular figures (`tnum`) is **not verified**. If it doesn't, the amount columns shift by a pixel or two, and IBM Plex Sans is the fallback.

## Direction C: « Expressive, marché » (**enfreint la règle couleur calme (CLAUDE.md)**)
- **Look:** an indigo night band (status bar, total band, typed-amount and change "displays"); quick keys tinted by family (boulangerie and crèmerie wheat, légumes mint, fruits pomegranate, vrac lavender, boissons sky) with a family name and an icon; a coloured chip on each ticket line; heavy Cairo type.
- **How meaning is kept apart, at a cost:** family colours are always **light tints**; meaning colours are always **solid fills** (green button, red banner with white text, amber banner). The error therefore becomes a full red banner, louder than in A and B.
- **Font:** **Cairo** (OFL, Latin and Arabic), weights up to 900. Its tabular figures are not verified.
- **Palette and contrast:**

| Role | Hex | Contrast |
|---|---|---|
| Night indigo | `#2B1D5E` | white 14.58:1; secondary `#CFC8EA` 9.10:1 |
| Ground / sheet | `#ECE9F3` / `#FFFFFF` | ink 17.59:1, secondary 8.24:1 |
| Main action green | `#15803D` | white 5.02:1 |
| Error banner | `#B42318` | white on it 6.57:1 |
| Warning banner | `#F2B233` | ink `#2E2000` 8.46:1 |
| Boulangerie tint / ink | `#F5E1AE` / `#4A3500` | 9.03:1 |
| Légumes | `#BCE5D5` / `#0B3D2C` | 8.91:1 |
| Fruits | `#F7C6D1` / `#5C0F25` | 9.00:1 |
| Vrac | `#D5D1F3` / `#29206A` | 9.44:1 |
| Boissons | `#C8E0F5` / `#0C3556` | (same method, not listed) |

- **What it costs (the reason the rule exists):**
  1. **The families take the meaning hues.** Mint sits next to the action green (only 3.66:1 apart, mostly lightness), pomegranate next to the error red (4.37:1), wheat next to the warning amber. Moving the families to "safe" hues makes them arbitrary (blue vegetables). Either the colours are intuitive and collide, or they are distinct and meaningless.
  2. **Errors must shout** (solid banners) to stay distinct from the tints. Every error is louder, all day.
  3. **Colour is not enough:** about 1 man in 12 is colour-blind, so the family name and icon must stay on every key. The colour adds no information that the name doesn't already carry.
  4. **Data and settings:** each quick key and product needs a family, set by the Manager (`ProductEdit`), with at most 5–6 families before hues run out. That means a new field and a new screen, out of the MVP.
  5. **All-day fatigue:** 12 tinted keys plus coloured chips on every line, for 10 hours a day.

## Payment, first draft (same in all three)
Applies Checkout decision 4 (decided 2026-12-05) and the Sale finalisation rules (l.122–141, l.183–208):
- **One tap commits** when the tender covers what is due: « Compte juste », a banknote key (« 5 DT », « 10 DT », « 20 DT », « 50 DT »), « Carte ». A tender that doesn't cover the total **only shows what remains** (`partiel`). The cash tenders of one ticket make one cash payment.
- **Each banknote key previews its result**: « rendu 2,573 » if it covers the total (bold), « reste 12,427 » if not. The cashier sees before tapping whether the tap will commit.
- **Fixed banknote keys** (5/10/20/50, always in the same place) rather than "smart" suggestions that move with the total: the cashier's hand learns the positions.
- **« Carte » is set apart**, alone at the bottom below a rule and a 36 px gap, never next to a cash key: a wrong-method tap now commits a sale whose only fix is a refund and a new sale (Sale finalisation l.198).
- **Typed amount keeps « Valider »** and shows the change (or what remains) before it.
- **During payment the pay slot is inert** (« À payer » / « Reste à payer » + amount, no button), so a double tap on « Encaisser » lands on nothing.
- **After the sale the right column holds information only**: « Payé en espèces » or « Payé par carte » in words, the change large, no control where the tender keys were (a double tap on « 20 DT » lands on nothing). **« Réimprimer » moves to the paid ticket's header**, on the left, with « Vente enregistrée, ticket envoyé à l'imprimante. Rien n'est sorti ? Réimprimez. » Change from V1.1, which put the after-sale screen on the left.
- Main path: scan (1) → « Encaisser » (2) → « 20 DT » (3).
- **Not drawn yet** (Payment V1 after the direction is chosen): cash rounding line when ADR-010 §8 is on; printer out of paper after commit; commit failure (« cart stays, retry »); a mixed cash + card ticket after commit; the typed keypad's input rules (dinars, then « , » and millimes).

## Recommendation: **B**, with its two costs accepted
- It gives the owner the identity he asked for (a recognisable, Tunisian till) **without breaking the calm-colour rule**. Colour carries the frame, never a category and never a meaning, so the green « Encaisser » and the red error stay the only colours that "say" something.
- Every text pair passes 4.5:1 (lowest 5.32:1). Its two costs are known and bounded: a white rim on green controls and a light amber token for the bar.
- A is the safe fallback, but it answers "too plain" with "plain, done well". C is worth seeing, and seeing it is the argument against it: the families take the meaning hues and force louder errors.
- One condition: check Readex Pro's tabular figures before Sprint 5. If they fail, keep B's colours with IBM Plex Sans.

## Captions for the shop owner (FR)
- **A, Calme raffiné :** « Une caisse claire et posée, couleur pierre calcaire. Seul le bouton « Encaisser » est en couleur ; la marque n'apparaît que sur le logo. Reposant pour une journée entière, mais discret. »
- **B, Couleur de marque :** « Le bleu de Sidi Bou Saïd encadre l'écran ; le ticket et les touches sont blancs comme un mur chaulé. La caisse a une vraie identité, et le vert « Encaisser » reste le seul bouton coloré. »
- **C, Expressive :** « Une couleur par famille de produits et un bandeau indigo pour les montants. Vivant et vite repérable, mais les couleurs des familles se rapprochent de celles des alertes. Cette version enfreint volontairement la règle « couleur calme ». »

## Texts (resource files, new for Payment)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Brand.Wordmark | Millime | Millime | yes |
| Payment.Title | Paiement | Payment | yes |
| Payment.OneTapHint | Un appui enregistre la vente dès que le total est couvert. | One tap saves the sale once the total is covered. | yes |
| Payment.Exact | Compte juste | Exact amount | yes (named in Sale finalisation) |
| Payment.Banknote | {0} DT | {0} DT | yes |
| Payment.Key.Change | rendu | change | yes |
| Payment.Key.Remaining | reste | left | yes |
| Payment.Other | Autre montant | Other amount | yes |
| Payment.Card | Carte | Card | yes (named in Sale finalisation) |
| Payment.CardHint | Après l'accord du terminal | After the terminal approves | yes |
| Payment.CashReceived | Espèces reçues | Cash received | yes |
| Payment.Due | À payer | To pay | yes |
| Payment.Remaining | Reste à payer | Left to pay | yes |
| Payment.Typed.Back | Retour | Back | yes |
| Payment.Typed.Confirm | Valider | Confirm | no (same text as Override.Confirm) |
| Payment.Cancel | Annuler | Cancel | no (Common.Cancel) |
| Payment.Done.Cash | Payé en espèces | Paid in cash | yes (Sale finalisation l.208 names the idea) |
| Payment.Done.Card | Payé par carte | Paid by card | yes (Sale finalisation l.208) |
| Payment.Done.NoChange | Pas de rendu. | No change. | yes |
| Checkout.Cart.PaidTitle | Ticket {0} | Ticket {0} | yes |
| Checkout.Cart.PaidMeta | Vente enregistrée, ticket envoyé à l'imprimante. Rien n'est sorti ? Réimprimez. | Sale saved, receipt sent to the printer. Nothing came out? Reprint. | **changed**: replaces Checkout.Done.Sent + SentBody when the result moves to the right column |
| Checkout.Done.Change, Checkout.Done.Received, Checkout.Done.Next | (V1.1) | (V1.1) | no |

## Open questions and decisions for the product owner
1. **Which direction?** A, B or C. Recommendation: **B** (above).
2. **Font** (bundled, OFL, with an Arabic sibling): Recommendation: the font of the chosen direction, but for B only if Readex Pro passes a tabular-figures check; otherwise IBM Plex Sans.
3. **Result after the sale in the right column, « Réimprimer » on the paid ticket (left)**, instead of V1.1's after-sale screen on the left? Recommendation: yes. Nothing tappable stays where the tender keys were, so a double tap on « 20 DT » can't reprint.
4. **Fixed banknote keys (5/10/20/50) vs suggestions that follow the total?** Recommendation: fixed. Hands learn positions, and each key's « rendu / reste » line already gives the arithmetic.
5. **Pay slot inert during payment** (shows « À payer », not a button)? Recommendation: yes, it absorbs a double tap on « Encaisser ».

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| Round 1 | 2026-12-05 | Three directions × 7 states (Checkout ready and unknown barcode; Payment: choose, partial, typed, cash done, card done). Payment follows decision 4 and the lead's 2026-12-05 rules (card apart, method in words, inert spot after commit, partial tenders show the remainder). | — |
