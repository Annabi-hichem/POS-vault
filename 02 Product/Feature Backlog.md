# Feature Backlog

Priority: **M**ust / **S**hould / **C**ould / **W**on't (MoSCoW)

| Feature | Module | Priority | Status | Note |
|---|---|---|---|---|
| **Catch-up of paper sales after a power cut**: enter notebook sales quickly afterwards, recorded with the time of entry and flagged as "saisie différée" | Sales | S | idea | Interview 01: sales written in the notebook during outages are "mostly forgotten", so stock and revenue go wrong. Fiscal rule to check: a late entry must never pretend to be a sale at the original time. |
| **UPS (*onduleur*) in the installation guide** | Install | S | idea | Offline-first protects against Internet loss, **not power cuts**: the PC goes off. A small UPS keeps the till alive long enough to finish the sale and shut down cleanly. Cheap, and the real fix for the most common case. |
| **Tamper evidence**: hash chain over tickets and Z reports | Data | C | idea | Compromise named in [[ADR-009 Local database and backup]]: triggers stop bugs, not someone editing the `.db` file. **Trigger:** the accountant confirms an inalterability requirement for retail, or we build the NACEF phase. |
| **Encryption at rest** of the local database | Data | C | idea | [[ADR-009 Local database and backup]]. Revisit before storing customer data (*carnet*, loyalty). |
| Simple **invoice from a ticket** for a professional customer (no e-invoicing) | Sales | C | idea | Interview 01: doesn't issue invoices today and doesn't know how. Wait for more interviews. |
