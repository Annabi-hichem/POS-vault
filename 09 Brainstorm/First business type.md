---
type: brainstorm
status: decided
date: 2026-12-03
---
# First business type (v1 focus)

## Question / topic
The product stays **configurable for any trade** ([[Target Users]]), but v1 needs **one** focus to keep the MVP small and testable. This is a Discovery exit criterion ([[Open Questions]]).

## Criteria
Scored 1 (poor) to 3 (good):
- **Hardware:** uses the chosen hardware (ticket printer, barcode reader, electronic scale).
- **MVP size:** 3 means a small MVP. Tables, kitchen orders, variants, or lots and expiry dates each add scope.
- **Regulation:** 3 means light. See [[Legal & Fiscal Compliance]].
- **Shops:** how many potential customers in Tunisia. Qualitative only: no official count read yet.
- **Pay:** willingness to pay. To fill in from interviews ([[Interview guide]]).
- **Reach:** how easily you can talk to 5–10 owners. **Only you can score this.**

## Options
| Business type | Hardware | MVP size | Regulation | Shops | Pay | Reach | Notes |
|---|---|---|---|---|---|---|---|
| **Grocery / supérette** (packaged + loose goods) | 3 | 3 | 3 | 3 | ? | **3** (owner can reach both) | Barcodes for packaged goods, scale for loose produce. No tables, simple stock. Outside NACEF (no seating). B2C tickets, so e-invoicing is mostly out of scope. Subsidised and VAT-exempt basic foods need configurable rates. |
| Bakery / pastry **without seating** | 2 | 3 | 2 | 3 | ? | ? | Scale for pastries sold by weight; few barcodes. **Falls under NACEF as soon as it has a seating area**, so the scope boundary is fragile. |
| Butcher / greengrocer (by weight) | 2 | 3 | 3 | 3 | ? | ? | Scale-centred, few barcodes. Often already served by label-printing scales, so the added value is weaker. Covered for free by the grocery features (weighed items). |
| Clothing / shoes | 1 | 2 | 3 | 2 | ? | ? | No scale. Variants (size, colour) add scope. |
| Hardware store (quincaillerie) | 2 | 1 | 2 | 2 | ? | ? | Very large catalogue, many B2B invoices (e-invoicing questions), customer credit, sales by length or weight. |
| Café / restaurant | 1 | 1 | **1** | 3 | ? | ? | **NACEF homologation + supplier accreditation required** (on-site inspection, conformity tests, fiscal module). Also needs tables, kitchen tickets and modifiers. No scale or barcodes. |
| Pharmacy / parapharmacy | 1 | 1 | 1 | 2 | ? | ? | Lots and expiry dates, third-party payment (CNAM), pharmacy rules; specialised vendors already in place. |

## Competition / differentiation (added 2026-12-03)
| Business type | Competition | Our edge |
|---|---|---|
| Grocery / supérette | **Already equipped:** interview 01 paid 2 000 DT for a POS. Many vendors (Sharpos, Gastevo, Servio…), see [[Competitors]] | Scale and scanner that work; real stock; offline including license; see [[Vision]] "Why switch?" |
| Café / restaurant | Many vendors, plus NACEF-accredited suppliers | None until we're accredited (phase 2) |

## Leaning towards (proposal, not decided)
**Grocery / supérette: food retail sold by unit and by weight.**

Why:
- **It's the only candidate that uses all three chosen devices.** That validates the hardware layer (printer, scanner, scale) in v1, instead of leaving part of it untested.
- **It's outside NACEF today.** Cafés and restaurants require a homologated system and an accredited supplier: a long administrative process with an on-site inspection, which a solo project can't pass before it has a working product. Retail without seating isn't named in any text read. ⚠️ Confirm with question 1 in [[Questions for the accountant]].
- **It has the smallest MVP:** no tables, no kitchen tickets, no size or colour variants, no lots or expiry dates.
- **Butcher and greengrocer come almost for free**, because they use the same weighed-item feature.

Weakness to check in interviews: small épiceries have thin margins and may not pay. The real target may be **supérettes with 1–3 tills and employees** rather than one-person shops. Interviews decide this.

## Parked for later: cafés and restaurants as a phase 2 market
NACEF creates **forced demand**:
- 1 July 2027: natural persons under the *régime réel* who file monthly;
- 1 July 2028: all other natural persons with on-site consumption.

Thousands of small cafés will need a homologated system. It's a real opportunity once v1 is stable and a company exists to apply for accreditation. Our architecture should keep the door open: a seam for the fiscal module, append-only tickets, immutable Z reports.

## Outcome
- [x] Decided 2026-12-03 → [[ADR-006 First business type - grocery and superette]] (the product owner can reach both supérettes and groceries; interviews still to do, to check willingness to pay)
- [ ] Parked / rejected: why:
