---
type: brainstorm
status: open
date: 2026-12-03
---
# Business Model — Licensing

## Question / topic
How do we sell the software? Starting idea from the product owner: **one-time license + small maintenance fee when the client calls**.

## Options worth keeping
| Option | Pros | Cons |
|---|---|---|
| A. One-time license + pay per intervention | Familiar to Tunisian shop owners, easy to sell, cash up front | No recurring income; legal updates (VAT, Finance Law every year) must be delivered for free or argued each time |
| B. One-time license + **optional annual maintenance contract** (updates + support) + per-intervention fee for clients without contract | Up-front cash **and** recurring income; legal updates become a reason to subscribe | Slightly more to explain and manage |
| C. Monthly subscription (SaaS) | Steady income | Less common for small shops in Tunisia; harder to sell |

## Leaning towards
**B** (Claude's recommendation): the license is sold **per till** (per PC); the yearly contract covers updates (including Finance Law changes) and support; clients without a contract pay per call.

## Evidence from interviews
| Interview | Paid today | Would pay | Model preferred |
|---|---|---|---|
| [[2026-12-03 Entretien 01 - epicerie]] | 2 000 DT one-time (USB dongle license) ⚠️ or 600 DT (2026-12-05), unresolved | 1 500–3 000 DT "all included" | One-time |

So far this supports a **one-time price around 2 000 DT** (⚠️ or 600 DT, unresolved: see below). "All included" means the yearly contract (option B) must be explained as optional, or bundled into the first year. One interview only.

*Addition 2026-12-05 (same shop, the product owner's talk with the owner, n = 1):*
- the software cost **600 DT**, which contradicts the 2,000 DT noted on 2026-12-03 (to clear at the next visit: same software? hardware included?);
- the seller offers a **mobile app to follow the shop for 20 DT/month**.

**What it changes:** one seller offers one shop a 20 DT/month monitoring app; whether he took it is unknown (interview guide). A monitoring app is not option B (updates + support), so this says nothing yet about option B. If 600 DT is the real price, the 2,000 DT anchor above is wrong; don't set a price until the contradiction is cleared.

## Technical impact
- License key must be checkable **offline** (signed key bound to the PC)
- Edition / options in the key: number of tills, multi-store, business modules
- Updates must check whether the maintenance contract is still valid

## Outcome
- [ ] Decided → write ADR
