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
- [ ] **Network label scale (Wi-Fi):** push products and prices (PLU) to **one** scale brand, chosen from the interviews; re-sent on every price change
- [ ] **Discount** on a line or on the ticket, with a permission
- [ ] **Payment:** cash with change; card recorded manually (no terminal integration)
- [ ] **Receipt** printed on the ticket printer (FR / EN)
- [ ] **Refund** of a paid ticket by a new reversing ticket (BR-001); no edits or deletes
- [ ] **Register session:** opening float, cash in/out, closing count, **Z report** (BR-002)
- [ ] **Stock** as movements (ADR-005): sales decrease it, receipts of goods increase it; negative stock is allowed with a warning
- [ ] **Goods receipt (purchase entry) screen:** product, quantity, optional cost price; creates stock movements *(added 2026-12-03, interview 01)*
- [ ] **Low-stock alerts:** minimum quantity per product, plus a "to reorder" list *(added 2026-12-03, interview 01)*
- [ ] **Users:** cashier and manager roles, PIN login
- [ ] **Back office inside the till** for a single offline shop (ADR-002): products, prices, users, the Z report history
- [ ] **Works fully offline**, with a local SQLite database and a backup

## Out of scope (later)
- [ ] Multi-store sync and the central back office (designed in, built after v1)
- [ ] Card terminal integration
- [ ] Customer credit book (*carnet*) and loyalty: **ask in interviews**, it may move into the MVP
- [ ] Supplier orders and purchase invoices
- [ ] B2B invoices and e-invoicing (El Fatoora)
- [ ] Customer display, cash drawer (likely cheap to add: check in interviews)
- [ ] Arabic UI (ADR-004)
- [ ] NACEF fiscal module, cafés and restaurants (phase 2)

## Changes from interviews
| Change | Why (evidence) | Status |
|---|---|---|
| Goods receipt (purchase entry) screen | Interview 01: top pain is "nowhere to enter my purchases" | ✅ accepted 2026-12-03, in scope above |
| Low-stock alerts | Interview 01: "no stock alerts" | ✅ accepted 2026-12-03, in scope above |
| Move the **customer credit book (*carnet*)** into the MVP | Interview 01: sells on credit | proposed. **Wait for 2 more interviews** before deciding |

## MVP acceptance scenario
1. Open the register (cash float)
2. Sell items (scan, weigh, tap), apply a discount
3. Take payment (cash, card recorded), print the receipt
4. Refund a ticket
5. Close the register, producing the Z report
