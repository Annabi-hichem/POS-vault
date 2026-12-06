---
type: reference
source: Microsoft Fluent 2 (fluent2.microsoft.design), read 2026-12-06
---
# Fluent 2: digest for the till

> Inspiration, not adoption. We take Fluent's principles and numbers, not its Windows look or its controls: the till's screens are HTML/CSS (ADR-007). Fluent has no POS-specific numbers. Lines marked *(judgement)* are our reading for a touch till used all day at arm's length, not Fluent's text.

## What it confirms in our rules
- **Semantic colour only for status and urgency, never decoration; never colour alone** (Color). This is our calm-colour rule.
- **Brand colour: avoid large surfaces** (Color). This is a caution for any direction that floods the frame with brand colour.
- **Group with space, not lines** (Layout). This matches "no boxes when a thin line or space does the job".
- **3:1 for controls and icons** against what is next to them (Accessibility), as well as 4.5:1 for text.

## Numbers
| Topic | Fluent 2 | For the till |
|---|---|---|
| Touch target | floor 44 × 44 (iOS and web), 48 × 48 (Android) | ours is ≥ 48; bigger for frequent actions *(judgement)* |
| Spacing | 4 px base: 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 56 (2, 6 and 10 only for icon padding) | use the ramp as is |
| Type ramp (web, size/line height) | 10/14, 12/16, 14/20, 16/22, 20/26, 24/32, 28/36, 32/40, 40/52, 68/92; Windows adds 18/24 | at arm's length body and prices start at 16/22 or more *(judgement)*; sentence case, no all caps |
| Large text (3:1 allowed) | above 18.5 px bold or 24 px regular | — |
| Radius | 0 (bars), 2 (badges), 4 (buttons), 8 (large buttons), 12 (sheets, popovers), 50 % | 8 for keys and tenders, 12 for panels, 0 for bars attached to the screen edge |
| Stroke | 1, 2, 3, 4 px (web) | focus ring 3 px *(judgement)*; focus = a thicker stroke, the fill colour unchanged |
| Elevation | shadow = blur px: 2, 4, 8, 16, 28, 64; key + ambient; one light direction. 4 cards, 8 raised and command bars, 16 callouts, 28 sheets, 64 dialogs. Windows uses strokes instead of key shadows | shadows wash out in bright light: borders on tiles, shadows for overlays only *(judgement)* |
| States | rest → hover → selected gets darker; focus keeps the colour, thicker stroke | no hover on touch: pressed and selected matter |
| Icons | 12 px only for information, too small to tap; filled = selected, regular = wayfinding; literal metaphors; one colour | no 12 px icon on a control |
| Motion | functional, natural, consistent; quick fade between top-level views (no slide); "no motion" setting; no flashes. No durations in the text | short feedback for "item added" and "total updated"; reduced-motion path (CLAUDE.md) |
| Content | present tense, active voice, short; no period in buttons or labels; no exclamation marks; no "left/right/above/below" in instructions | button = short verb; an error says what to do next |
| Breakpoints | x-large 1024–1365, xx-large 1366–1919 | our two sizes, 1024 and 1366, sit at the start of each band |

## Sources
[Design principles](https://fluent2.microsoft.design/design-principles) · [Color](https://fluent2.microsoft.design/color) · [Typography](https://fluent2.microsoft.design/typography) · [Layout](https://fluent2.microsoft.design/layout) · [Elevation](https://fluent2.microsoft.design/elevation) · [Shapes](https://fluent2.microsoft.design/shapes) · [Motion](https://fluent2.microsoft.design/motion) · [Accessibility](https://fluent2.microsoft.design/accessibility) · [Iconography](https://fluent2.microsoft.design/iconography) · [Content design](https://fluent2.microsoft.design/content-design)

Gaps: the pages give no motion durations or easing values in text, and no focus-stroke width.
