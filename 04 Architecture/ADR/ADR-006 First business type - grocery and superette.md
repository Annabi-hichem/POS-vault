---
status: accepted
date: 2026-12-03
---
# ADR-006 First business type: grocery and supérette

## Context
The product stays configurable for any trade ([[Target Users]]), but v1 needs one focus to keep the MVP small and testable. This was a Discovery exit criterion ([[Open Questions]]).

The research of 2026-12-03 ([[Legal & Fiscal Compliance]]) found two things:
- Cafés, restaurants, tea rooms and bakeries with seating must use a **NACEF homologated fiscal register** (phased 2025–2028). Selling to them needs **supplier accreditation and system homologation**.
- Retail without seating is not named in the texts read.

The full scoring is in [[First business type]].

## Options considered
1. **Grocery / supérette:** packaged goods sold by barcode, loose goods by weight.
2. Bakery / pastry without seating: falls under NACEF as soon as there is a seating area.
3. Butcher / greengrocer: scale-centred, often already served by label-printing scales.
4. Clothing / shoes: no scale, size and colour variants.
5. Hardware store: very large catalogue, many B2B invoices.
6. Café / restaurant: NACEF homologation required; tables and kitchen tickets.
7. Pharmacy: lots, expiry dates, third-party payment; specialised vendors.

## Decision
We choose **option 1: grocery and supérette**, meaning food retail sold **by unit (barcode) and by weight (scale)**, with **no on-site consumption**.
- Target: épiceries and supérettes with 1 to a few tills. The product owner can reach both kinds of shop for interviews and a pilot.
- Butchers and greengrocers are covered by the same features (weighed items), without extra scope.
- *Note 2026-12-06 (product owner decision; reworded the same day after the review):* the target is groceries and supérettes **where customers don't eat or drink on site**. NACEF covers a business that sells prepared or ready-to-eat food or drink « à titre principale ou secondaire » **and** provides on-site consumption (arrêté of 14/10/2025 art. 1; [[Legal & Fiscal Compliance]] R1, ✅). So a supérette with a coffee corner **and a place to consume** falls inside on our reading (✅ reading; Q1b), even as a side activity; one without on-site consumption is outside. Where "a place to consume" starts (a standing shelf? two chairs?) is not defined (Q2). The question goes on the shop sign-up checklist (product-analyst). This sharpens "no on-site consumption" above; the decision is unchanged.

## Consequences
- ✅ v1 uses all three chosen devices (printer, barcode reader, scale), so the whole hardware layer is proven early.
- ✅ Outside NACEF on current texts, so there's no homologation process before the first sale.
- ✅ Mostly B2C tickets, so e-invoicing (El Fatoora) stays out of the v1 core.
- ✅ Small MVP: no tables, kitchen tickets, size/colour variants, or lots/expiry dates.
- ⚠️ **Depends on the accountant confirming** that retail without seating is not subject to a homologated register (question 1 in [[Questions for the accountant]]). If it is, this ADR is revisited before any build.
  - *Note 2026-12-03 (product owner):* the confirmation is moved to **phase 2 (MVP build)** and is now due **before any pilot**, not before the build. The build carries little risk because the fiscal module can be plugged in through a seam later; a pilot would record real sales.
- ⚠️ Needs weighed items (price per kg, 3-decimal quantities), barcodes with price or weight embedded (scale labels), and VAT rates per product, including exempt and reduced basic foods.
- ⚠️ Small épiceries may not pay much. Interviews ([[Interview guide]]) must check willingness to pay, and may move the target towards supérettes.
- ⚠️ Cafés and restaurants (NACEF) stay a **phase 2 market**. The architecture keeps a seam for a fiscal module, and tickets stay append-only (ADR-005).

## Revisit if
*(added 2026-12-03, Team review decision 4)*
- The accountant (Q1) says retail without seating needs a homologated register; or
- interviews 02–04 show that the target shops won't pay market prices.

## Status
accepted (decided by the product owner, 2026-12-03)
