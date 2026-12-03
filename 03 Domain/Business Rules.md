# Business Rules

> Each rule gets an ID so code, tests and ADRs can reference it.

| ID | Rule | Module | Source |
|---|---|---|---|
| BR-001 | A paid ticket can never be modified or deleted — only reversed by a refund/credit note. | Sales | Fiscal compliance |
| BR-002 | A Z report closes the period; its totals are immutable. | Cash Register | Fiscal compliance |
| BR-003 | Amounts are stored and computed with **3 decimals** (TND millimes); never use floating-point types for money. **Storage: integer number of millimes** (SQLite `INTEGER`; 12.350 TND = `12350`), converted to dinars only for display. | All | [[Legal & Fiscal Compliance]] |
| BR-004 | Ticket numbers are generated on the till and stay unique even offline (e.g. store + till + sequence). *Under revision (2026-12-03): format `{Store}-{Till}-{Seq:D8}` in ADR-011, proposed.* | Sales | [[ADR-001 Offline-first till]] |
| BR-005 | Every record's ID is a **GUID v7** (`Guid.CreateVersion7()`, .NET 9+) generated where the record is created (till or server) — never an auto-increment number, never a random GUID v4. GUID v7 is time-ordered, so SQLite indexes stay fast as tables grow. | All | [[ADR-005 Data ownership and sync]] |
| BR-006 | Weights are stored and computed as **integer grams** (`Weight` value type; 1.250 kg = `1250`), never floating point. A line price for a weighed item = price per kg in millimes × grams ÷ 1000, rounded by the rounding rule (to be defined with the VAT rules). *Note 2026-12-03: the rounding rule is BR-008 (half away from zero, to the millime).* | Sales, Hardware | [[ADR-008 Hardware abstraction]] |
| BR-007 | Prices are **TTC** (VAT included, the shelf price the customer pays). VAT is **extracted per rate on the ticket total**: `VAT_r = round(TTC_r × rate ÷ (10000 + rate))`, `HT_r = TTC_r − VAT_r`; rates in basis points (19 % = 1900). | Sales | [[ADR-010 Money VAT rounding and Z report]] (assumptions A1, A3) |
| BR-008 | All fiscal rounding is **to the millime, half away from zero**, symmetric for refunds. | All | ADR-010 (assumption A2) |
| BR-009 | A ticket discount is spread over the lines in proportion to their amounts (largest remainder), so the parts sum exactly. | Sales | ADR-010 |
| BR-010 | Each Z report has a **per-till sequence number** and a **perpetual grand total** that never decreases. *Under revision (2026-12-03): self-contradictory for a net total; two totals (sales, refunds) in ADR-011, proposed.* | Cash Register | ADR-010 |
|  |  |  |  |
