# Open Questions

## 🎯 Discovery exit criteria
> Phase 0 (Discovery) is not finished until these are answered — see [[Roadmap]].
- [ ] **Which business type(s) in the first version?** (the design stays dynamic, but v1 needs a focus) → draft scoring in [[First business type]]: leaning **grocery / supérette** (proposed); interviews with [[Interview guide]]
- [ ] **Tunisian cash register approval rules** — must POS software be approved/certified, for which sectors, and through which process? → first research 2026-12-03 in [[Legal & Fiscal Compliance]]: **NACEF homologation is mandatory for on-site consumption** (cafés, restaurants, tea rooms, phased 2025–2028); retail without seating not named in the texts. Open points → [[Questions for the accountant]]

## ✅ Answered (2026-12-03)
| Question | Answer | Recorded in |
|---|---|---|
| Which business type? | **Dynamic** — configurable for any trade | [[Target Users]] |
| Which country? | **Tunisia** (first market) | [[Legal & Fiscal Compliance]] |
| Must it work offline? | **Yes** | [[ADR-001 Offline-first till]] |
| Single or multi-store? | **Both, adaptive** | [[ADR-002 Single and multi-store]] |
| Hardware? | Ticket printer, barcode reader, electronic scale | [[Hardware]] |
| Pilot shop? | **None** — built first, sold later | [[Roadmap]] |
| Till platform? | Windows PC / web — whichever is best for hardware & performance; dev knows .NET + Blazor → **Blazor Hybrid** | [[ADR-003 Till platform - Windows desktop with Blazor Hybrid]] |
| Till platform host? | **WPF + BlazorWebView** — accepted | [[ADR-003 Till platform - Windows desktop with Blazor Hybrid]] |
| Data ownership & sync? | Tickets owned by the till (append-only), catalogue by the server, stock as movements; negative stock allowed + warned — accepted | [[ADR-005 Data ownership and sync]] |
| Languages? | **French + English**, Arabic later | [[ADR-004 Languages French and English]] |
| Business model? | One-time license + maintenance → **under discussion** | [[Business Model - Licensing]] |

## ❓ Still open
- [ ] Validate licensing option (A / B / C)
- [ ] Payment: card terminal integration, or cash only at first?
- [ ] Other hardware: cash drawer, customer display, touch screen?
- [ ] Solo or team? Target date for a first demo?
