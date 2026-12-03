---
status: accepted
date: 2026-12-03
---
# ADR-001 Offline-first till

## Context
Shops in Tunisia cannot rely on a permanent internet connection. A till that stops selling when the connection drops is not acceptable.

## Options considered
1. **Online only** (pure web app) — simple, but unusable when the connection drops.
2. **Offline-first** — the till has its own local database and syncs with the server when online.

## Decision
We choose **offline-first**: every till sale works locally; the server is used for sync, back office and multi-store.

## Consequences
- ✅ Shop keeps selling with no internet
- ⚠️ Need a local database on the till and a sync mechanism
- ⚠️ Must handle conflicts (stock, prices) — see [[Offline Mode]]
- ⚠️ Ticket numbering must be unique without asking the server (BR-004)
- ⚠️ A pure browser web app is harder → affects the platform choice in [[Tech Stack]]

## Status
accepted (decided by the product owner, 2026-12-03)
