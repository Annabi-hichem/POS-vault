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
| PROD-001 | **The VAT code is a required choice when a product is created. Nothing is pre-filled**, on every creation path (the product form; a future catalogue import, [[Feature Backlog]]). The choice is among the fixed codes shipped with the release and not hidden by it ([[ADR-013 Shop fiscal settings]] §4). **Each code is shown by its own label from the resource files** (FR + EN, reviewed, ADR-013 §4), **plus today's rate** for a taxed code: `EXEMPT` shows « Exonéré » alone; `STD`, `R13` and `R7` show their code label followed by the rate in force today, resolved from the dated `VatRate` rows. The label never comes from the rate alone: after a dated change two codes can share a rate (e.g. `R13` raised to 1900), and a rate-only list would show two « 19 % » entries. The code label texts are to be written and reviewed with the resource files (none exists yet). Editing a product keeps its current code; changing it is a `ProductEdit` action, audited with the old and new values ([[Users & Roles]], Permission matrix).<br>**A code hidden by a release** *(decided by the product owner, 2026-12-06)*: a product keeps its code until a user changes it; a hidden code is never offered for a new choice, on creation or on a change.<br>**Known gap (named compromise):** nothing tells the Manager which products still carry a hidden code. **Real fix:** a list of those products on the Product management screen, specified in the Sprint 3 spec (PROD prefix). | Given a new product, when the form opens, then no VAT code is selected. Given the Manager saves without choosing one, then saving is refused with « Choisissez le code TVA du produit. » and nothing is written. Given « Exonéré » is chosen, then the product is saved with `EXEMPT`. Given `STD` at 1900 and `R13` at 1300 today, then the picker shows « Exonéré » and three entries, each its code label with « 19 % », « 13 % » or « 7 % », and no two entries read alike; given `R13` raised to 1900, then the `STD` and `R13` entries both show « 19 % » and still differ by their code label. Given a catalogue row without a VAT code (when import exists), then the row is not created with a default. Given a product on a code that a release hides, then the product keeps that code and is still saved and sold with it, the code shows as its current value when the product is edited, and it is not in the list a user chooses from; once changed to another code, the hidden code can't be chosen again. | Product owner decisions, 2026-12-06 (no default; hidden-code rule, option (a) of the former open question). Why no default: a grocery sells mostly **exempt** food at retail and **taxable** non-food (VAT Code art. 1 §II 11 and art. 7, ✅ DGELF; reading 🟡; [[Legal & Fiscal Compliance]], R3; Q24, Q30). Any default is wrong for one of the two halves of the catalogue, and a wrong code silently misstates the VAT on every ticket and Z. Domain side: a product's VAT is required and set explicitly, because `default(VatRate)` can't tell "unset" from "exempt" ([[Sprint Plan]], Sprints, row 1). [[Data Model]], Catalogue, `Product` (`VatCode`). Labels per code, the hidden-code rule and unknown codes refused: ADR-013 §4, "Rules of the set" (proposed). | Product management (to do, Sprint 3) | `PROD001_ADR013_Product_requires_explicit_vat_code` (one domain test citing both IDs; the architect uses the same name in ADR-013), `PROD001_New_product_form_has_no_vat_code_selected` (bUnit), `PROD001_Vat_picker_shows_code_label_and_todays_rate` (bUnit), `PROD001_Hidden_vat_code_kept_but_not_offered` | MVP | draft |

## Features
- [ ] 

## Business rules
- see [[Business Rules]]

## Data involved
- see [[Data Model]]

## Open questions
- *Closed 2026-12-06 (product owner): a code hidden by a release.* Decided (a): the product keeps its code until a user changes it, and the hidden code is never offered for a new choice (PROD-001). Rejected (b), blocking sales of a product on a hidden code until a Manager picks a new one: a code leaves the law through a Finance Law that also sets a date, and that date belongs to the rate data (ADR-013 §4), not to the product, so blocking at a release would stop a till over a code whose rate may still be in force. Named gap: nothing lists the products still carrying a hidden code; real fix: that list on the Product management screen, specified in Sprint 3.
- *2026-12-06:* the picker labels come from the resource files, one per code (PROD-001); the FR + EN texts for `STD`, `R13` and `R7` don't exist yet and need writing and review before Sprint 3 (ux-designer for wording; accountant if an official name is wanted).
- Which codes a grocery's non-food items take (ordinary soap 7 %, butane 13 % or exempt, others 19 %): accountant Q30. The till doesn't suggest a code from the product's name or category.
