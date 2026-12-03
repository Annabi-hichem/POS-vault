---
status: accepted
date: 2026-12-03
---
# ADR-005 Data ownership and sync

## Context
Tills sell offline ([[ADR-001 Offline-first till]]) and a business may have several stores ([[ADR-002 Single and multi-store]]). If two places can edit the same record while disconnected, sync needs conflict resolution — complex and risky for fiscal data. Instead, **every kind of data has exactly one owner**, the only place allowed to write it.

## Decision
| Data | Owner | Direction | Rule |
|---|---|---|---|
| **Tickets** — sales, lines, payments, refunds, shifts, cash movements, Z reports, audit log | **The till that created them** | till → server | **Append-only**: never updated or deleted once closed; corrections are new records (refund). Server stores them as-is. |
| **Catalogue & prices** — products, barcodes, prices, VAT rates, users/roles, store settings | **The server** (back office) | server → till | Till holds a read-only copy, pulls only changes since its last version. |
| **Device settings**: printer, scanner, scales, label format | **The till** (they describe its own hardware) | stays on the till | Edited in the back-office screens inside the till. *(row added 2026-12-03 by [[ADR-008 Hardware abstraction]])* |
| **Stock** | Nobody owns a "quantity" | both | Stock is a list of **movements** (sale, refund, receipt, adjustment, transfer), each append-only and owned by its creator. Current stock = sum of movements (cached). |

*Note 2026-12-03 (D1 review), on the Stock row:* stock is computed as a `SUM` of movements on read. A cache is added only when a measurement shows the need ([[Data Model]], Stock).

### Rules that follow
- Every record has a **GUID v7** (`Guid.CreateVersion7()`) generated where it is created (BR-005) → no server round-trip, no ID collisions, and time-ordered keys keep SQLite indexes fast as tables grow.
- Sync is **idempotent**: sending the same record twice is harmless (dedupe by ID).
- A ticket line stores a **snapshot** of price, VAT rate and product name at sale time — later catalogue changes never alter past sales.
- **Single shop with no server**: the till app plays the server role locally (owns the catalogue through its back-office screens, see ADR-002).

## Consequences
- ✅ No conflict resolution for tickets or catalogue — the hardest sync problem disappears
- ✅ Append-only tickets match fiscal inalterability ([[Legal & Fiscal Compliance]])
- ✅ Stock never "loses" a sale made offline
- ⚠️ Two offline tills selling the last item → stock goes **negative**; it is reported with a warning, **never blocks a sale**
- ⚠️ A price change applies only after the till syncs
- ⚠️ Data only grows → archiving needed later

## Open points
- ~~Negative stock~~ → decided: **allow + warn, never block a sale**
- Sync transport (HTTP polling vs push) and frequency
- How the till learns its catalogue version (change sequence number)

## Status
accepted (validated by the product owner, 2026-12-03)
