---
status: accepted
updated: 2026-12-07
---
# MVP Scope

> The smallest product a real **grocery / supérette** can use for a full day of business ([[ADR-006 First business type - grocery and superette]]).
> **Accepted by the product owner on 2026-12-03, "for now".** The interviews ([[Interview guide]]) may still move items between the two lists; any change is agreed with the product owner and dated here.

## In scope (MVP)
- [ ] **Products:** name, barcode, price, VAT code (*2026-12-06:* a required choice, nothing pre-filled, PROD-001), sold by **unit** or by **weight** (price per kg)
- [ ] **Checkout:** scan a barcode, search by name, tap a quick key for common loose items, change quantity, remove a line before payment
- [ ] **Weighed items:** read barcodes with the weight or price embedded (scale labels); read live weight from a checkout scale
- [ ] **Discount** on a line or on the ticket, with a permission
- [ ] **Payment:** cash with change; card recorded manually (no terminal integration)
- [ ] **Receipt** printed on the ticket printer (FR / EN)
- [ ] **Refund** of a paid ticket by a new reversing ticket (BR-001); no edits or deletes
- [ ] **Register session:** opening float, cash in/out, closing count, **Z report** (BR-002)
- [ ] **Stock** as movements (ADR-005): sales decrease it, receipts of goods increase it; negative stock is allowed with a warning
- [ ] **Stock adjustment** (manager, audited): one movement type that covers opening stock and stock counts *(added 2026-12-03, Team review decision 12)*
- [ ] **Goods receipt (purchase entry) screen:** product, quantity, optional cost price; creates stock movements *(added 2026-12-03, interview 01)*
- [ ] **Low-stock alerts:** minimum quantity per product, plus a "to reorder" list *(added 2026-12-03, interview 01)*
- [ ] **Stock list:** the active products with their stock and minimum, no cost price, « non compté » for a product not yet counted; Cashier and Manager (`StockView`) *(added 2026-12-07, product owner, [[Products & Inventory]] STOCK-004, decision 10)*
- [ ] **Users:** cashier and manager roles, PIN login
- [ ] **Back office inside the till** for a single offline shop (ADR-002): products, prices, users, the Z report history
- [ ] **Works fully offline**, with a local SQLite database and a backup
- **Compromise: one till per shop** *(decided 2026-12-03)*. Each till has its own database, there's no server in the MVP, and the back office runs inside the till. So two tills in one shop would have two catalogues and couldn't refund each other's tickets.
  - The pilot shop must have one till.
  - **Real fix:** the server and sync phase (ADR-002, ADR-005).
  - **Trigger:** interviews 02–03 show target shops with 2 or more tills. They ask the number of tills (a mandatory field).

## Out of scope (later)
- [ ] Multi-store sync and the central back office (designed in, built after v1)
- [ ] Card terminal integration
- [ ] Customer credit book (*carnet*) and loyalty: **ask in interviews**, it may move into the MVP
- [ ] Supplier orders and purchase invoices
- [ ] Invoices from the till (any customer who asks) and e-invoicing (El Fatoora). *2026-12-06:* the pilot uses a **numbered paper invoice book**, a named compromise (decided 2026-12-06, confirmed 2026-12-07 after the overnight wait): see "Invoice on request (2026-12-06)" below
- [ ] **Network label scale (Wi-Fi) PLU push**: after the first pilot *(moved 2026-12-03, Team review decision 5: n = 0, protocol risk)*
- [ ] Customer display
- [ ] **Previous goods receipts** (read-only list): *moved 2026-12-07 (product owner, [[Products & Inventory]] STOCK-016, decision 11)*; a wrong receipt is corrected by a stock count. [[Feature Backlog]], with its trigger
- [ ] Cash drawer and catalogue CSV import: **decide after interviews 02–03** (Team review decision 12)
- [ ] Training mode *(Team review decision 11)*
- [ ] Arabic UI (ADR-004)
- [ ] NACEF fiscal module, cafés and restaurants (phase 2). *2026-12-06 (product owner):* until the accountant answers, a shop with on-site consumption, present or planned (Q1b, Q2), or attached to the DGE or a DME, or a foreign-brand franchisee (ticket duty, Q6), is not signed up: [[Shop sign-up checklist]], rows 2 and 4

