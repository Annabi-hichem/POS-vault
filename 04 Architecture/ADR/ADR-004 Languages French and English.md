---
status: accepted
date: 2026-12-03
---
# ADR-004 Languages — French and English, Arabic later

## Context
Tunisian shops use French and Arabic; English widens the market. Arabic requires right-to-left (RTL) layout and Arabic printing on receipts, which is harder.

## Decision
- **Version 1: French + English.**
- **Arabic: later**, but the app is built **ready for it** from day one.

## Consequences
- ✅ Smaller first scope
- ⚠️ All texts in resource files (no hard-coded strings), from the first screen
- ⚠️ CSS written with logical properties (`margin-inline-start` instead of `margin-left`) so RTL costs little later
- ⚠️ Arabic receipts later: many thermal printers can't render Arabic text directly → may need to print the ticket as an image

## Status
accepted (decided by the product owner, 2026-12-03)
