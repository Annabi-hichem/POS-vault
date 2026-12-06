---
status: idea
type: module
---
# Cash Register & Shifts

## Purpose
Open/close register, cash float, cash in/out, X and Z reports, cash count and variances.

## Inputs for Sprint 6 (added 2026-12-07)
> The module spec (Z layout and wording) is written for Sprint 6. These accepted decisions must be in it:
- **[[ADR-014 Cash rounding]] §8:** the Z line « Arrondi espèces » (`Z.Payment.Rounding`, text approved 2026-12-07) prints −Σ `CashRounding.Amount`, **always signed**, like the receipt's « Arrondi » (session example: « Arrondi espèces -0,004 »).
- **ADR-014 §9:** expected cash = opening float + Σ `Cash.Amount` (the cash kept, sales and refunds) + Σ `CashMovement.Amount` (signed). The tested identity, on stored values: Σ cash + Σ card + Σ `CashRounding` = net sales. The VAT lines, net sales and perpetual totals (BR-010) don't change with rounding. Test `BR014_Z_rounding_line_and_identity`.
- **[[Data Model]]:** `ZReportPaymentLine` (a `CashRounding` line when not 0; the stored per-method lines sum to net sales) and `ZReport.CashExpected` (formula above).
- **[[ADR-013 Shop fiscal settings]] §4:** the VAT code tags, and the fixed code order `STD`, `R13`, `R7`, `EXEMPT` for rows that share a rate. **Since decision V.1 (2026-12-06) they apply to the Z only**: the receipt groups by rate and prints no tag ([[Receipts & Printing]] RCPT-040). The Z keeps one line per code and rate (`ZReportVatLine`). Labels and tags: [[Legal & Fiscal Compliance]], "VAT code labels (2026-12-06)".
- **BR-014** (cash settled to 10 millimes; text from ADR-014 §11).
- **ADR-014 compromise C1**, only when its trigger fires: per-cashier count and sum of `CashRounding` rows on the X and Z ([[Feature Backlog]], "Cash rounding per cashier").
- Already listed elsewhere: voids per user (USER-055); the `XReport` and `ZReport` Cashier cells ([[Users & Roles]], open question 10); the Z print reuses RCPT-002, 010, 080–082 ([[Receipts & Printing]], Out of scope, "Z report print").

## Requirement placeholders
| Placeholder | Requirement (to specify) | Source | Sprint | Status |
|---|---|---|---|---|
| Shop settings and first-run fiscal setup *(ID given when the spec is written)* | A **Shop settings** screen (« Paramètres du magasin », Manager only, `Settings` action, audited) and the **first-run setup** that create and version the `StoreFiscalProfile`: receipt details (A8 mandatory fields), the tax regime (an explicit choice, no default), and the dated VAT rate entry with ADR-013 §4's guardrails (future date only, insert-only, law reference required, audited, confirmation « prend effet le {date} à 00:00 »). A change applies from the next session, with « S'applique à partir de la prochaine session. La session en cours a été ouverte le {date}. » **Sprint 1 uses a domain-only builder for the profile, with no screen.** Screens: the ux-designer adds them to the screen inventory. | [[ADR-013 Shop fiscal settings]] §4 ("Gap: no screen holds this today"), §5, follow-up 10 (accepted 2026-12-07); BR-012, BR-013 (module Cash Register in [[Business Rules]]); tests `BR012_A8_Session_refused_until_mandatory_receipt_fields_set`, `ADR013_First_run_requires_explicit_regime` and the `ADR013_VatRate_*` tests of ADR-013 §6 | 3 (screens); 1 (domain builder) | placeholder |

## Features
- [ ] 

## Business rules
- see [[Business Rules]]

## Data involved
- see [[Data Model]]

## Open questions
- 