## Changes from interviews
| Change | Why (evidence) | Status |
|---|---|---|
| Goods receipt (purchase entry) screen | Interview 01: top pain is "nowhere to enter my purchases" | ✅ accepted 2026-12-03, in scope above |
| Low-stock alerts | Interview 01: "no stock alerts" | ✅ accepted 2026-12-03, in scope above |
| Move the **customer credit book (*carnet*)** into the MVP | Interview 01: sells on credit | proposed. **Wait for 2 more interviews** before deciding |
| Label-scale PLU push moved out of the MVP, to after the first pilot | No scale seen in any interview (n = 0); protocol documentation risk (ADR-008) | ✅ accepted 2026-12-03 (Team review decision 5) |
| Stock adjustment added (opening stock, counts) | Without opening stock, low-stock alerts are wrong from day one (Team review #35) | ✅ accepted 2026-12-03 (Team review decision 12) |
| Stock list added (STOCK-004) | Not from an interview: `StockView` already grants "stock levels" to both roles ([[Users & Roles]], Permission matrix), and it is the only place a product « non compté » shows ([[Products & Inventory]], STOCK-003). Evidence of the need: n = 0 | ✅ agreed 2026-12-07 (product owner, [[Products & Inventory]] decision 10) |
| Previous goods receipts (STOCK-016) left out, to the backlog | Never in the list above; written in the [[Products & Inventory]] spec, then moved out. Evidence of the need: n = 0 | ✅ agreed 2026-12-07 (product owner, [[Products & Inventory]] decision 11) |
| Move the **cash drawer** into the MVP (catalogue import unchanged) | Shop 01 bought a drawer (n = 1, 2026-12-05); low cost through the printer | **proposed, conditional** 2026-12-05: only if an RJ11 drawer used daily on an ESC/POS receipt printer is seen. See "Proposed change 2026-12-05" below |

## MVP acceptance scenario
1. Open the register (cash float)
2. Sell items (scan, weigh, tap), apply a discount
3. Take payment (cash, card recorded), print the receipt
4. Refund a ticket
5. Close the register, producing the Z report

## Proposed change 2026-12-05 (status: proposed; accepted only after an overnight wait and a review)
**Conditional proposal: move the cash drawer into the MVP, only if the evidence below is confirmed.** Nothing above changes until the product owner accepts it, after an overnight wait and a reviewer pass (CLAUDE.md, scope decisions). The accepted lines stay as written; the list at the end of this section shows what would change.

### Condition (all three, seen on site)
The drawer enters the MVP only if the next shop 01 visit, or interview 02 or 03, shows:
1. a drawer connected by **RJ11** to the printer;
2. **used daily**;
3. on an **ESC/POS receipt printer**. Shop 01's printer may be a label printer (« ressemble au modèle Zebra », record, « Matériel »); the kick doesn't apply to one.

**Otherwise it stays out:** a USB-triggered drawer, a drawer not connected, or a label printer keeps the drawer on the [[Feature Backlog]] (C). **Trigger:** a shop in interviews 02–03 or the pilot shows an RJ11 drawer used daily on an ESC/POS receipt printer. Even when the condition is met at shop 01 only, that is n = 1: Team review #38 asks for ≥ 2 of 3 shops, so the product owner accepts it as a named exception, not as evidence-backed.

### Evidence
- **Shop 01 (n = 1):** « Il a acheté du **matériel chinois** pour le **lecteur de codes-barres** et le **tiroir-caisse**. » ([[2026-12-03 Entretien 01 - epicerie]], "Ajout 2026-12-05", reported by the product owner, not seen on site).
- **Unknown:** the drawer's brand; whether it is in daily use; **how it is connected** (to the printer's RJ11 port, by USB, or not at all). The 2026-12-03 hardware list (record, « Matériel ») did not mention a drawer. Questions added to the [[Interview guide]].
- **Weak point, stated plainly:** Team review #38 asks for ≥ 2 of 3 shops before an interview-driven item enters the MVP. This is n = 1. The case rests on the **low cost** below and on the design already being in place (Team review #37: four agents found the drawer designed in; [[ADR-008 Hardware abstraction]], Context and §1, `IReceiptPrinter` row; `OpenDrawer` in [[ADR-012 Users roles and permissions]] §2, register actions, and [[Users & Roles]]), not on strong evidence.

