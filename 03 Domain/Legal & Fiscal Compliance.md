---
status: draft
---
# Legal & Fiscal Compliance

> 🇹🇳 First market: **Tunisia**.
> ⚠️ Every point below must be **verified** with a Tunisian accountant or the latest Finance Law (*Loi de finances*, updated every year) before it drives the design.

## Tunisia — points to verify
### Currency
- **Tunisian dinar (TND) = 1000 millimes** → amounts have **3 decimals** (e.g. 12.350 TND). Affects the database, calculations, rounding and receipts.

### VAT (TVA)
- Several rates (standard 19%, reduced 13% and 7% — **verify current rates**). Rates must be configurable, never hard-coded.

### Invoices and receipts
- Mandatory mentions: business tax ID (*matricule fiscal*), etc. — list to complete.
- **Fiscal stamp (*timbre fiscal*)** on invoices — verify amount and when it applies.
- Ticket vs invoice: when is a full invoice required (B2B customers)?

### Electronic invoicing
- Tunisian e-invoicing via **TTN (Tunisie TradeNet) / El Fatoora**, TEIF format with electronic signature — mandatory for some sectors, being extended. Verify whether it concerns our users.

### Cash register obligations — 🎯 Discovery exit criterion
- Verify whether some sectors (cafés, restaurants…) must use **approved / connected cash register systems** and what the approval process is.

### Personal data
- Tunisian data protection law (2004) and authority **INPDP** — applies to customer files and loyalty programs.

## Design consequences (regardless of country)
- Paid sales are never modified or deleted — corrections go through refunds ([[Business Rules]] BR-001)
- Full audit log of sensitive actions
- Tax rules configurable per country → keeps the door open to other markets later (France would require NF525 certification)
