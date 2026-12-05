---
status: accepted
updated: 2026-12-05
---
# MVP Scope

> The smallest product a real **grocery / supérette** can use for a full day of business ([[ADR-006 First business type - grocery and superette]]).
> **Accepted by the product owner on 2026-12-03, "for now".** The interviews ([[Interview guide]]) may still move items between the two lists; any change is agreed with the product owner and dated here.

## In scope (MVP)
- [ ] **Products:** name, barcode, price, VAT rate, sold by **unit** or by **weight** (price per kg)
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
- [ ] B2B invoices and e-invoicing (El Fatoora)
- [ ] **Network label scale (Wi-Fi) PLU push**: after the first pilot *(moved 2026-12-03, Team review decision 5: n = 0, protocol risk)*
- [ ] Customer display
- [ ] Cash drawer and catalogue CSV import: **decide after interviews 02–03** (Team review decision 12)
- [ ] Training mode *(Team review decision 11)*
- [ ] Arabic UI (ADR-004)
- [ ] NACEF fiscal module, cafés and restaurants (phase 2)

## Changes from interviews
| Change | Why (evidence) | Status |
|---|---|---|
| Goods receipt (purchase entry) screen | Interview 01: top pain is "nowhere to enter my purchases" | ✅ accepted 2026-12-03, in scope above |
| Low-stock alerts | Interview 01: "no stock alerts" | ✅ accepted 2026-12-03, in scope above |
| Move the **customer credit book (*carnet*)** into the MVP | Interview 01: sells on credit | proposed. **Wait for 2 more interviews** before deciding |
| Label-scale PLU push moved out of the MVP, to after the first pilot | No scale seen in any interview (n = 0); protocol documentation risk (ADR-008) | ✅ accepted 2026-12-03 (Team review decision 5) |
| Stock adjustment added (opening stock, counts) | Without opening stock, low-stock alerts are wrong from day one (Team review #35) | ✅ accepted 2026-12-03 (Team review decision 12) |
| Move the **cash drawer** into the MVP (catalogue import unchanged) | Shop 01 bought a drawer (n = 1, 2026-12-05); low cost through the printer | **proposed** 2026-12-05. See "Proposed change 2026-12-05" below |

## MVP acceptance scenario
1. Open the register (cash float)
2. Sell items (scan, weigh, tap), apply a discount
3. Take payment (cash, card recorded), print the receipt
4. Refund a ticket
5. Close the register, producing the Z report

## Proposed change 2026-12-05 (status: proposed; accepted only after an overnight wait and a review)
**Proposal: move the cash drawer into the MVP.** Nothing above changes until the product owner accepts it, after an overnight wait and a reviewer pass (CLAUDE.md, scope decisions). The accepted lines stay as written; the list at the end of this section shows what would change.

### Evidence
- **Shop 01 (n = 1):** « Il a acheté du **matériel chinois** pour le **lecteur de codes-barres** et le **tiroir-caisse**. » ([[2026-12-03 Entretien 01 - epicerie]], "Ajout 2026-12-05", reported by the product owner, not seen on site).
- **Unknown:** the drawer's brand; whether it is in daily use; **how it is connected** (to the printer's RJ11 port, by USB, or not at all). The 2026-12-03 hardware list (record l.11–14) did not mention a drawer. Questions added to the [[Interview guide]].
- **Weak point, stated plainly:** Team review #38 asks for ≥ 2 of 3 shops before an interview-driven item enters the MVP. This is n = 1. The case rests on the **low cost** below and on the design already being in place (Team review #37: four agents found the drawer designed in; [[ADR-008 Hardware abstraction]] l.9 and l.21; `OpenDrawer` in [[ADR-012 Users roles and permissions]] l.53 and [[Users & Roles]]), not on strong evidence.

### Cost (what the MVP would gain)
- **How it opens:** through the receipt printer's **RJ11 drawer port**, with one ESC/POS command, `ESC p` (pin and pulse times are parameters; values to confirm in the Sprint 2 printer spike with the [Epson ESC/POS reference](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/index.html)). No new device driver and no new transport: the bytes go over the printer's existing transport.
- **One till setting:** drawer present, yes/no (UI text from the resource files, e.g. « Tiroir-caisse branché sur l'imprimante : oui / non »). "No" hides the action and sends nothing.
- **When it opens:**
  1. on a **cash payment**, after the sale is committed (ADR-008 §3: a device failure never blocks or rolls back a paid sale); part of `Sale`, no extra audit entry;
  2. on a **Manager "open drawer" action** without a sale: `OpenDrawer` (cashier needs a manager override, audited when it happens, as already designed in [[Users & Roles]]).
  - Card payments don't open it.
- **Failure:** if the kick fails (printer offline), the sale stays paid; the till shows the problem, and the manager can use "open drawer". No drawer-open sensing in the MVP.
- **Draft acceptance criteria** (IDs assigned in the Hardware module spec if accepted):
  - *Given* the drawer setting is "yes", *when* a cash payment is committed, *then* the till sends the drawer-kick command once, after the ticket is saved.
  - *Given* the drawer setting is "no", *when* any payment is committed, *then* no drawer command is sent and "open drawer" is not shown.
  - *Given* a cashier, *when* they choose "open drawer", *then* a manager PIN is required and one audit entry records who opened it, who approved, and when.

### Consequence
- **The chosen printer must have a drawer port.** Confirmed (*extract*, unverified on a device) on the Epson TM-T20III, the RP80 and the SP-POS894; **not confirmed** on the Xprinter XP-T80A / XP-K200 ([[Hardware market options (Tunisia)]] l.34). The printer profile would gain drawer fields.
- If shop 01's drawer turns out to be USB-triggered or not connected to the printer, this design doesn't drive it: the visit must check (risk below).

### What it reverses
- **Team review decision 12, for the drawer only** ("decide import and drawer after interviews 02–03", [[Team review 2026-12-03]] l.190). **Catalogue CSV import stays as decided:** after interviews 02–03.

### Lines that would change if accepted (not edited now)
| Note | Line | Change | Owner |
|---|---|---|---|
| This note | Out of scope, "Cash drawer and catalogue CSV import" | Drawer moves to In scope; import stays | product-analyst |
| This note | Acceptance scenario step 3 | "the drawer opens on cash" | product-analyst |
| [[Feature Backlog]] | "Catalogue CSV import and cash drawer" row | Drawer removed from the row | product-analyst |
| [[Users & Roles]] | `OpenDrawer` ⏸ | Remove ⏸ | product-analyst |
| [[ADR-008 Hardware abstraction]] | §1 l.21, §3, §5 l.47 | Dated note: the drawer-kick operation on `IReceiptPrinter` (already named at l.21) with its parameters and failure rule; the printer **simulator** records each kick; the "drawer present" till setting in §5 | architect |
| [[ADR-013 Shop fiscal settings]] | l.72 "no drawer fields" | Printer profile gains drawer fields | architect |
| [[Architecture Overview]] | l.44, l.146 | Drawer no longer "later" | architect |
| [[Sale finalisation]] | l.201 | Kick after a cash payment becomes a step, after the commit | architect |
| [[Hardware market options (Tunisia)]] | l.34, l.146 | Remove "no drawer fields" | architect |
| [[Open Questions]] | l.26 | Drawer part answered | lead |

**Open point for the product owner:** should a **cash refund** and a **cash in/out** also open the drawer, as part of their own audited action (like the cash payment)? Recommendation: yes; otherwise each one needs a second, separate "open drawer" override.
