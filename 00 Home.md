# 🧾 POS Project — Home

> Product name: **Millime** (chosen 2026-12-03, see [[Vision]]; trademark and domain checks still open). Code and vault keep the technical name `POS`.

## Status
- **Phase:** 📐 Design (phase 1). Discovery closed 2026-12-03: v1 = grocery / supérette ([[ADR-006 First business type - grocery and superette]]), [[MVP Scope]] accepted.
- **Started:** 2026-12-03
- **Decided:** Tunisia · dynamic business type · offline-first · single + multi-store · printer/scanner/scale · FR + EN
- **Pilot shop:** none chosen yet. The product owner can reach groceries and supérettes for interviews and a future pilot (Roadmap phase 3).
- **Accepted architecture:** Windows till with WPF + BlazorWebView (ADR-003) · data ownership & sync (ADR-005)
- **Proposed:** one-time license + maintenance
- **Capacity:** solo, 2–4 h a day, not fixed ([[Sprint Plan]]).
- **Next step:** Sprint 0 (walking skeleton). Accept [[ADR-011 Ticket lifecycle numbering refunds and data folder]] after the overnight re-read (before Sprint 1). Call the accountant (Q1, Q14, Q15, Q18, Q19). Decisions of the [[Team review 2026-12-03]] accepted.

## Map
### 1. Vision — *why*
- [[Vision]] · [[Target Users]] · [[Competitors]]

### 2. Product — *what*
- [[MVP Scope]] · [[Feature Backlog]]
- **Modules:** [[Sales & Checkout]] · [[Products & Inventory]] · [[Payments]] · [[Cash Register & Shifts]] · [[Receipts & Printing]] · [[Customers & Loyalty]] · [[Reports]] · [[Users & Roles]] · [[Offline Mode]] · [[Hardware]]

### 3. Domain — *rules of the trade*
- [[Glossary]] · [[Business Rules]] · [[Legal & Fiscal Compliance]]

### 4. Architecture — *how*
- [[Architecture Overview]] · [[Tech Stack]] · [[Data Model]] · [[ADR Index]]

### 5. Design
- [[UI-UX Principles]]

### 6. Planning
- [[Roadmap]] · [[Sprint Plan]] · [[Open Questions]] · [[Questions for the accountant]]

## Agent team
Claude subagents in the code repo (`D:\Dev\POS\.claude\agents\`). The main Claude session is the lead; the product owner decides everything. Details in `CLAUDE.md`.

| Agent | Role | Writes to |
|---|---|---|
| architect | ADRs, architecture, data model | `04 Architecture`, `09 Brainstorm` |
| product-analyst | Specs, MVP scope, backlog, vision, interviews synthesis | `01 Vision`, `02 Product`, `08 Meetings` (synthesis) |
| ux-designer | Mockups (impeccable skill) | `05 Design` |
| compliance-researcher | Tunisian fiscal/legal research, accountant questions | `03 Domain`, Questions for the accountant |
| reviewer | Strict second opinion, read-only | — |
| test-engineer | Tests first (from Sprint 0) | repo `tests/` |
| devops | CI, build, release (from Sprint 0) | repo `build/`, `.github/` |

## Workflow
| When | Where |
|---|---|
| Raw idea, no time to sort it | `00 Inbox` (new notes land here) → triage weekly |
| Exploring a topic, comparing options | `09 Brainstorm` (template **Brainstorm**) |
| A decision is **taken** | New ADR in `04 Architecture/ADR` (template **ADR**) |
| Daily work log | Daily note → `07 Journal` |
| New feature idea | Template **Feature** → link it from its module |
| Sprint | Template **Sprint** → `06 Planning/Sprints` |
