---
status: draft
---
# Target Users

## Business segment — ✅ Dynamic
The POS is **not tied to one trade**: the business type is a configuration choice, which turns features on or off.

| Business type | Typical features switched on |
|---|---|
| Retail shop (clothing, grocery, convenience) | Barcodes, variants (size/color), stock |
| Restaurant / café | Tables, kitchen tickets, modifiers |
| Bakery / butcher / food-to-go | Electronic scale, weighed items, fast checkout |
| Services (salon, repair) | Services without stock, appointments |

> ✅ **v1 focus: grocery / supérette**: food retail by unit (barcode) and by weight (scale), no on-site consumption. Butchers and greengrocers are covered by the same features. See [[ADR-006 First business type - grocery and superette]]. Cafés and restaurants are a phase 2 market, because they need NACEF homologation.

## Personas
### Owner / manager
- Goals: revenue visibility, stock control, compliance, low cost
- Uses: back office, reports, product setup

### Cashier
- Goals: fast checkout, few clicks, no errors, easy refunds
- Uses: checkout screen all day, often on touch screen

### Accountant (external)
- Goals: clean exports, daily closing reports, VAT breakdown
