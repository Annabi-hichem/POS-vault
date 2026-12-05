---
status: idea
---
# UI / UX Principles

- Checkout optimized for **touch** and **keyboard/scanner** — big targets, minimal clicks
- Most common action (scan → pay) in ≤ 3 interactions
- Readable from a distance, works in bright light
- Errors recoverable without a manager when possible

- **Calm colour:** neutral surfaces; colour only for meaning (main action, error, warning); no colour-coded categories (CLAUDE.md)
- Designed for **1366×768 touch**, checked at **1024×768**; must fit the screen (interview 01's current tool doesn't)

## Screen inventory (proposed 2026-12-03)
> Mockups live in `05 Design/Mockups/<Screen>/` (template **Mockup**). A screen is coded only after its mockup is **validated**.

| Screen | User / role | Sprint | Mockup version | Status |
|---|---|---|---|---|
| Checkout (scan, weigh, quick keys, discount) | Cashier | 5 | V1 (2026-12-05) | v1 to validate |
| Payment (cash with change, card recorded) | Cashier | 5 | — | to do |
| Receipt (printed layout) | Customer | 2 | V1 (2026-12-05) | v1 to validate |
| Product management (barcode, price, VAT, by weight, min. stock) | Manager | 3 | — | to do |
| Register open / cash in-out / close + Z report | Cashier, manager | 6 | — | to do |
| Goods receipt (purchase entry) | Manager | 7 | — | to do |
| Low-stock list ("to reorder") | Manager | 7 | — | to do |
| Login (PIN) and users | All / manager | 8 | — | to do |
| Device settings (printer, scanner, scales, label format) | Manager | 2–4 | — | to do |
| Backup and restore | Manager | 8 | — | to do |
