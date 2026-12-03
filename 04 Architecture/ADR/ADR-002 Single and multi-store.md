---
status: accepted
date: 2026-12-03
---
# ADR-002 Single and multi-store

## Context
Target customers range from a single small shop to businesses with several shops.

## Options considered
1. Single shop only — simplest, limits the market.
2. Separate products for single and multi-store — two code bases.
3. **One product that adapts** — a single shop is just "multi-store with one store".

## Decision
We choose **option 3**: the data model always includes **Store** and **Till**; a small shop simply has one of each. Central back office is optional for a single shop.

## Consequences
- ✅ One code base, a shop can grow without migrating
- ⚠️ Every record (ticket, stock, user) carries its store/till from day one
- ⚠️ The single-shop setup must stay simple (no multi-store screens shown)
- ⚠️ **A single shop running offline, with no central server, needs the back-office screens (products, prices, users, reports) inside the till app.** The till then plays the server role locally — see [[ADR-005 Data ownership and sync]]. *(note added 2026-12-03)*

## Status
accepted (decided by the product owner, 2026-12-03)
