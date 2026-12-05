# Open Questions

## 🎯 Discovery exit criteria
> Phase 0 (Discovery) is not finished until these are answered — see [[Roadmap]].
- [x] **Which business type(s) in the first version?** → **grocery / supérette**, accepted 2026-12-03: [[ADR-006 First business type - grocery and superette]]. Still to do: interviews with [[Interview guide]] to check willingness to pay.
- [x] **Tunisian cash register approval rules**: researched 2026-12-03 in [[Legal & Fiscal Compliance]]. **NACEF homologation is mandatory for on-site consumption** (cafés, restaurants, tea rooms, phased 2025–2028). Retail without seating is not named in the texts. The accountant's confirmation was **moved to phase 2** by the product owner (2026-12-03) and is a phase 2 exit criterion, due before any pilot ([[Roadmap]]). Open points → [[Questions for the accountant]]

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
- [ ] Other hardware: cash drawer, customer display, touch screen? → cash drawer and catalogue import decided **after interviews 02–03** (Team review decision 12)
  - *2026-12-05:* shop 01 bought a Chinese cash drawer (n = 1; daily use and connection unknown). Bringing it back into the MVP is **proposed** in [[MVP Scope]]. It conflicts with the Team review #38 rule (an interview-driven MVP item needs at least 2 of 3 shops), so it waits for the next visit (does he use it, and is it plugged into the printer's RJ11 port?) or interview 02.
- [x] Solo or team? → solo, at home, **2–4 h a day, not fixed** (2026-12-03); planned at the low end in the [[Sprint Plan]]; demo date set at the end of Sprint 1 (decision 2)
- [ ] VAT-registration setting ("assujetti à la TVA: oui/non"): **wait for the accountant** (Q19); the VAT engine is built either way (decision 13)
  - *2026-12-05:* shop 01's owner "doesn't use VAT" (n = 1). It may mean the flat-rate (forfaitaire) regime, which is a legal fact, or just that he doesn't use VAT in his software. Ask at the next visit (Interview guide) and ask the accountant (Q19). ADR-013's tax-regime setting may have a real case; confirm at the visit and with Q19.
  - *Hypothesis, not evidence:* fiscal compliance may be a weak selling point for small épiceries (risk R5).
- [ ] **Name "Millime": checks before any public use** (installer given to a shop, website, marketing):
  - INNORPI trademark search, class 9 (software);
  - domains `.tn` and `.com`;
  - POS or fintech products with the same name in Tunisia or North Africa.
  - If a check fails, the backup name is **Khazna**. A logo strengthens the trademark of a common word.
- [ ] **Manual weight** when the checkout scale isn't read: keep the Manager override, option (c) (cashiers always, audited), or a "no checkout scale" till setting → **by the Sprint 4 kickoff**, after the return visit to shop 01 ([[Users & Roles]] open question 2)
- [ ] **Session left open from a past business day**, and whether a **cashier may close the Z** (blind count) → **by Sprint 6** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]], [[Users & Roles]])
- [ ] **Audit-log viewer** in the MVP, or counts per user on the Z instead → **by Sprint 6**
- [ ] **Recovery code and restore onto a new PC** (disk failure: `till.json` lost) → **Sprint 8** ([[ADR-012 Users roles and permissions]] §8)
- [ ] Who contacts the accountant, and when? A1/A3 (Q14, Q15) are needed before Sprint 1, Q1 before the pilot (Team review R3)
