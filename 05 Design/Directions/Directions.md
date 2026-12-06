---
type: design-direction
screens: Checkout, Payment (first draft)
status: proposed
date: 2026-12-05
validated: 
---
# Visual directions (rounds 1 and 2)

> **G2 (2026-12-06), the reworked G the owner asked for, is in round 2 right after Direction G.**
> **Round 2 (2026-12-06) is at the end of this note**: five new directions D–H, measured fonts and colours, and one recommendation among all eight. Round 1 below is kept as written, except the palettes of A and C (no violet, 2026-12-06) and the measured Readex Pro result.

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
- **Look:** limestone ground, the ticket and the keys as raised off-white sheets with soft elevation, a caroube (carob brown) wordmark used only for the logo, focus and selected states. Quiet, precise, layered. *(2026-12-06: was figue/aubergine `#5A2A54`; replaced under the product owner's no-violet rule.)*
- **Font:** **IBM Plex Sans** + **IBM Plex Sans Arabic** (OFL). Real tabular figures; the Arabic was designed with the Latin, so the metrics match.
- **Palette and contrast** (WCAG 2, computed in `Directions.html`):

| Role | Hex | Contrast |
|---|---|---|
| Ground (limestone) | `#E6E3DD` | secondary text on it 5.34:1 |
| Sheet (ticket, keys) | `#FCFBF9` | ink 15.98:1, secondary 6.61:1 |
| Ticket foot | `#F3F1EC` | secondary 6.06:1 |
| Ink / secondary | `#1C1F24` / `#565B63` | |
| Brand caroube (was figue `#5A2A54`) | `#5B3A22` | on the ground 7.91:1 |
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
- **Look:** a charcoal night band (status bar, total band, typed-amount and change "displays"); quick keys tinted by family (boulangerie and crèmerie wheat, légumes mint, fruits pomegranate, vrac clay, boissons sky) with a family name and an icon; a coloured chip on each ticket line; heavy Cairo type. *(2026-12-06: the indigo `#2B1D5E`, the violet-tinted neutrals and the lavender « vrac » family were replaced under the no-violet rule. Clay sits even closer to the error red than lavender did, ΔE 10.9: one more instance of cost 1 below.)*
- **How meaning is kept apart, at a cost:** family colours are always **light tints**; meaning colours are always **solid fills** (green button, red banner with white text, amber banner). The error therefore becomes a full red banner, louder than in A and B.
- **Font:** **Cairo** (OFL, Latin and Arabic), weights up to 900. Its tabular figures are not verified.
- **Palette and contrast:**

| Role | Hex | Contrast |
|---|---|---|
| Night charcoal (was indigo `#2B1D5E`) | `#1F2A33` | white 14.61:1; secondary `#C9D4DC` 9.70:1 |
| Ground / sheet (were violet-tinted) | `#E9ECEE` / `#FFFFFF` | ink `#141C22` 17.23:1, secondary `#4D5963` 7.18:1 |
| Main action green | `#15803D` | white 5.02:1 |
| Error banner | `#B42318` | white on it 6.57:1 |
| Warning banner | `#F2B233` | ink `#2E2000` 8.46:1 |
| Boulangerie tint / ink | `#F5E1AE` / `#4A3500` | 9.03:1 |
| Légumes | `#BCE5D5` / `#0B3D2C` | 8.91:1 |
| Fruits | `#F7C6D1` / `#5C0F25` | 9.00:1 |
| Vrac clay (was lavender `#D5D1F3`) | `#F0D5C2` / `#4A2410` | 9.67:1 |
| Boissons | `#C8E0F5` / `#0C3556` | (same method, not listed) |

- **What it costs (the reason the rule exists):**
  1. **The families take the meaning hues.** Mint sits next to the action green (only 3.66:1 apart, mostly lightness), pomegranate next to the error red (4.37:1), wheat next to the warning amber. Moving the families to "safe" hues makes them arbitrary (blue vegetables). Either the colours are intuitive and collide, or they are distinct and meaningless.
  2. **Errors must shout** (solid banners) to stay distinct from the tints. Every error is louder, all day.
  3. **Colour is not enough:** about 1 man in 12 is colour-blind, so the family name and icon must stay on every key. The colour adds no information that the name doesn't already carry.
  4. **Data and settings:** each quick key and product needs a family, set by the Manager (`ProductEdit`), with at most 5–6 families before hues run out. That means a new field and a new screen, out of the MVP.
  5. **All-day fatigue:** 12 tinted keys plus coloured chips on every line, for 10 hours a day.

## Payment, first draft (same in all three)
Applies Checkout decision 4 (decided 2026-12-05) and the Sale finalisation rules ("Diagram", the payment steps; "One-tap tenders and mis-taps (decision 4)"):
> *2026-12-07: [[ADR-014 Cash rounding]] accepted (cash settled to 10 millimes, BR-014). The bullets below are updated to it (ADR-014 "Changes to accepted text", item 12); [[Checkout]] V2.3 (validated 2026-12-06) draws them. This first draft stays for the record of the round-1 choice.*
- **Every key commits in one tap, except « Autre montant »** *(reworded 2026-12-07; was "one tap commits when the tender covers what is due")*: a « Compte juste » key, a banknote key (« 5 DT », « 10 DT », « 20 DT », « 50 DT ») or « Carte » for the rest. This holds because only the notes that reach the nearest payable amount are shown (Checkout V2 decision 1, validated 2026-12-06). In full: a « Compte juste » key, cash that brings the cash handed over to the nearest payable amount (or the exact amount due), or « Carte » for the rest, commits. **A rewording of a product-owner decision (decision 4), same effect: approved 2026-12-07 (ADR-014 acceptance, items 14.3, 14.4).** A typed amount that stays below the nearest payable amount **only shows what remains** (`partiel`). The cash tenders of one ticket make one cash payment.
- **« Compte juste » is two keys** *(2026-12-07)*: the payable amounts around what is still due, « 17,420 » and « 17,430 » on 17,427; one key when the due ends in 0; only the upper key when the cash due is under 10 millimes. Each key's accessible name is `Payment.Exact.A11y` (« Compte juste, 17,430 DT »).
- **Each banknote key previews its result**: « rendu 2,570 » *(2026-12-07; was « rendu 2,573 »: 20 DT on 17,427 keeps 17,430)*, the change from the nearest payable amount. A note below the nearest payable amount is not shown (Checkout V2 decision 1). *(Round 1 also drew « reste 12,427 » on a note that didn't cover the total; dropped with decision 1.)* The cashier sees before tapping what the tap will give back.
- **Fixed banknote keys** (5/10/20/50, always in the same place) rather than "smart" suggestions that move with the total: the cashier's hand learns the positions.
- **« Carte » is set apart**, alone at the bottom below a rule and a 36 px gap, never next to a cash key: a wrong-method tap now commits a sale whose only fix is a refund and a new sale (Sale finalisation, "One-tap tenders and mis-taps (decision 4)", "The refund recovery is correct but heavy").
- **Typed amount keeps « Valider »** and shows the change (or what remains) before it.
- **During payment the pay slot is inert** (« À payer » / « Reste à payer » + amount, no button), so a double tap on « Encaisser » lands on nothing.
- **After the sale the right column holds information only**: « Payé en espèces » or « Payé par carte » in words, the change large, no control where the tender keys were (a double tap on « 20 DT » lands on nothing). **« Réimprimer » moves to the paid ticket's header**, on the left, with « Vente enregistrée, ticket envoyé à l'imprimante. Rien n'est sorti ? Réimprimez. » Change from V1.1, which put the after-sale screen on the left.
- Main path: scan (1) → « Encaisser » (2) → « 20 DT » (3).
- **Not drawn yet** (Payment V1 after the direction is chosen): the « Arrondi » line of ADR-014 (*2026-12-07: drawn since [[Checkout]] V2.1, signed per ADR-014 §8: « Arrondi +0,003 », « Arrondi -0,007 »; was "cash rounding line when ADR-010 §8 is on"*); printer out of paper after commit; commit failure (« cart stays, retry »); a mixed cash + card ticket after commit; the typed keypad's input rules (dinars, then « , » and millimes).

## Recommendation: **B**, with its two costs accepted
- It gives the owner the identity he asked for (a recognisable, Tunisian till) **without breaking the calm-colour rule**. Colour carries the frame, never a category and never a meaning, so the green « Encaisser » and the red error stay the only colours that "say" something.
- Every text pair passes 4.5:1 (lowest 5.32:1). Its two costs are known and bounded: a white rim on green controls and a light amber token for the bar.
- A is the safe fallback, but it answers "too plain" with "plain, done well". C is worth seeing, and seeing it is the argument against it: the families take the meaning hues and force louder errors.
- One condition: check Readex Pro's tabular figures before Sprint 5. If they fail, keep B's colours with IBM Plex Sans.
- **Update 2026-12-06 (measured in `Directions.html`):** Readex Pro has **no tabular figures** (with `tnum` on, the digits measure 26.0 / 21.7 / 25.9 / 22.0 px for 0 / 1 / 4 / 7 at 40 px). B as drawn fails the rule; B is only viable with another font (IBM Plex Sans, Noto Sans, Rubik and Alexandria pass). Round 1's recommendation is superseded by round 2's below.

## Captions for the shop owner (FR)
- **A, Calme raffiné :** « Une caisse claire et posée, couleur pierre calcaire. Seul le bouton « Encaisser » est en couleur ; la marque n'apparaît que sur le logo. Reposant pour une journée entière, mais discret. »
- **B, Couleur de marque :** « Le bleu de Sidi Bou Saïd encadre l'écran ; le ticket et les touches sont blancs comme un mur chaulé. La caisse a une vraie identité, et le vert « Encaisser » reste le seul bouton coloré. »
- **C, Expressive :** « Une couleur par famille de produits et un bandeau anthracite pour les montants. Vivant et vite repérable, mais les couleurs des familles se rapprochent de celles des alertes. Cette version enfreint volontairement la règle « couleur calme ». »

## Texts (resource files, new for Payment)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Brand.Wordmark | Millime | Millime | yes |
| Payment.Title | Paiement | Payment | yes |
| Payment.OneTapHint | Un appui enregistre la vente, sauf « Autre montant ». | One tap saves the sale, except "Other amount". | **changed 2026-12-07** (ADR-014 item 12; was « Un appui enregistre la vente dès que le total est couvert. », false with rounding: the lower « Compte juste » key commits below the total). The designer's text from Checkout V2.1, chosen there as decision 6; true only with covering-only notes (Checkout V2 decision 1). Not « … dès que le montant est réglé »: whether it is settled is what the cashier is judging. **A change to a product-owner decision's wording: approved 2026-12-07 (ADR-014 acceptance, items 14.3, 14.4).** |
| Payment.Exact | Compte juste | Exact amount | yes (named in Sale finalisation); *2026-12-07:* the label above the two « Compte juste » keys |
| Payment.Exact.A11y | Compte juste, {0} DT | Exact amount, {0} DT | *added 2026-12-07* (ADR-014 item 12): the spoken name of each of the two keys; approved with Checkout V2.3 on 2026-12-06 |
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
| Payment.Done.Cash | Payé en espèces | Paid in cash | yes (Sale finalisation, "One-tap tenders and mis-taps (decision 4)", the after-sale screen naming the method in words) |
| Payment.Done.Card | Payé par carte | Paid by card | yes (same section of Sale finalisation) |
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

---

# Round 2: five more directions, D to H (2026-12-06)

> The product owner asked for more choice and more creativity before he picks. Round 2 adds five directions that differ from A–C and from each other **in concept and layout**, not only in palette. Same French texts and data as round 1, two states each: `pret` (Checkout ready) and `paiement` (choose the tender). Nothing here is validated.
> Files: `Direction D.html` … `Direction H.html` (same strip and `#state=…&w=…&clean` convention), `png/D-pret.png` … `png/H-paiement.png` (1366×768). Every state was also rendered and checked at 1024×768. `Directions.html` now compares all eight, grouped "keeps the rule" / "breaks the rule", and computes live: contrast (plain and under a glare model), **tabular figures per font (measured)**, hue separation in OKLab, and a no-violet audit.
> Inputs applied: the product owner's **no-violet rule** (2026-12-06, also applied to A and C), and the **Fluent 2 digest** (`05 Design/References/Fluent 2 digest.md`) as inspiration: 4 px spacing ramp, secondary text and prices at 16 px or more, radii 8 (keys) / 12 (panels) / 0 (bars on the screen edge), 3 px focus stroke, borders on tiles and shadows only for overlays, 3:1 for control edges. Where a direction departs from Fluent on purpose, it says so below.
> Built with the `impeccable` skill (bolder, delight, colorize modes; critique below) and `frontend-design`.

## What every round-2 direction keeps
- 48 px targets or more; text ≥ 4.5:1 and large figures ≥ 3:1, measured; amounts in a font whose tabular figures were **measured**, not assumed; OFL font with an Arabic sibling.
- Round 1 payment rules: one tap commits when the tender covers the total (*2026-12-07: with ADR-014, every key but « Autre montant » commits; see "Payment, first draft"*); « Carte » set apart (a rule and 24 px or more of space, or its own column in H) with « Après l'accord du terminal »; banknote keys preview « rendu / reste »; the pay slot is **inert** during payment (« À payer » + amount, no button). After-sale states were not part of this round's brief, so the "method named in words" and "nothing tappable where the tenders were" rules carry over unchanged from round 1 and are not redrawn.

## Measured: tabular figures (the finding that matters most this round)
Width of 0 / 1 / 4 / 7 at 40 px with `tnum` on, in `Directions.html`:

| Font | Used by | Tabular? | Widths (px) |
|---|---|---|---|
| IBM Plex Sans | A | yes | 24.0 all |
| **Readex Pro** | B | **no** | 26.0 / 21.7 / 25.9 / 22.0 |
| Cairo | C | yes | 22.4 all |
| Changa | D, first draft | **no**, dropped | 25.9 / 19.4 / 24.0 / 19.3 |
| **Kufam** | D | yes | 24.6 all |
| El Messiri | E, words only | **no** | 23.9 / 12.6 / 22.4 / 19.1 |
| **Mada** | E, all amounts | yes | 20.5 all |
| Alexandria | F | yes | 28.0 all |
| Rubik | G | yes | 26.0 all |
| Noto Sans (+ Noto Sans Arabic) | H | yes | 22.9 all |
| Also pass: Vazirmatn, Noto Kufi Arabic, Fustat, Beiruti, Zain · also fail: Tajawal, Almarai, Reem Kufi | | | |

The method measures what the browser renders from Google Fonts. The bundled font files must be re-checked the same way when a font is chosen.

## Direction D: « Nuit » (keeps the rule)
- **Look:** a graphite till (not black: pure black mirrors the shop's tubes), one vivid colour and it is the action. **Layout change:** the total leaves the ticket foot and joins « Encaisser » in **one band across the bottom of the screen**: the eye reads « Total 17,427 », the hand is already on the button. In payment, the band's right half turns into an inert « À payer ».
- **How it reads under shop light:** no text weight under 500 (thin light strokes vanish in glare); secondary text set at **≥ 7:1**, not 4.5, so it keeps ≥ 5:1 under the glare model; keys separated by fill **and** a 1 px edge at 3.29:1 (shadows don't show on dark); one vivid fill, no glow.
- **Font:** Kufam (OFL, Latin + Arabic, weights 400–900), tabular figures measured. Changa was the first draft and failed the measurement.
- **Palette** (WCAG 2; "glare" = the same pair with 5 % of white added to both, a model of a glossy screen under tubes, not a measurement on a real screen):

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Ground / panel / key | `#121519` / `#1B1F25` / `#272D35` | | |
| Ink on panel | `#F3F5F8` | 15.15:1 | 8.91:1 |
| Secondary on panel / on key | `#B9C2CD` | 9.19:1 / 7.71:1 | 5.58:1 / 5.04:1 |
| Key edge against the ground | `#5F6976` | 3.29:1 | **2.22:1** |
| « Encaisser » (ink on vivid green) | `#03200F` on `#46E08F` | 10.12:1 | 6.01:1 |
| Error / warning on panel | `#FF8A80` / `#FFC857` | 7.25:1 / 10.75:1 | 4.49:1 / 6.46:1 |

- **For comparison under the same glare model:** A's secondary text on stone drops to 4.27:1 and B's secondary on blue to 4.41:1. D keeps all its text above 5:1. The model ignores **specular reflections** (the bright image of a tube or of the shop door on the glass), and those show most on a dark screen. D needs a test on the real screen in daylight before anyone picks it.
- **Fluent's "no brand colour on large surfaces":** respected. The large surfaces are neutral graphite; the only vivid area is the action.
- **Catalogue rows:** products #174 Digital Signage / Kiosk (high contrast, brightness-aware palette, big targets); styles #7 Dark Mode (OLED), whose own row says *not for high-brightness outdoor* and recommends neon and glow: both declined; styles #71 Modern Dark ("avoid pure #000000"), adopted.
- **Cost:** low to build (one token set). Risks: daylight glare (above); a dark till is a second theme for every future screen (Back office stays light); fingerprints show more on dark glass.
- **Caption (FR):** « Une caisse sombre, couleur graphite, où seul « Encaisser » est en vert vif. Le total et le bouton forment une bande en bas de l'écran : on lit le total, la main est déjà sur le bouton. Moins d'éblouissement le soir ; à essayer en plein jour sur le vrai écran avant de choisir. »

## Direction E: « Médina » (**enfreint la règle couleur calme (CLAUDE.md)**)
- **Look:** whitewash sheets on a sand ground, an indigo-blue bar with a **zellige frieze** (eight-point stars in terracotta, olive lozenges) and **the ticket set in a doorway arch** with a terracotta moulding. The lines carry **dot leaders** from name to amount, like a printed receipt. Keys become a two-column list. The motif stays in the frame: no control, message or amount uses terracotta or olive.
- **Why it breaks the rule:** terracotta and olive are colour that carries no meaning, all day. They are confined to the frame, but they are there.
- **Keeping terracotta away from the error red and olive away from the action green:**
  1. **By value and saturation:** frame colours are light and dusty, meaning colours deep and saturated. Measured in OKLab: terracotta / error crimson ΔE **21.2** (was 10.6 with the first terracotta `#A9573B`), olive / action green ΔE **18.9** (was 10.4 with `#6E7240`), terracotta / warning amber ΔE 16.6.
  2. **By hue:** the error is a crimson and terracotta an orange-brown (OKLCH hue gap 25°); the action green is a blue-green and olive a yellow-green (hue gap 66°).
  3. **By place and form:** terracotta and olive only live in the frieze and the moulding. Red only appears inside the white sheet, with an icon and words; green only fills the « Encaisser » key.
- **Font:** **El Messiri** for words (OFL, Latin + Arabic, a hand-drawn craft character) and **Mada** for every amount. El Messiri's figures are not tabular (measured), so it can't set money. Two families is the price of the character.
- **Palette:**

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Sand ground / whitewash sheet / ticket foot | `#E6D8C1` / `#FBF7EF` / `#F2EADB` | | |
| Ink / secondary on whitewash | `#2B2118` / `#67563F` | 14.74:1 / 6.60:1 | 8.85:1 / 5.19:1 |
| Secondary on sand (lowest) | `#67563F` | 5.02:1 | 4.01:1 |
| Bar: white / secondary on indigo | `#1F3A5F` | 11.48:1 / 7.79:1 | 7.78:1 / 5.39:1 |
| Key edge against sand | `#857258` | 3.29:1 | 2.88:1 |
| « Encaisser » (white on blue-green) | `#0F6B5A` | 6.42:1 | 5.15:1 |
| Error crimson / warning amber on whitewash | `#B0122C` / `#8A5A00` | 6.62:1 / 5.55:1 | 5.20:1 / 4.55:1 |
| Frame only: terracotta, olive | `#C48262`, `#8F9160` | not text | |

- **Fluent's caution:** partly against it. The indigo bar is brand colour on a full-width band, and the frieze adds pattern. It works because both stay above the work area and never touch a control; it doesn't remove the all-day visual noise.
- **Catalogue rows:** styles #61 Nature Distilled (terracotta, sand, olive; "handmade warmth"); products #63 Bakery/Cafe (warm brown + cream), as a warm reference only.
- **Cost:** medium. Two font families to bundle (with Arabic); an SVG frieze and the arch (cheap CSS); the arch costs about 50 px of ticket height (7 lines fit at 1366 and 1024, an eighth line scrolls sooner). In Arabic the frieze is symmetric and the arch mirrors cleanly.
- **Caption (FR):** « Murs chaulés sur fond de sable, barre bleu indigo et frise de zellige ; le ticket s'ouvre sous un arc, comme une porte de la médina. Chaleureux et tunisien. Le décor reste dans le cadre, mais il est là toute la journée : cette version enfreint la règle « couleur calme ». »

## Direction F: « Affiche » (keeps the rule)
- **Look:** a Swiss grid, black type on white, rules instead of boxes, no radius, no shadow. **The total is the screen's headline**: a black field top right with the figure at 118 px, readable from the customer's side of the counter. The ticket becomes a **typographic table** (Qté / kg, Article, Prix, Montant) with heavy rules at its head and foot; sub-total and discount sit as two lines at the foot. Quick keys are cells of a hairline grid. « Encaisser » is a **full-bleed green block** in the corner. A pressed key inverts to black (state by inversion, not elevation).
- **One signal colour, and it is the action:** the green of a card terminal's « valider » key, with black type on it. Swiss posters often use red as the signal; red is « annuler » on every Tunisian card terminal, so it stays reserved for errors.
- **Font:** Alexandria (OFL, Latin + Arabic, geometric with a Kufic echo, 100–900), tabular figures measured.
- **Palette:**

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Paper / ink | `#FFFFFF` / `#141414` | 18.42:1 | 10.28:1 |
| Secondary on paper / on grey | `#595959` | 7.00:1 / 6.25:1 | 5.50:1 / 4.94:1 |
| Total: white on black; label on black | `#FFFFFF` / `#D9D9D9` on `#141414` | 18.42:1 / 13.05:1 | 10.28:1 / 7.42:1 |
| « Encaisser » (ink on signal green) | `#141414` on `#00A650` | 5.76:1 | 3.54:1 (label is 44 px bold, large text) |
| Error / warning on paper | `#C8221A` / `#8F5B00` | 5.68:1 / 5.73:1 | 4.68:1 / 4.72:1 |

- **Fluent's caution:** respected for brand colour (there is none on surfaces). The large black field is neutral; the large green block is the action itself.
- **Catalogue rows:** styles #50 Swiss Modernism 2.0 (strict grid, single accent), #1 Minimalism & Swiss Style, #78 Bold Typography (Mobile Poster) (oversized figures, 0 radius, colour shift instead of elevation for active state); products #102 Inventory & Stock Management (functional neutral + status colours only).
- **Cost:** the cheapest of the eight to build and to render on a low-end PC (no shadow, gradient or blur). Three real costs:
  1. A 118 px total doesn't fit totals of 1 000 DT and more in the column. The total needs a size step (for example 88 px above 6 digits). Not drawn.
  2. At 1024 the « Prix » column is dropped to keep names readable; the line amount stays. The cashier loses the unit price at a glance on small screens (it stays in the line detail of the other directions).
  3. Hairlines at 1 px can blur on a panel scaled to 125 %. Rules are 1 or 3 px on purpose; check on the real PC.
- **Caption (FR):** « Du noir sur du blanc, comme une affiche : le total en très grand en haut à droite, lisible aussi par le client ; le ticket en tableau. Un seul vert, celui de la touche « valider » du terminal de paiement. Très lisible, très franc, et différent de toutes les caisses du marché. »

## Direction G: « Douceur » (**enfreint la règle couleur calme (CLAUDE.md)**)
- **Look:** the feel of a modern banking app. A ground from morning sky to sand (no violet), translucent sheets, generous radius (20–28 px), **the total as a "balance card"** in deep-sea blue on top of the ticket, and the ticket read like a statement, **newest line first**, with a round badge showing how each line came in (barcode, scale, scale label). That's information, not decoration. **Payment is a translucent sheet laid over the keys**, the only overlay and so the only real shadow, rising in 240 ms (no motion with reduced motion).
- **Why it breaks the rule:** the gradient ground and the coloured card are colour with no meaning.
- **Font:** Rubik (OFL, Latin + Arabic, softly rounded), tabular figures measured. Its parentheses are drawn wide, so « (vrac) » looks spaced.
- **Palette** (the sheet's background is computed: white 62 % over the darkest point of the ground):

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Ink / secondary on glass (worst case) | `#10222C` / `#4A5D68` on `#E7F1F6` | 14.23:1 / 5.99:1 | 8.44:1 / 4.76:1 |
| Card: white / secondary on its lightest end | `#FFFFFF` / `#DDEDF4` on `#1A7189` | 5.57:1 / 4.64:1 | 4.61:1 / 3.88:1 |
| « Encaisser » (white on the gradient's lightest end) | `#128357` | 4.76:1 | 4.07:1 |
| Error / warning on glass | `#B42318` / `#8A5800` | 5.73:1 / 5.27:1 | 4.60:1 / 4.31:1 |
| **Tile edge (glass against the ground)** | | **1.27:1, fails Fluent's 3:1** | 1.26:1 |

- **Fluent's caution:** against it on three counts: colour on large surfaces, shadows and translucency on tiles, and radii far above 12. Under bright light the tiles **dissolve into the ground**: only the labels say where a key is.
- **Catalogue rows:** products #42 Banking / Traditional Finance (navy, here deep-sea blue), #91 Personal Finance Tracker (glassmorphism); styles #19 Soft UI Evolution; styles #65 Gradient Mesh / Aurora, whose own row says *do not use for data interfaces or accessibility-critical*: only a three-stop soft gradient was taken.
- **Cost:** the highest. `backdrop-filter` blur costs GPU on the low-end PCs Tunisian shops use, inside WebView2 (ADR-007). Newest-first contradicts the printed receipt and Checkout V1.1, and that's a misread risk when a customer compares them. Tile edges fail 3:1.
- **Caption (FR):** « Comme une appli de banque : le total sur une carte bleu mer, des feuilles translucides, la dernière ligne en haut. Moderne et doux ; plus fragile sous une forte lumière, et le ticket à l'écran n'est plus dans l'ordre du ticket imprimé. Cette version enfreint la règle « couleur calme ». »

## Direction G2: « Douceur », reworked (2026-12-06) (**enfreint la règle couleur calme (CLAUDE.md)** on one element: the total card)
> The product owner likes G and asked for a G he could ship. G2 keeps G's softness, the sea-blue total card, calm gradients and the per-line source badges, and fixes G's till problems. Files: `Direction G2.html` (states `pret`, `inconnu`, `paiement`, `vendu`, plus two checks: `grand` for a 7-digit total and `papier` for the amber warning; add `&measure` to the hash for a measured overlay), `png/G2-*.png` (1366×768). Every state was also rendered and checked at 1024×768. Nothing is validated.

**What changed from G, and why**
1. **Edges.** Every key, tender, panel, search field and button has a solid 1 px edge `#67737C`: **3.93:1 against the darkest ground, 3.38:1 with glare** (G: 1.27:1). Fills are fuller: keys go from white to `#F5F7F8`, and the ticket sheet is 80 % white. Under bright light a key now keeps its outline, not just its label.
2. **No blur.** No `backdrop-filter` and no `filter: blur` (G blurred the keys behind the payment sheet). The "translucent" feel comes from a semi-opaque sheet (80 % white) over a gradient, and from top-to-bottom gradients on keys. On a cheap PC in WebView2 that costs about the same as a flat fill.
3. **Line order.** Oldest first, as on the printed receipt. The newest line is at the bottom, drawn as a white row with the 3:1 edge; it slides in over 320 ms (with reduced motion it doesn't move, the highlight stays), and the list scrolls so it's always in view (`Dernière ligne visible : oui` in the overlay, both sizes). « Le plus récent en haut » is gone. After an unknown barcode, no line is highlighted: the failed scan added nothing, and the highlight must not suggest it did. Source badges (barcode, scale, scale label) are kept, now with a spoken label.
4. **Calm colour.** The ground is three near-greys (OKLCH chroma 0.0041–0.0080; G's sky and sand patches were 0.042–0.044, a real colour). Sea blue is only on the total card: the logo, the avatar and the focus ring are now ink. « Encaisser » is the only green. Red and amber appear only for an error or a warning, on white with a 2 px edge, so they are the only saturated warm hues on screen.
5. **Payment.** H's cash drawer inside G's sheet: « Compte juste » (*2026-12-07: two keys since Checkout V2, the payable amounts around the due, ADR-014*), four drawn banknotes 5/10/20/50 in the drawer's order, each with « reste x » or « rendu x » (bold when it covers), « Autre montant », then a rule, 24 px and « Carte » (« Après l'accord du terminal »). The sheet rises over the keys (240 ms, none with reduced motion) and is the only shadow. The ticket stays visible, its buttons disabled; the pay slot shows « À payer » with no button. After the sale the sheet turns into information only: « Payé en espèces » in words, « Rendu 2,570 DT » at 88 px (*2026-12-07, ADR-014: 17,430 kept on 20 DT; G2 drew 2,573*), nothing tappable where the tenders were. « Réimprimer » sits on the far left of the paid ticket, about 700 px from the banknotes and from « Encaisser ».
6. **Total size, measured.** `1 234,567 DT` takes 352 px of 691 px at 1366 (64 px type) and 288 px of 477 px at 1024 (52 px). « À payer », « Compte juste », « Carte » and every « reste 1 229,567 » fit on one line at both sizes (overflow count 0). **Rule:** the card total stays at 64 px (52 px at 1024) up to 9 999,999 DT; from 10 000 DT it steps to 48 px (40 px). The step is coded but no 8-digit ticket was drawn, so the payment sheet at that size is untested.
7. **Font.** Rubik is kept: tabular figures measured at 26.0 px for 0/1/4/7 at 40 px (`Directions.html`), OFL, with Arabic in the same family. Known cost: Rubik draws wide parentheses, so « (vrac) » looks spaced.
8. **No violet.** Every hex and rgb value in `Direction G2.html` is in the audit in `Directions.html`. 105 colours checked across all directions, no hue in 250–330°. The rgb() values are white or ink `#161E24` at an alpha.
9. **Fluent digest.** Spacing on the 4 px ramp in the till (the review strip above it, which isn't part of the till, still uses 5–6 px). 3 px ink focus ring. Radii 12 (keys, tenders, buttons, card) and 16 (ticket and payment sheets); Fluent says 8 for keys, so G2 is softer on purpose. The pill shape is kept for « Encaisser » only, and is still the only pill on screen. Labels and buttons have no full stop; sentences (hints, error body) keep theirs.

**Palette** (WCAG 2; "glare" = 5 % white added to both colours, the round 2 model)

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Ground stops (darkest → lightest) | `#E3E8EA` / `#EAEBE8` / `#EFEBE6` | chroma 0.0060 / 0.0041 / 0.0080 | |
| Ticket sheet (80 % white on the darkest stop) / key fill | `#F9FAFB` / `#FFFFFF`→`#F5F7F8` | | |
| Ink / secondary on the sheet | `#161E24` / `#4B5862` | 16.14:1 / 7.00:1 | 9.40:1 / 5.45:1 |
| Secondary on the ground (darkest) | `#4B5862` | 5.92:1 | 4.65:1 |
| **Edge against the ground** (darkest / lightest) | `#67737C` | **3.93:1 / 4.10:1** | **3.38:1 / 3.51:1** |
| Edge against the key fill / the sheet | `#67737C` | 4.52:1 / 4.65:1 | 3.86:1 / 3.97:1 |
| Total card (gradient) | `#0D3757` → `#124B70` → `#175A84` | white 7.42:1, secondary `#DCE8F1` 5.95:1 (lightest end) | 5.74:1 / 4.66:1 |
| « Encaisser » (white, 32 px) | `#128357` → `#0D6E4C` | 4.76:1 | 4.07:1 (large text, 3:1 floor) |
| Error red on white / its 2 px edge on the sheet | `#B42318` | 6.57:1 / 6.29:1 | 5.25:1 / 5.03:1 |
| Warning amber on white / its 2 px edge on the ground | `#8A5800` | 6.04:1 / 4.89:1 | 4.91:1 / 4.02:1 |

Hue separation (OKLab ΔE): card blue / action green 16.7 (hue gap 81°; G was 11.1); error red / warning amber 12.5 (42°, also kept apart by icon, place and words).

**The blue card and Fluent's "no brand colour on large surfaces".** Measured: 800 × 153 px = **11.7 % of the screen** at 1366, 578 × 140 px = **10.3 %** at 1024. G2 accepts it because (1) it is the one brand surface; there's no frame, bar or chip in blue; (2) it holds the screen's most important figure, which cashier and customer both look for, so the colour marks a place, not decoration; (3) it is never a control, and its blue is 81° from the action green, so nobody will take it for a button; (4) it is dark, so the white total reads at 7.42:1 (5.74:1 with glare). It is still colour on a large surface, and a tenth of the screen in saturated blue for ten hours a day.

**Rule kept or broken:** G2 **breaks the literal rule in one element: the sea-blue total card.** CLAUDE.md says colour is "only for meaning (main action, error, warning)", and the card is none of those. Everything else complies: the ground measures as neutral, green only on « Encaisser », red and amber only for errors and warnings, no tinted pills or boxes. To be consistent: round 1 said B "keeps the rule" with a blue frame on the same reasoning ("brand colour, never a category, never a meaning"). By the literal text, B breaks it too, and over a larger area. If the owner wants G2, the clean fix is to say in CLAUDE.md that one non-interactive brand surface is allowed (decision below), not to stretch the reading.

**What it costs**
1. The rule exception above.
2. Edges at 3:1 make G2 less "floating" than G: the softness now comes from radius, gradients and the round type, not from translucency.
3. At 1024 the banknotes fold into 2 × 2 (5 10 / 20 50). Order is kept, but the row is no longer the drawer's single row; four in a row would not fit a 7-digit « reste » in 81 px.
4. After the sale, the right column shows the result, not the quick keys (round 1 rule), so a next ticket that starts with a quick-key item (a baguette) needs the result to clear first. That's the same in every direction; the clear trigger is Payment V1's job.
5. The newest-line highlight looks like a white key with an edge; a cashier may try to tap it. That's harmless if tapping a line opens its detail (Checkout V1.1), but it's worth watching in the test.

**Caption (FR):** « La douceur de G, prête pour la caisse : touches et feuilles avec un vrai bord, lisibles même sous les néons, sans effet de flou qui ralentit les petits PC. Le ticket se lit dans l'ordre du ticket imprimé, la dernière ligne mise en avant en bas. Le bleu mer ne reste que sur la carte « Total » ; « Encaisser » est le seul vert. Au paiement, les billets sont rangés comme dans le tiroir-caisse. Seule entorse à la règle « couleur calme » : la carte bleue du total. »

**G2 vs F, honestly**
- **Readability and rule:** F still wins. Ink 18.4:1 against 16.1:1, a 118 px total readable from the customer's side against 64 px, and the rule kept outright, with no exception to write down.
- **Shippable:** both are now. G2's G-era defects are fixed and measured (edges at 3.38:1 with glare, no blur, receipt order). Each has one bounded cost: G2 the card exception; F the size step for large totals and the price column dropped at 1024.
- **Feel and features:** G2 is warmer and is the look the owner chose. The drawer payment and source badges are layout ideas F can take too, so they don't decide between the two. **My call:** if the owner prefers G2's feel, G2 is a sound choice, provided he accepts the card exception in writing; there is no longer a measured till reason against it. F stays the stricter, cheaper option.

**Texts (G2):** no new visible text. « Le plus récent en haut » (`Checkout.Cart.NewestFirst`) is dropped. The paper warning reuses `Checkout.Device.PrinterOutOfPaper` and `Checkout.Done.PrintFailed` (Checkout V1.1). New screen-reader labels, which need the owner's OK:

| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Checkout.Cart.Source.Barcode | Code-barres | Barcode | yes |
| Checkout.Cart.Source.Scale | Pesé sur la balance | Weighed on the scale | yes |
| Checkout.Cart.Source.ScaleLabel | Étiquette balance | Scale label | no (same text as the line detail) |
| Payment.Banknote.A11y | {0} DT, {1} {2} DT (e.g. « 20 DT, rendu 2,570 DT »; *2026-12-07, ADR-014; was 2,573*) | {0} DT, {1} {2} DT | yes; superseded by Checkout V2.1's « {0} DT, rendu {1} DT » (no « reste ») |

**Decisions for the owner (G2)**
1. **Allow one brand surface?** Add to CLAUDE.md (Design): "one non-interactive brand surface is allowed, for the total; never a control, never a category". Recommendation: yes if you pick G2 (or B). It turns a silent exception into a written rule the next screens can follow.
2. **G2 or F?** Recommendation above: G2 if you prefer its feel and accept decision 1; otherwise F.
3. **Drawer at 1024 in 2 × 2:** recommendation: yes, keep it. A 7-digit « reste » doesn't fit four in a row at 81 px.

## Direction G3: « Douceur », sky back (2026-12-06) (**enfreint la règle couleur calme (CLAUDE.md)**: ground wash, logo, avatar, total card)
> The owner chose G2 as the base and asked for G's sky back before the look goes to every screen. Files: `Direction G3.html` (same six states as G2; `&measure` adds the brand-surface shares, total fit, overflow and a parenthesis test), `png/G3-*.png` (1366×768). Every state was also rendered and checked at 1024×768. Nothing is validated.

**Changes from G2** (everything else in G2 kept: 3:1 edges, no blur, oldest-first lines, H's drawer payment, safe after-sale)
1. **G's sky ground, softer.** A sky wash from the top left at 40 % (G: 55 %) over a pale sky base `#DDEBF2` → `#E8F0F3` → `#F1F5F6`, plus G2's white light from the top right. Darkest point `#C1DDEA`, OKLCH chroma 0.0347 (G's same point: 0.0416). **G's sand patch is not back:** it put a warm hue near the warning amber; now amber and red are the only warm hues on screen.
2. **Blue « m » logo tile** (`#0D3757`) and **user pill**: white 80 %, a hairline edge, Sami's initial in a `#124B70` circle. The pill has no 3:1 edge on purpose: it is a label, not a key; « Changer d'utilisateur » next to it is the control.
3. **Re-measured on the tinted ground, two tones changed.** G2's edge `#67737C` fell to 2.97:1 with glare on the darkest sky → **`#5F6B75`**. G2's secondary `#4B5862` fell to 4.08:1 with glare → **`#404D57`**. Nothing else moved.
4. **Total shown 3 times during payment, not 4.** « À payer » under the sheet is gone; the card, « Compte juste » and « Carte » remain. The pay slot stays **empty and inert**. That is also a safety gain: a second tap on « Encaisser » lands on nothing. The card announces the total to screen readers during payment (`aria-live`), which the « À payer » block used to do.
5. **Rubik's parentheses: fixed in the font rendering, no wording change.** Measured cause: Rubik's `tnum` feature also makes ( and ) figure-wide, **25.6 px for the pair at 20 px, 12.7 px without**. G2 set tabular figures on the whole body; G3 sets them only where figures align or change in place (amounts, quantities, prices, « reste / rendu », banknotes, clock). Rubik's own parentheses then sit tight: « Pois chiches (vrac) », « Œuf (pièce) ». I chose this over rewording because product names are typed by shop owners and will contain parentheses anyway; the rule fixes every name. **Rule for all screens:** `tabular-nums` on figures, never on names.
6. **Kept:** no violet (113 colours audited, none in 250–330°), the 4 px ramp, the 3 px ink focus ring, tabular figures measured (Rubik 26.0 px for 0/1/4/7 at 40 px). Small fix: quick keys without a scale icon no longer reserve its space, so « Persil (botte) » fits on one line.

**Re-measured ratios** (WCAG 2; "glare" = 5 % white added to both colours; worst ground = `#C1DDEA`, the sky wash at its centre)

| Pair | G2 | G3 | G3 with glare |
|---|---|---|---|
| Edge against the darkest ground | `#67737C` on `#E3E8EA` 3.93:1 | `#5F6B75` on `#C1DDEA` **3.85:1** (G2's edge here: 3.43, **2.97 with glare**) | **3.26:1** |
| Edge against the lightest ground / the key fill | 4.10 / 4.52 | 4.97 / 5.08 | 4.15 / 4.24 |
| Secondary text on the darkest ground (clock, « Touches rapides ») | `#4B5862` 5.92:1 | `#404D57` **6.12:1** (G2's colour here: 5.15, **4.08 with glare**) | **4.62:1** |
| Ink on the darkest ground (« Millime », bar buttons) | n/a | 11.88:1 | 7.04:1 |
| Ink / secondary on the ticket sheet and the pill (`#F3F8FB`) | 16.14 / 7.00 | 15.76 / 8.12 | 9.19 / 6.04 |
| User pill: white « S » on `#124B70` / circle against the pill | n/a | 9.27 / 8.66 | 6.74 / 6.32 |
| Pill against the ground (a label, not a control: not required) | n/a | 1.33 | 1.31 |
| Logo `#0D3757` against the darkest ground | n/a | 8.70 | 5.85 |
| Amber 2 px edge against the ground | 4.89 | 4.26 | 3.53 |
| Red 2 px edge against the sheet | 6.29 | 6.15 | 4.92 |
| Card, « Encaisser », red and amber text on white | unchanged | | |

Hue separation (OKLab ΔE): avatar blue / action green **19.7** (82°), logo / green 25.2, avatar / red 27.7, avatar / amber 22.0; sky ground / amber **40.3**, / red 43.7, / green 35.7. The ground is far from every meaning colour, and red and amber stand out more on a cool ground than on G2's grey.

**Brand-blue surfaces and their share of the screen** (measured with `&measure`, rectangles, so rounded corners count as covered)

| Surface | 1366×768 | 1024×768 | Notes |
|---|---|---|---|
| Ground wash, seen in full (bar, gutters, between keys) | ≈ 19.0 % | ≈ 21.0 % | more during payment and after the sale, where the pay slot is empty or outlined |
| Ground seen through the ticket sheet (20 %) | 52.7 % of the screen at 20 % | 51.2 % | sheet chroma 0.0067, reads as white |
| Total card | 11.7 % (800 × 153) | 10.3 % (578 × 140) | unchanged from G2 |
| Logo tile | 0.1 % (32 × 32) | 0.1 % | |
| Avatar circle | 0.1 % (36 px) | 0.1 % | |

**Proposed CLAUDE.md line** (Design, for the owner's OK): "Brand blue is allowed on four non-interactive surfaces only: a light sky wash on the ground (OKLCH chroma ≤ 0.035), the logo tile, the user's avatar and the total card. Never on a control, a category or a state; green, red and amber keep their meanings."

**Costs**
1. G3 is further from the literal calm-colour rule than G2: about a fifth of the screen is tinted ground, all day. The wash is light (chroma ≤ 0.035) and holds no meaning, but it is colour.
2. Glare margins on edges are thinner than G2's (3.26:1 against 3.38:1), still above 3:1. Darker edges make keys a touch heavier.
3. Two pill shapes now (« Encaisser » and the user label). The label has no 3:1 edge and no press state, so it should not read as a key; check with cashiers.
4. The empty pay slot during payment may look like something is missing. It is the safer choice (no target under a double tap); test it.
5. The impeccable detector was not run: my brief allows Bash only for rendering screenshots.

**Caption (FR):** « G2 avec le ciel de G : un fond bleu ciel léger derrière la barre et autour des panneaux, le logo « m » bleu, Sami dans un rond bleu. Les bords et les textes ont été remesurés sur ce fond. Au paiement, le total n'est plus répété en bas, et les parenthèses de « (vrac) » ne flottent plus. Cette version enfreint la règle « couleur calme » : le fond, le logo, le rond et la carte « Total » sont bleus, jamais une touche. »

**Texts (G3):** no new visible text, no new resource key. « À payer » is no longer shown during payment; check whether another screen uses its key before removing it from the resource files.

**Decisions for the owner (G3)**
1. **The four brand-blue surfaces as a CLAUDE.md rule** (line above). Recommendation: yes if you keep G3. It replaces G2's one-surface exception with a written, bounded rule the next screens can follow.
2. **Tabular figures on figures only, never on names.** Recommendation: yes, for every screen: it is the real fix for « ( vrac ) », and figures still align.
3. **Empty pay slot during payment.** Recommendation: keep it empty; a double tap on « Encaisser » must land on nothing.

## Direction H: « Comptoir » (keeps the rule)
- **Layout rethink:** the same content, rearranged. **Picture keys on the left** (12 drawn pictograms, one ink, one stroke, no photos, no colour), **the ticket on the right** with its total at the foot, and **a dock along the bottom edge** (radius 0) holding the ticket actions on the left and « Encaisser » right under the total. **Payment is laid out like the cash drawer:** « Compte juste » on top, then **four drawn banknotes side by side** (5, 10, 20, 50, always in the drawer's order), « Autre montant », and **« Carte » in its own column** behind a vertical rule (18 px of space on each side), with a drawn card-terminal pictogram. During payment the dock shows « Annuler » on the left and an inert « À payer » under the ticket.
- **Still ≤ 3 interactions:** scan → « Encaisser » → « 20 DT ». The ticket stays visible in both states.
- **Font:** Noto Sans + Noto Sans Arabic (OFL; designed together, widest script coverage), tabular figures measured. The catalogue's Arabic pairing row points to the Noto family.
- **Palette:**

| Role | Hex | Contrast | With glare |
|---|---|---|---|
| Ground / sheet / ticket foot | `#ECEBE8` / `#FFFFFF` / `#F6F5F2` | | |
| Ink / secondary on white | `#1A1C1E` / `#585D64` | 17.09:1 / 6.64:1 | 9.87:1 / 5.28:1 |
| Secondary on ground (lowest) | `#585D64` | 5.57:1 | 4.47:1 |
| Key edge against the ground / the key | `#858179` | 3.25:1 / 3.88:1 | 2.90:1 / 3.43:1 |
| « Encaisser » (white on green) | `#1E6B47` | 6.46:1 | 5.18:1 |
| Error / warning on white | `#B3261E` / `#8C5A00` | 6.54:1 / 5.87:1 | 5.22:1 / 4.81:1 |

- **Fluent's caution:** respected (neutral surfaces, borders on tiles, no shadows, bar at radius 0).
- **Catalogue rows:** products #174 Digital Signage / Kiosk (touch targets above 48, no scroll); styles #75 Flat Design Mobile (Touch-First) (no elevation, immediate press feedback); typography #27 Arabic pairing (Noto Sans Arabic).
- **Cost:** medium to high, and not visual:
  1. **Every quick key needs a pictogram.** That means a drawn library, a field on the quick key, and a name-only fallback for products without one. That's data, a ProductEdit change and drawing work, out of the MVP as scoped.
  2. **Hand travel:** for a right-handed cashier with the screen on the right, the keys sit under the far hand. « Encaisser » (bottom right) to « 20 DT » (middle left) crosses the screen.
  3. It changes the validated Checkout V1.1 layout: Checkout would need a new version and re-validation.
- **Caption (FR):** « Une autre disposition : les touches rapides à gauche avec un dessin de chaque produit, le ticket à droite, « Encaisser » en bas juste sous le total. Au paiement, les billets sont rangés comme dans le tiroir-caisse, toujours au même endroit, et la carte a sa propre colonne. »

## Self-critique (impeccable critique, degraded run)
⚠️ DEGRADED: single context. No subagent tool in this session, and the impeccable detector was not run, because my brief allows Bash only for rendering screenshots. The review below comes from the 1366 and 1024 renders.
1. **Design specificity:** D (band), E (arch and frieze), F (total as headline), H (drawer and pictograms) could not be lifted unchanged into another product. G's balance card is a borrowed banking idiom: specific to banking, not to a till.
2. **Fixed during the round:** E clipped its last ticket line, and long key names wrapped to 3 lines (stacked name/price fixed it); H's banknote watermark collided with the value (removed); H overflowed at 1024 (back to 4 columns); D's title was clipped at 1024; secondary text below 16 px in the 1024 overrides; tile edges under 3:1 in D, E, H (darkened); E's frieze colours too close to red and green (ΔE ~10, now ~19–21); G's card text at 4.24:1 (now 4.64:1); G's inert slot looked like a button (outline removed); D's and E's first fonts had no tabular figures (replaced).
3. **Still open, per direction:** D: daylight reflections are untested; in payment the band shows the total and « À payer » side by side (the same amount twice). E: three decorative elements (bar, frieze, moulding) for 10 hours a day. F: large-total size step and the dropped price column at 1024. G: tile edges 1.27:1; newest-first; blur cost. H: pictogram supply; hand travel.
4. **Under the glare model,** key edges fall below 3:1 in D (2.22), E (2.88) and H (2.90). Text stays readable everywhere; edges are the first thing glare takes. No light direction has an edge problem as bad as G's.

## Recommendation among all eight: **F « Affiche »**
- **It answers the owner's ambition with the till rules intact.** No till on the market looks like a Swiss poster, and it is the most readable of the eight: ink at 18.4:1, the total at 118 px that the customer can read too, every text pair above 5.5:1 under the glare model except the signal-green key's label (3.54:1, still above the 3:1 large-text floor). It keeps the calm-colour rule: one colour, and it means "act".
- **Nothing to misread:** one green, and it is « Encaisser »; the ticket is a table with labelled columns; banknote keys show « rendu / reste » in black on white. Its font (Alexandria) has measured tabular figures and an Arabic sibling.
- **Cheapest to build and to run:** no shadow, no gradient, no blur, so it is fast in WebView2 on a low-end PC, and the closest to the Fluent digest (0 radius on edge-attached bars, borders not shadows, 3 px focus).
- **The two costs to accept:** a size step for 7-digit totals, and the unit-price column dropped at 1024. Both are small layout rules, not rework.
- **What it beats:** B was round 1's pick, but its font fails tabular figures (measured) and its blue frame goes against Fluent's large-surface caution; with a font swap it stays the safe identity choice. D is the boldest light-or-dark choice, but I wouldn't pick a dark till for a supérette with a glass door before a daylight test on the real screen. H's **drawer-ordered payment is worth keeping whatever the direction**: it is a layout idea, not a look. That is a separate decision (below).
- **Pretty but wrong for an all-day till:** **G** (tiles dissolve in bright light at 1.27:1, blur is costly on shop PCs, newest-first contradicts the receipt); **E** (charming and the most Tunisian, but decorative colour and pattern all day, and two font families); **C** (already argued in round 1: the families take the meaning hues).

## Texts (resource files): round 2
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Checkout.Cart.NewestFirst (G only) | Le plus récent en haut | Newest first | yes |
| Checkout.Cart.Col.Qty (F only) | Qté / kg | Qty / kg | yes |
| Checkout.Cart.Col.Item (F only) | Article · {0} lignes | Item · {0} lines | yes |
| Checkout.Cart.Col.UnitPrice (F only) | Prix (DT) | Price (DT) | yes |
| Checkout.Cart.Col.Amount (F only) | Montant | Amount | yes |
| Checkout.Cart.LabelShort (F only) | étiq. | label | yes (abbreviation of « Étiquette balance »: check cashiers read it) |
| Checkout.Cart.Subtotal, Checkout.Cart.TicketDiscount (F splits the sub-line in two) | Sous-total · Remise sur le ticket | Subtotal · Ticket discount | no (existing texts, new layout) |
| All other texts | as round 1 | | no |

## Decisions needed from the product owner (round 2)
1. **Which direction, among the eight?** Recommendation: **F**, with a size step for large totals. If you want a warmer identity, B with a font that has tabular figures (IBM Plex Sans or Noto Sans) is the safe alternative.
2. **Fonts:** must have measured tabular figures. Recommendation: the chosen direction's font only if it passes (A, C, D, F, G, H pass; B fails; E's word font fails and uses Mada for money).
3. **Payment laid out like the cash drawer (H's idea) in any direction?** Recommendation: yes, test it with the cashiers interviewed in `08 Meetings`: the banknote order matches the drawer the hand already knows. Cost: none beyond the layout.
4. **Dark till (D):** only after a daylight test on the real screen in a shop with a glass door. Recommendation: don't pick D from a mockup.
5. **Newest line first (G):** recommendation: no. The printed receipt is chronological, and the two must read the same.

---

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| Round 1 | 2026-12-05 | Three directions × 7 states (Checkout ready and unknown barcode; Payment: choose, partial, typed, cash done, card done). Payment follows decision 4 and the lead's 2026-12-05 rules (card apart, method in words, inert spot after commit, partial tenders show the remainder). | — |
| Round 2 ter: G3 | 2026-12-06 | G2 plus G's sky (softer, no sand), blue logo tile and blue avatar in a user pill. Re-measured on the tinted ground: edge `#5F6B75` (3.26:1 with glare), secondary `#404D57` (4.62:1 with glare). « À payer » removed under the payment sheet (total shown 3 times, slot empty and inert). Parentheses fixed by scoping `tabular-nums` to figures (Rubik's tnum doubled them: 25.6 vs 12.7 px). `Directions.html` adds G3 next to G2, its palette, hue pairs, ground chroma and violet audit. | product owner (chose G2 as base, wants G's sky back) |
| Round 2 bis: G2 | 2026-12-06 | G reworked at the owner's request: 3:1 edges (3.38:1 with glare), no blur, oldest-first lines with a highlighted newest line, near-neutral ground (chroma ≤ 0.008), sea blue only on the total card, H's drawer payment in G's sheet, after-sale state, 7-digit total and paper-warning checks. `Directions.html` adds G2 next to G, its palette, a ground-chroma table and its colours in the violet audit. | product owner (likes G) |
| Round 2 | 2026-12-06 | Five more directions D–H × 2 states (ready, choose tender), Fluent 2 digest applied. No-violet rule: A's figue → caroube `#5B3A22`, C's indigo → charcoal `#1F2A33` and lavender « vrac » → clay; both re-measured and all 7 states re-rendered; file-wide audit finds no hue in 250–330°. Measured: Readex Pro (B) has no tabular figures. Comparison page now covers 8 directions with live contrast, glare model, tabular check, hue separation and violet audit. | — |
