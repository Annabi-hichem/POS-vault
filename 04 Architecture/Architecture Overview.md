---
status: draft
---
# Architecture Overview

## Constraints already decided
- **Offline-first** till → [[ADR-001 Offline-first till]]
- **Single and multi-store** in one product → [[ADR-002 Single and multi-store]]
- **Hardware access** on the till: ticket printer, barcode reader, scale → [[Hardware]]
- **Dynamic business type** (features turned on by configuration) → [[Target Users]]
- **Tunisia**: TND with 3 decimals, configurable VAT → [[Legal & Fiscal Compliance]]

## Proposed (2026-12-03, waiting for validation)
- **Solution structure:** Domain, Data, Hardware, Ui, Till → [[ADR-007 Solution structure]]
- **Hardware abstraction:** device interfaces, simulators, failure rules → [[ADR-008 Hardware abstraction]]

## Main components (draft — to validate)
- **POS client** — checkout app on the till (touch screen, hardware access, local DB, works offline)
- **Back office** — products, users, reports, store settings
- **Server / API** — sync, central data, multi-store, licensing
- **Local database** — on each till

## Key quality attributes
- Speed at checkout (< 1 s per action)
- Reliability / offline
- Data integrity (fiscal)
- Easy install & updates

## Diagram
```mermaid
flowchart LR
  Till[POS client] -- sync when online --> API[Server / API]
  BO[Back office] --> API
  Till --- HW[Printer / scanner / scale]
  Till --- LDB[(Local DB)]
  API --- CDB[(Central DB)]
```
