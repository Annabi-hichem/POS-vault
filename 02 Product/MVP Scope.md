---
status: accepted
updated: 2026-12-03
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

## MVP acceptance scenario
1. Open the register (cash float)
2. Sell items (scan, weigh, tap), apply a discount
3. Take payment (cash, card recorded), print the receipt
4. Refund a ticket
5. Close the register, producing the Z report
