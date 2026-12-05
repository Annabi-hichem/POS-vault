---
updated: 2026-12-05
---
# Progress

> One page to follow the project. Updated at every sprint event, like the [[Sprint Plan]] (start, gate 1, gate 2, end), and when an item below changes.
> Dates after Sprint 0 are **indicative**: 2-week sprints back to back. The real dates follow the measured pace; the demo date is set at the end of Sprint 1.

## Waiting on the product owner
Only you can do these. Oldest first.
- [ ] **Re-read and accept ADR-011, then ADR-012, then ADR-013** (the overnight wait has passed for 011 and 012; 013 was written 2026-12-05). Sprint 1 is blocked until all three are accepted.
- [ ] **GitHub settings (Sprint 0 task 8):** squash merging only, PR title + description as the default message, automatically delete head branches. Before the next PR.
- [ ] **Sprint 0 actual hours** per task (approximate), so Sprint 1 can be estimated.
- [ ] **Call the accountant:** Q1, Q14, Q15, Q18, Q19.
- [ ] **Hardware:** purchase date open (product owner, 2026-12-05: not known yet). Development runs on the simulators; nothing depends on the purchase before the Sprint 2 kickoff. Also: does the PC have a free network port for the Ethernet printer? ([[Hardware market options (Tunisia)]])
- [ ] **Cash drawer back in the MVP:** proposed 2026-12-05 in [[MVP Scope]]. Accept after a night and the review.
- [ ] **Validate the mockups** Receipt and Checkout once v1 is ready: write "validated v1" with the date.
- [ ] **Install Node.js** before the mockup work, for Playwright MCP.

## Teams (daily standup)
*Checkpoint 2026-12-05.*
- **Code:** `main` up to date, no open branch, working tree clean.
- **Vault:**
  - ADR-011, 012, 013 proposed;
  - shop 01 facts of 2026-12-05 recorded;
  - business model, Open Questions and this note updated;
  - hardware brainstorm reviewed.

| Team | Owner | Writes to | Current work | Status | Next |
|---|---|---|---|---|---|
| Product owner | you | decisions, merges | see "Waiting on the product owner" | — | accept ADR-011/012/013; validate mockups |
| Lead (PM, tech lead) | main session | shared notes: Sprint Plan, Progress, Home, Open Questions; code with test-engineer | coordinating this round | running | Pos.Ui / Pos.Till structure for task 7, for your OK |
| Design | ux-designer | `05 Design/` | Receipt and Checkout mockups v1 | done 2026-12-05; in review | your validation |
| Product | product-analyst | `01 Vision/`, `02 Product/`, `08 Meetings/` | shop 01 updates: Competitors, Feature Backlog, interview guide; cash drawer as a proposed MVP change | done 2026-12-05; in review | the drawer waits for the next visit or interview 02 (Team review #38: 2 of 3 shops) |
| Architecture | architect | `04 Architecture/`, `09 Brainstorm/` | ADR-013: VAT-rate entry guardrails | done 2026-12-05 | reviewer (with the drawer proposal), then the overnight re-read |
| Compliance | compliance-researcher | `03 Domain/`, accountant questions | idle | — | ADR-013 follow-ups (Q19–Q21 rewording, Q11 rates) after acceptance |
| Dev | lead + test-engineer | `src/`, `tests/`, on a branch | task 7 till window | done locally | your go: branch, commit, push, PR |
| DevOps | devops | `.github/`, `build/` | idle | — | — |
| QA | reviewer | nothing (read-only) | waiting for deliveries | — | review each delivery |

## Timeline
```mermaid
gantt
  title Millime: design block and sprints
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  section Design
  D1 users, architecture, flows       :done,   d1, 2026-12-03, 1d
  section Build
  Sprint 0 walking skeleton           :active, s0, 2026-12-03, 14d
  Sprint 1 sell a ticket (domain)     :        s1, after s0, 14d
  Sprint 2 receipt printer            :        s2, after s1, 14d
  Sprint 3 scanner and products       :        s3, after s2, 14d
  Sprint 4 scales                     :        s4, after s3, 14d
  Sprint 5 checkout and payment       :        s5, after s4, 14d
  Sprint 6 register session and Z     :        s6, after s5, 14d
  Sprint 7 stock                      :        s7, after s6, 14d
  Sprint 8 users, PIN, backup         :        s8, after s7, 14d
```

## Status by area
### Current sprint: Sprint 0 (walking skeleton)
**Tasks done: 6 of 9 (≈ 77 % of the 14.25 estimated hours).** Details in [[Sprint 0]].

| # | Task | Status |
|---|---|---|
| 1 | Agent team, `.gitignore` | done (PR #1) |
| 2–4 | Build config, solution, CI | done (PR #2, #3); `Pos.Ui` and `Pos.Till` moved to task 7 |
| 5–6 | Fiscal tests and value types | done (PR #4, #5), 309 tests |
| 7 | Till window "Millime" | written and checked locally (2026-12-05); waiting for commit and PR |
| 8 | GitHub settings | to do (product owner) |
| 9 | Learning notes | to do |

### Sprints
| Sprint | Status |
|---|---|
| D1 design block | done 2026-12-03 |
| 0 | in progress |
| 1–8 | planned, not estimated (Sprint 1 is estimated after Sprint 0's actual hours and the ADR acceptances) |

### ADRs ([[ADR Index]])
| Status | ADRs |
|---|---|
| Accepted | 001–010 |
| Proposed | 011, 012 (overnight wait passed), 013 (written 2026-12-05) |

### Mockups ([[UI-UX Principles]] screen inventory)
| Screen | Sprint | Status |
|---|---|---|
| Receipt | 2 | v1.1 to validate (reviewed, fixes applied 2026-12-05) |
| Checkout (early, for shop 01 feedback) | 5 | v1.1 to validate; decision 1 (weighing) open |
| Device settings | 2–4 | to do |
| Product management | 3 | to do |
| Payment | 5 | to do |
| Register / Z | 6 | to do |
| Goods receipt, Low stock | 7 | to do |
| Login, Backup | 8 | to do |

### Outside actions
| Action | Status | Needed by |
|---|---|---|
| Accountant (Q1, Q14, Q15, Q18, Q19) | to do | Q14/Q15 before Sprint 1 (or tests ship on the named assumption); Q1 before any pilot |
| Return visit to shop 01 | to do; no date yet | the Sprint 2 kickoff (printer), the Sprint 4 kickoff (scale labels) |
| Hardware purchase | models chosen in the brainstorm; timing to decide | the Sprint 2 kickoff (recommended) |
| Name checks for "Millime" (INNORPI, domains) | to do | before any public use |
