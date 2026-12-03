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
| [[2026-12-03 Entretien 01 - epicerie]] | 2 000 DT one-time (USB dongle license) | 1 500–3 000 DT "all included" | One-time |

So far this supports a **one-time price around 2 000 DT**. "All included" means the yearly contract (option B) must be explained as optional, or bundled into the first year. One interview only.

## Technical impact
- License key must be checkable **offline** (signed key bound to the PC)
- Edition / options in the key: number of tills, multi-store, business modules
- Updates must check whether the maintenance contract is still valid

## Outcome
- [ ] Decided → write ADR
