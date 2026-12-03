# Feature Backlog

Priority: **M**ust / **S**hould / **C**ould / **W**on't (MoSCoW)

| Feature | Module | Priority | Status | Note |
|---|---|---|---|---|
| **Catch-up of paper sales after a power cut**: enter notebook sales quickly afterwards, recorded with the time of entry and flagged as "saisie différée" | Sales | S | idea | Interview 01: sales written in the notebook during outages are "mostly forgotten", so stock and revenue go wrong. Fiscal rule to check: a late entry must never pretend to be a sale at the original time. |
| **UPS (*onduleur*) in the installation guide** | Install | S | idea | Offline-first protects against Internet loss, **not power cuts**: the PC goes off. A small UPS keeps the till alive long enough to finish the sale and shut down cleanly. Cheap, and the real fix for the most common case. |
| **Tamper evidence**: hash chain over tickets and Z reports | Data | C | idea | Compromise named in [[ADR-009 Local database and backup]]: triggers stop bugs, not someone editing the `.db` file. **Trigger:** the accountant confirms an inalterability requirement for retail, or we build the NACEF phase. |
| **Encryption at rest** of the local database | Data | C | idea | [[ADR-009 Local database and backup]]. Revisit before storing customer data (*carnet*, loyalty). |
| Simple **invoice from a ticket** for a professional customer (no e-invoicing) | Sales | C | idea | Interview 01: doesn't issue invoices today and doesn't know how. Wait for more interviews. |
| **Label-scale PLU push** (Wi-Fi, one brand) | Hardware | S | idea | Moved out of the MVP 2026-12-03 (Team review decision 5). **Trigger:** after the first pilot, once a shop's scale brand is known and its protocol is documented. |
| **Training mode** | Sales | C | idea | Out of the MVP (Team review decision 11). Needs its own DB file, number series, on-screen band and "FORMATION – SANS VALEUR FISCALE" on receipts (Team review #14). |
| **Resume an open cart after a power cut** | Sales | C | idea | Compromise named in [[ADR-011 Ticket lifecycle numbering refunds and data folder]]: an unpaid cart is lost on a power cut. **Trigger:** interviews or the pilot show it hurts. |
| **Partial-quantity refunds** | Sales | C | idea | v1 refunds whole lines only (ADR-011 §4). **Trigger:** a pilot shop needs it. |
| **Catalogue CSV import** and **cash drawer** | Products, Hardware | ? | idea | Decide after interviews 02–03 (Team review decision 12): catalogue size and export ability, drawer in use. |
| **GitHub Pro + ruleset on `main`** | Repo | C | idea | Compromise named in CLAUDE.md: on Free, branch protection on a private repo isn't enforced. **Trigger:** a second contributor, or a merge that skipped CI. |