### Cost (what the MVP would gain)
- **How it opens:** through the receipt printer's **RJ11 drawer port**, with one ESC/POS command, `ESC p` (pin and pulse times are parameters). `ESC p` is documented for **Epson only** ([Epson ESC/POS reference](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/index.html), A, not opened in this run); on Chinese clones (Xprinter, RP80, SP-POS894) it is **unconfirmed**. The Sprint 2 printer spike must test it on the shop's printer or its closest clone. No new device driver and no new transport: the bytes go over the printer's existing transport.
- **One till setting:** drawer present, yes/no (UI text from the resource files, e.g. « Tiroir-caisse branché sur l'imprimante : oui / non »). "No" hides the action and sends nothing.
- **When it opens:**
  1. on a **cash payment**, after the sale is committed (ADR-008 §3: a device failure never blocks or rolls back a paid sale); part of `Sale`, no extra audit entry;
  2. on a **Manager "open drawer" action** without a sale: `OpenDrawer` (cashier needs a manager override, audited when it happens, as already designed in [[Users & Roles]]).
  - A card-only payment doesn't open it. A **mixed cash + card payment** opens it once, when the sale is committed, because cash goes in (or change comes out). Rule: the drawer opens if the payment has any cash part.
- **Failure:** if the kick can't be sent (printer offline or in error), the sale stays paid and the till shows the printer-error message « Imprimante indisponible : tiroir non ouvert » with the existing reprint offer (ADR-008 §3); the manager can use "open drawer" once the printer is back. A kick sent without error is assumed to have opened the drawer: there is no drawer-open sensing in the MVP, so a jammed or unplugged drawer is not detected.
- **Draft acceptance criteria** (IDs assigned in the Hardware module spec if accepted):
  - *Given* the drawer setting is "yes", *when* a payment with a cash part (cash only, or cash + card) is committed, *then* the till sends the drawer-kick command once, after the ticket is saved.
  - *Given* the drawer setting is "yes" and the printer is offline, *when* a cash payment is committed, *then* the ticket stays paid and « Imprimante indisponible : tiroir non ouvert » is shown.
  - *Given* the drawer setting is "no", *when* any payment is committed, *then* no drawer command is sent and "open drawer" is not shown.
  - *Given* a cashier, *when* they choose "open drawer", *then* a manager PIN is required and one audit entry records who opened it, who approved, and when.

### Consequence
- **The chosen printer must have a drawer port.** Confirmed (*extract*, unverified on a device) on the Epson TM-T20III, the RP80 and the SP-POS894; **not confirmed** on the Xprinter XP-T80A / XP-K200 ([[Hardware market options (Tunisia)]], Options worth keeping, a. Receipt printers, "Drawer port"). The printer profile would gain drawer fields.
- If shop 01's drawer turns out to be USB-triggered or not connected to the printer, this design doesn't drive it, and the condition above keeps it out (risks below).

### Risks
| Risk | Effect | Mitigation |
|---|---|---|
| Shop 01's printer is a **label printer** (record, « Matériel »: « ressemble au modèle Zebra ») | No RJ11 kick; the pilot would need a new receipt printer anyway | Condition 3; the visit prints the self-test page ([[Interview guide]]) |
| The drawer is **USB-triggered** or not connected | `ESC p` doesn't reach it | Condition 1; stays on the backlog |
| `ESC p` **unconfirmed on Chinese clones** | Kick silently ignored on the pilot printer | Sprint 2 spike on the shop's model or closest clone |
| **Drawer voltage** (24 V on the RP80 and SP-POS894 per manual copies, C) differs from the drawer's | Drawer doesn't open, or damage | Check the drawer's plate at the visit |
| **n = 1** | MVP grows on one shop's purchase, against Team review #38 | Conditional proposal; PO names the exception if accepted |
| No drawer-open sensing | A drawer left open or jammed goes unnoticed | Accepted limit of the MVP; sensing (`DLE EOT`) only if a pilot asks |

### What it reverses
- **Team review decision 12, for the drawer only** ("decide import and drawer after interviews 02–03", [[Team review 2026-12-03]], "Decisions for the product owner", row 12). **Catalogue CSV import stays as decided:** after interviews 02–03.

### Lines that would change if accepted (not edited now)
| Note | Where (section) | Change | Owner |
|---|---|---|---|
| This note | Out of scope, "Cash drawer and catalogue CSV import" | Drawer moves to In scope; import stays | product-analyst |
| This note | Acceptance scenario step 3 | "the drawer opens on cash" | product-analyst |
| [[Feature Backlog]] | "Catalogue CSV import and cash drawer" row | Drawer removed from the row | product-analyst |
| [[Users & Roles]] | `OpenDrawer` ⏸ | Remove ⏸ | product-analyst |
| [[ADR-008 Hardware abstraction]] | §1, `IReceiptPrinter` row; §3; §5, simulators bullet | Dated note: the drawer-kick operation on `IReceiptPrinter` (already named in the §1 table: "opens the cash drawer") with its parameters and failure rule; the printer **simulator** records each kick; the "drawer present" till setting in §5 | architect |
| [[ADR-013 Shop fiscal settings]] | §2c, Printer profile, "There are no drawer fields" | Printer profile gains drawer fields | architect |
| [[Architecture Overview]] | Context (C4 level 1), the cash drawer node of the diagram ("decided after interviews 02-03", dashed as `later`); Not in the MVP (shown dashed or absent), "Cash drawer" | Drawer no longer "later" | architect |
| [[Sale finalisation]] | Open points, 3 "Cash drawer kick" | Kick after a cash payment becomes a step, after the commit | architect |
| [[Hardware market options (Tunisia)]] | Options worth keeping, a. Receipt printers, "Drawer port" ("the drawer is out of the MVP"); Gaps for sprint kickoffs, printer profile fields row ("no drawer fields") | Remove "no drawer fields" and "out of the MVP" | architect |
| [[Open Questions]] | Still open, "Other hardware: cash drawer, customer display, touch screen?" | Drawer part answered | lead |

**Open point for the product owner:** should a **cash refund** and a **cash in/out** also open the drawer, as part of their own audited action (like the cash payment)? Recommendation: yes; otherwise each one needs a second, separate "open drawer" override.

## Invoice on request (2026-12-06)
**Decided 2026-12-06; confirmed 2026-12-07 after the overnight wait** and the reviewer's second opinion (product owner, "yes to all": [[Acceptance 2026-12-07 - ADR-013 and ADR-014]], item P.1). A fiscal scope choice, hence the wait (CLAUDE.md, Decisions). A scope boundary, not a new MVP item.
- **The law:** « Le détaillant ou prestataire de service est tenu de délivrer la facture à tout consommateur qui en fait la demande » (law 2015-36 art. 29, ✅; [[Legal & Fiscal Compliance]], Research round 2026-12-06, R2). So every shop needs an answer when a customer asks, not only shops with professional customers.
- **Named compromise for the pilot:** the shop uses its **numbered paper invoice book**. Each paper invoice cites the **ticket number** printed on the receipt (RCPT-011). The till prints no invoice in the MVP.
- **What the compromise costs:**
  - the till doesn't know which tickets were invoiced, so the Z can't set them apart from the sales under the daily global invoice (VAT Code art. 18 II, ✅ DGELF, R8; Q26d). The accountant matches the paper invoices to tickets by number;
  - the shop must own a numbered book. Shop 01 issues no invoices to professionals and « ne sait pas comment » ([[2026-12-03 Entretien 01 - epicerie]], « Clôture, TVA, factures », n = 1), so it may have none. Checked at sign-up ([[Shop sign-up checklist]]).
- **Real fix:** "Invoice from a ticket" in the till: an append-only `Invoice` record linked to its tickets, in its own uninterrupted series (VAT Code art. 18 III, ✅ DGELF). [[Feature Backlog]], priority M, with its own fiscal ADR.
- **Trigger:** **before the first shop after the pilot.**
- **Still unknown:** the mentions of an invoice to a consumer (Q28a), any stamp on it (Q28b, Q7), and the commerce arrêté that makes invoices compulsory above an amount (Q28c).
