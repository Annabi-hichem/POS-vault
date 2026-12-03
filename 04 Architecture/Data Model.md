---
status: idea
---
# Data Model

## Conventions
- **IDs:** GUID v7 (`Guid.CreateVersion7()`), generated where the record is created (BR-005)
- **Money:** integer millimes (BR-003)
- **Ownership & sync:** see [[ADR-005 Data ownership and sync]]

## Core entities (first draft)
- **Store**, **Register (till)**, **User**
- **Product**, Category, Variant, Barcode, VatRate, Price
- **Ticket** (sale), TicketLine, Payment, Discount
- **Shift / Session** (open → close), CashMovement, ZReport
- **Customer**, LoyaltyAccount
- **StockMovement**, Supplier, PurchaseOrder
- **AuditLog**

```mermaid
erDiagram
  STORE ||--o{ REGISTER : has
  REGISTER ||--o{ SHIFT : runs
  SHIFT ||--o{ TICKET : contains
  TICKET ||--|{ TICKET_LINE : has
  TICKET ||--|{ PAYMENT : paid_by
  PRODUCT ||--o{ TICKET_LINE : sold_as
  CUSTOMER |o--o{ TICKET : buys
```
