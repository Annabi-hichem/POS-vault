---
status: draft
created: 2026-12-06
updated: 2026-12-08
---
# Shop sign-up checklist

> **What it is:** the questions to settle **before a shop gets the till** (the pilot, then every customer), and what each answer means for us. It is not an interview: interviews ([[Interview guide]]) collect evidence; this list decides whether a shop is in scope and gathers what first-run setup needs.
> **Why now:** the product owner's decisions of 2026-12-06 on on-site consumption and on the ticket duty, which no other note asked a shop ([[Legal & Fiscal Compliance]], "Product owner decisions 2026-12-06", item 7).
> **Changed 2026-12-06 (second pass):** row 2 is now a **product owner decision**, no longer a compliance recommendation; the company phase of the NACEF arrêté is stated as already in force; new row 4 (DGE, DME, franchise; ticket duty). Rows 4–7 became 5–8.
> **Changed 2026-12-08:** row 6 no longer asks for an RC number (product owner decision: register field removed, option (b)).
> Questions to the shop are in French; record the answers word for word in the shop's note in `08 Meetings/`, with the date and who answered.

## 1. In scope or not (any "out" stops the sign-up)
| # | Question to the shop | Out of scope when | Why (evidence) |
|---|---|---|---|
| 1 | « Que vendez-vous principalement ? Vendez-vous au poids ? » | Not food retail sold by unit and by weight | v1 is grocery and supérette ([[ADR-006 First business type - grocery and superette]]) |
| 2 | « Vos clients mangent-ils ou boivent-ils sur place : places assises, comptoir où l'on consomme debout, coin café ? Prévoyez-vous d'en ajouter ? » | **Yes, today or planned.** The shop may need a NACEF-approved till, which we don't have. **Product owner decision, 2026-12-06:** out of scope until the accountant answers Q1b and Q2 | NACEF covers businesses that sell prepared or ready-to-eat food or drink **and** offer on-site consumption, « à titre principale ou secondaire » (arrêté of 14/10/2025 art. 1, JORT n° 125, ✅; decree 2019-1126 art. 1, ✅ DGI copy). A supérette with a coffee corner can be inside. Where "on site" starts (two chairs? a standing shelf?) is not defined (⚠️, accountant Q1b, Q2), so **any yes is out**; we don't judge the edge ourselves. **"Planned" counts:** a corner added after sign-up would need a NACEF till we can't supply. **The company phase is already in force:** « les autres personnes morales » since **1/7/2026** (arrêté art. 2), so a company-run shop with such a corner would need a NACEF till today. Individuals follow on 1/7/2027 (régime réel, monthly filer) or 1/7/2028 (all others) ([[Legal & Fiscal Compliance]], Research round 2026-12-06, R1, and "What this changes for the product", item 7) |
| 3 | « Combien de caisses avez-vous, ou prévoyez-vous ? » | Two or more tills | One till per shop in the MVP, a named compromise ([[MVP Scope]], In scope, "Compromise: one till per shop"): two tills would have two catalogues and couldn't refund each other's tickets |
| 4 | « Êtes-vous rattaché à la DGE ou à une DME, ou franchisé d'une enseigne étrangère ? » | **Yes.** **Product owner decision, 2026-12-06:** out of scope until the accountant answers Q6. *Proposal (product-analyst, not decided):* "doesn't know" is settled with the shop's own accountant (row 5) before sign-up, not guessed | The « droit sur les tickets de vente », 100 millimes per ticket (CDET art. 117-I-10°, ✅ copy, [[Legal & Fiscal Compliance]], R5), applies to large stores, multi-department stores under the DGE or the DME, and foreign-brand franchisees. Who bears it and whether it is printed are open (⚠️, Q6). v1 has it **off and untested** ([[ADR-010 Money VAT rounding and Z report]] §8, A5; [[Receipts & Printing]], Out of scope, "Ticket stamp line"), so the till can't serve such a shop correctly |

## 2. Needed before the first sale
| # | Question to the shop | What we do with the answer | Why (evidence) |
|---|---|---|---|
| 5 | « Êtes-vous assujetti à la TVA ? Qui est votre comptable ? » and « Vendez-vous de la bière ou d'autres boissons alcoolisées ? » | First-run setup forces the regime choice; we don't guess it. Confirm with the shop's accountant, not from our own reading | No default regime ([[ADR-013 Shop fiscal settings]] §2b, accepted 2026-12-07). Shop 01's « n'utilise pas la TVA » has an unclear meaning (n = 1). A retailer selling alcohol is VAT-liable whatever its turnover (VAT Code art. 2 III, ✅ DGELF, R3; Q25) |
| 6 | Shop name, address, matricule fiscal (and phone if any). *2026-12-08: « RC » removed from this row; no register number is collected (product owner decision, register field option (b)).* | Entered at first-run setup; no session opens without the mandatory ones | Assumption A8 (ADR-013 §2a, accepted 2026-12-07; A8 stays an assumption until Q5 and Q29a); printed on every receipt (RCPT-010). The receipt identifies the shop by its matricule fiscal only; a register line comes back in a later release only if accountant Q5d (i), (ii) asks for it ([[Legal & Fiscal Compliance]], "Trade register: RC or RNE (added 2026-12-07)") |
| 7 | « Avez-vous un carnet de factures numéroté ? » | **No → the shop gets one before the first sale.** Explain: each invoice cites the ticket number | Invoice on request is mandatory for any customer (law 2015-36 art. 29, ✅). The pilot answers it with a paper book (named compromise, decided 2026-12-06, confirmed 2026-12-07 after the overnight wait: [[MVP Scope]], "Invoice on request (2026-12-06)") |
| 8 | Hardware: receipt printer (a **receipt** printer, not a label printer), paper width, scale, scanner, drawer | Printer profile and columns at setup (no default width, RCPT-081); the scale and scanner set-up | [[Interview guide]], « Vérifications sur place »; [[Receipts & Printing]], Risks |

## Shop 01 against this list (2026-12-06)
| # | Status | Evidence |
|---|---|---|
| 1 | Épicerie, sells by unit and in bulk: **in** | [[2026-12-03 Entretien 01 - epicerie]], « Commerce », « Vente au poids » |
| 2 | **Not recorded** | Never asked; now in the [[Interview guide]] (visit checks and the interview template) |
| 3 | **Not recorded** | Interview 01, « Commerce »: « Nombre de caisses … non relevés » |
| 4 | **Not recorded** | Never asked. A neighbourhood épicerie is unlikely to be under the DGE or a franchisee, but that is an inference, not evidence (n = 0) |
| 5 | Unclear: « n'utilise pas la TVA » | Interview 01, « Ajout 2026-12-05 » |
| 6 | Not collected | — |
| 7 | Unknown; issues no invoices to professionals, « ne sait pas comment » | Interview 01, « Clôture, TVA, factures » |
| 8 | Printer may be a label printer (« ressemble au modèle Zebra ») | Interview 01, « Matériel » |
