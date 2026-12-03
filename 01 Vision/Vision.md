---
status: proposed
updated: 2026-12-03
---
# Vision

> **Draft written from the decisions and interview 01. Waiting for the product owner's validation.** Evidence is thin: one interview.

## One-liner
> _A till for **Tunisian groceries and supérettes** that **reliably handles barcodes, the scale and stock, even through power and Internet cuts**, unlike **the dated, hard-to-configure POS software they already paid for**._

## Problem
Interview 01 ([[2026-12-03 Entretien 01 - epicerie]]):
- The shop **already owns a POS** (2 000 DT, USB dongle), so we're **replacing a competitor, not paper**. It fails on exactly what a grocery needs:
  - the scanner works badly;
  - the scale isn't recognised, and its labels aren't read;
  - there's nowhere to enter purchases, so no stock tracking and no alerts;
  - the interface is complex and doesn't fit the screen.
- During power cuts, sales go into a paper notebook and are mostly never entered afterwards.
- The owner closes the day by hand and doesn't know how VAT should be handled.

## Why switch? (must be true, or nobody switches)
1. **Scale and scanner work the first time**, set up in minutes with a guided device page. Their current tool fails here.
2. **Stock that's actually kept:** goods receipt, sales by weight and unit, low-stock alerts.
3. **A day close that's done for them:** a Z report with VAT per rate, cash expected vs counted.
4. **Nothing lost when the power goes:** sales survive power cuts, plus a UPS in the setup guide.
5. **A modern, calm interface** that fits the screen and needs no training.
6. **No dongle:** a license checked offline, with no hardware key to lose.

⚠️ Points 1–3 come from one interview. Each needs at least two more shops confirming it.

## Solution
A Windows till (WPF + Blazor) that works fully offline with its own database, drives a ticket printer, barcode reader, checkout scale and Wi-Fi label scale, and keeps fiscal records append-only. See [[ADR Index]] and [[MVP Scope]].

## Why now / why me
- **Now:** the 2025–2028 NACEF obligation and the spread of e-invoicing are pushing Tunisian shops to digitise. Cafés and restaurants come first (phase 2 market); retail follows the same trend.
- **Me:** .NET / Blazor developer with experience shipping a WebView2 desktop app; can reach groceries and supérettes directly.

## Success looks like (12 months), to be validated
- One pilot shop running a full day of sales on the till, Z report included, for a month.
- Five paying shops.
- No lost sale or wrong total reported.

## Non-goals (v1)
- Cafés and restaurants (tables, kitchen tickets, NACEF homologation): phase 2.
- Pharmacies; clothing (size and colour variants).
- E-invoicing and B2B invoices.
- Android or tablet till; web-only till.
- Accounting software: we export for the accountant, we don't replace them.
