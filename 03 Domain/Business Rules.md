# Business Rules

> Each rule gets an ID so code, tests and ADRs can reference it.

| ID | Rule | Module | Source |
|---|---|---|---|
| BR-001 | A paid ticket can never be modified or deleted — only reversed by a refund/credit note. | Sales | Fiscal compliance |
| BR-002 | A Z report closes the period; its totals are immutable. | Cash Register | Fiscal compliance |
| BR-003 | Amounts are stored and computed with **3 decimals** (TND millimes); never use floating-point types for money. **Storage: integer number of millimes** (SQLite `INTEGER`; 12.350 TND = `12350`), converted to dinars only for display. | All | [[Legal & Fiscal Compliance]] |
| BR-004 | Ticket numbers are generated on the till and stay unique even offline (e.g. store + till + sequence). | Sales | [[ADR-001 Offline-first till]] |
| BR-005 | Every record's ID is a **GUID v7** (`Guid.CreateVersion7()`, .NET 9+) generated where the record is created (till or server) — never an auto-increment number, never a random GUID v4. GUID v7 is time-ordered, so SQLite indexes stay fast as tables grow. | All | [[ADR-005 Data ownership and sync]] |
| BR-006 | Weights are stored and computed as **integer grams** (`Weight` value type; 1.250 kg = `1250`), never floating point. A line price for a weighed item = price per kg in millimes × grams ÷ 1000, rounded by the rounding rule (to be defined with the VAT rules). | Sales, Hardware | [[ADR-008 Hardware abstraction]] |
|  |  |  |  |
