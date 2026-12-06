---
status: idea
type: module
updated: 2026-12-06
---
# Products & Inventory

## Purpose
Catalog (categories, variants, barcodes, prices, VAT rates), stock levels, movements, suppliers, purchase orders.

> The full v0.1 module spec (template **Module Spec**, prefix PROD, [[Team review 2026-12-03]] #34) is written before Sprint 3, which builds the product and barcode management screen ([[Sprint Plan]], Sprints, row 3). Requirements decided earlier are recorded below with their final IDs, so the spec starts from them.

## Requirements decided ahead of the spec
| ID | Requirement | Acceptance criteria | BR / source | Mockup | Proposed test | MVP | Status |
|---|---|---|---|---|---|---|---|
| PROD-001 | **The VAT code is a required choice when a product is created. Nothing is pre-filled**, on every creation path (the product form; a future catalogue import, [[Feature Backlog]]). The choice is among the fixed codes shipped with the release ([[ADR-013 Shop fiscal settings]] §4), each shown with its label: « Exonéré », « 7 % », « 13 % », « 19 % ». Editing a product keeps its current code; changing it is a `ProductEdit` action, audited with the old and new values ([[Users & Roles]], Permission matrix). | Given a new product, when the form opens, then no VAT code is selected. Given the Manager saves without choosing one, then saving is refused with « Choisissez le code TVA du produit. » and nothing is written. Given « Exonéré » is chosen, then the product is saved with `EXEMPT`. Given a catalogue row without a VAT code (when import exists), then the row is not created with a default. | Product owner decision, 2026-12-06. Why no default: a grocery sells mostly **exempt** food at retail and **taxable** non-food (VAT Code art. 1 §II 11 and art. 7, ✅ DGELF; reading 🟡; [[Legal & Fiscal Compliance]], R3; Q24, Q30). Any default is wrong for one of the two halves of the catalogue, and a wrong code silently misstates the VAT on every ticket and Z. Domain side: a product's VAT is required and set explicitly, because `default(VatRate)` can't tell "unset" from "exempt" ([[Sprint Plan]], Sprints, row 1). [[Data Model]], Catalogue, `Product` (`VatCode`). | Product management (to do, Sprint 3) | `PROD001_Product_requires_explicit_vat_code`, `PROD001_New_product_form_has_no_vat_code_selected` (bUnit) | MVP | draft |

## Features
- [ ] 

## Business rules
- see [[Business Rules]]

## Data involved
- see [[Data Model]]

## Open questions
- Which codes a grocery's non-food items take (ordinary soap 7 %, butane 13 % or exempt, others 19 %): accountant Q30. The till doesn't suggest a code from the product's name or category.
