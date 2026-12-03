---
status: draft
updated: 2026-12-03
---
# Legal & Fiscal Compliance

> 🇹🇳 First market: **Tunisia**.
> Each finding has a **source**, a **date** and a **status**:
> - ✅ **verified**: read in the official text;
> - 🟡 **official notice**: Ministry of Finance page, but not the legal text itself;
> - ⚠️ **unverified**: press or vendor sources only, or not found. Never design on it until the accountant confirms.
>
> Open points go to [[Questions for the accountant]].

## Summary: what this means for the product (2026-12-03)
1. **Cafés, restaurants, tea rooms, fast food, and bakeries/pastry shops with a seating area** must use a **homologated fiscal cash register (NACEF)**. Selling a till to them requires:
   - the software company to be **accredited as a supplier**;
   - the system to be **homologated** by the Ministry of Finance.
   This is a heavy gate for a first version. ➜ Strong argument **against** on-site consumption as the v1 business type. See [[First business type]].
2. **Retail without a seating area** (grocery, supérette, butcher, greengrocer, clothing…) is **not named** in the NACEF texts read so far. ⚠️ Confirm with the accountant that no other register obligation applies.
3. **B2C receipts** don't appear to fall under the e-invoicing obligation. **B2B invoices** for services do, since 1 January 2026. A v1 that sells mostly to consumers can keep e-invoicing out of scope. ⚠️ To confirm.
4. **No no-go found** for retail. The risk is that NACEF is extended to retail later. Our design already matches its spirit: append-only tickets (ADR-005), immutable Z reports (BR-002), and every operation logged. Keep a seam so a fiscal module can be plugged in later.

## Currency
- **Tunisian dinar (TND) = 1000 millimes**: amounts have **3 decimals**. Stored as integer millimes ([[Business Rules]] BR-003).

## Fiscal cash registers: NACEF (*Système NAtional de Caisses Enregistreuses Fiscales*)
| Finding | Source (date) | Status |
|---|---|---|
| Legal basis: **art. 48 of the Finance Law 2016** (law n° 2015-53). Penalties under **art. 94 of the Code des droits et procédures fiscaux**. | Ministry of Finance page on jibaya.tn, "NACEF" (no date shown; cites the arrêté of 14/10/2025) | 🟡 |
| **Décret gouvernemental n° 2019-1126 of 26/11/2019**, published in JORT 2019-099: practical rules for the cash register in **on-site consumption services**. | Title from the JORT listing (9anoun.tn); the decree text itself was not readable (HTTP 502) | 🟡 title only; content ⚠️ |
| **Arrêté of the Minister of Finance of 14/10/2025**: criteria for classifying on-site consumption businesses, and their deadlines. | Ministry of Finance page on jibaya.tn; Tunisie Numérique (14/10/2025) | 🟡 |
| **Phases:**<br>• 1/11/2025: legal persons running classified tourist restaurants, tea rooms, and 2nd/3rd category cafés<br>• 1/7/2026: other legal persons with on-site consumption<br>• 1/7/2027: natural persons under the *régime réel* who file monthly<br>• 1/7/2028: all other natural persons with on-site consumption | Ministry of Finance page on jibaya.tn | 🟡 |
| **Scope test is the activity:** selling prepared or ready-to-eat food or drink **with a space to consume it on site**. This includes fast food, ice-cream shops, and bakeries or pastry shops with a seating area. | Business News (29/06/2026) | ⚠️ |
| **Retail without a seating area** is not mentioned. | Absent from all texts read | ⚠️ |
| **What the system does:** registered in each establishment; every operation (sale, pro-forma ticket, refund, training mode) is recorded and **transmitted to a central platform** (CIMF / DGI). | Ministry of Finance notice on jibaya.tn; Tunisie Numérique (14/10/2025) | 🟡 / ⚠️ details |
| **Supplier route, two certificates:**<br>1. Supplier **accreditation**: application, technical specifications, compliance study, **on-site inspection**, then a certificate.<br>2. System **homologation**: application, document review, **conformity tests**, then a certificate.<br>A test environment comes with a **test electronic certificate** and "**S-MDF**" test versions (likely the secure fiscal module).<br>Portal: homologation.nacef.tn. The *cahier des charges* and technical manual are downloadable after registering. | homologation.nacef.tn; Ministry of Finance notice to POS software publishers on jibaya.tn | 🟡 |
| Fees, required company form, and the full *cahier des charges* content | Not published on the pages read | ⚠️ |
| **Penalties:** fine of 1 000 to 50 000 DT, prison from 16 days to 3 years (CDPF art. 94) | Business News (29/06/2026) | ⚠️ |

## Electronic invoicing (El Fatoora / TTN, TEIF format)
| Finding | Source (date) | Status |
|---|---|---|
| **Finance Law 2026, art. 53:** e-invoicing is now also mandatory for **"les opérations de prestations de service"**. It amends the 5th sub-paragraph of § II ter of **art. 18 of the VAT Code**. | Loi n° 2025-17 of 12/12/2025, JORT n° 148, p. 3343 ff. | ✅ |
| Before 2026: mandatory for operations with the State, public bodies and local authorities, plus some products (the full list in art. 18 § II ter was not read). | KPMG, Edicom, Sage (2025–2026) | ⚠️ |
| Sales to final consumers (receipts) are covered? Nothing read says so. | — | ⚠️ |
| Penalty for a paper invoice where e-invoicing is mandatory, since 1/7/2025: 100–500 DT per invoice, capped at 50 000 DT | efatourti.tn, Sage | ⚠️ |
| Transitional rule (DGI *note commune* 02/2026): paper invoices allowed until the TTN registration is approved | Hesabi, Gastevo (vendor sites) | ⚠️ |

## Stamp duty (*droit de timbre*)
| Finding | Source (date) | Status |
|---|---|---|
| **Invoices of large stores** (*grandes surfaces commerciales*, as defined by the town-planning code): **1.500 DT** if the invoice is 50–100 DT, **2.000 DT** if above 100 DT. Added as n° 6 bis of art. 117-I of the stamp duty code (CDET). | LF 2026 art. 20(6), JORT n° 148 | ✅ |
| A **"droit sur les tickets de vente délivrés aux clients"** exists (CDET art. 117-I n° 10); LF 2026 assigns 50 % of it to social security. **Amount and scope not read.** | LF 2026 art. 20(7) | ✅ exists; amount ⚠️ |
| General stamp duty of **1 DT per invoice** | Vendor and advisory sites | ⚠️ |

## VAT (TVA)
| Finding | Source | Status |
|---|---|---|
| Rates **19 %** (standard), **13 %**, **7 %**. LF 2026 changes the product lists but not the rates. | Vendor sites; LF 2026 applies 7 % to specific items | ⚠️ (rates not read in the VAT Code) |
| Rates must be **configurable and dated**, never hard-coded. Product lists change every year. | Design rule | — |

## Receipts, invoices, numbering, retention
| Finding | Source | Status |
|---|---|---|
| **Invoice mentions (VAT Code art. 18):** date, number, seller's *matricule fiscal*, customer identity and address, customer tax ID (retailers have an exception), description, price excluding VAT, VAT rate and amount | copeps.fr, Tuniscope (01/2026) | ⚠️ |
| **Mandatory mentions on a till receipt** (not an invoice) | Not found | ⚠️ |
| Invoice numbering must be continuous | Advisory sites | ⚠️ |
| How long to keep records (believed to be 10 years) | Not found | ⚠️ |

## Personal data
- Tunisian data protection law (2004), authority **INPDP**. It applies to customer files and loyalty programs. ⚠️ Not researched yet; needed before the loyalty module.

## Design consequences
- Paid sales are never modified or deleted; corrections go through refunds (BR-001). Z report totals are immutable (BR-002).
- Full audit log of sensitive actions (refund, price override, drawer opening, training mode).
- **Seam for a fiscal module:** every finalised ticket and Z report goes through one interface (e.g. `IFiscalRecorder`). Its default implementation does nothing more than our own append-only store. A NACEF implementation can be added later without touching the sales flow. (Proposal, to be decided with the architecture.)
  - *Note 2026-12-03:* replaced by [[ADR-007 Solution structure]] (dated note): `TicketFinalisation` is the only writer of ticket rows, and Z close is the second fiscal seam. No no-op interface is added before the NACEF *cahier des charges* is read.
- Tax rules configurable per country and dated, which keeps other markets open (France would need NF525).

## Sources
- Loi n° 2025-17 du 12/12/2025 (LF 2026), JORT n° 148 (copy from CCI Centre): ccicentre.org.tn/flashinfo2026/loi de finances 2026.pdf
- Ministère des Finances, "NACEF : le système national de caisses enregistreuses fiscales": https://jibaya.tn/blog/nacef-le-systeme-national-de-caisses-enregistreuses-fiscales-2/
- Ministère des Finances, notice to POS software publishers and register suppliers: https://jibaya.tn/blog/avis-pour-les-personnes-et-les-societes-editrices-de-logiciels-de-caisses-ainsi-que-les-fournisseurs-de-caisses-enregistreuses/
- Homologation portal: https://homologation.nacef.tn
- Décret 2019-1126 (JORT 2019-099), listing: https://9anoun.tn/kb/jorts/jort-2019-099-7f041/
- Tunisie Numérique (14/10/2025): https://www.tunisienumerique.com/services-de-consommation-sur-place-la-mise-en-place-des-caisses-enregistreuses-sera-effective-a-partir-de-ces-delais/
- Business News (29/06/2026): https://businessnews.com.tn/2026/06/29/caisses-enregistreuses-fiscales-ce-qui-change-des-le-1er-juillet-pour-les-entreprises-de-consommation-sur-place/1408162/
- KPMG (15/01/2026): https://kpmg.com/us/en/taxnewsflash/news/2026/01/tunisia-expanded-e-invoicing-mandate-services-goods.html (its "goods and services" reading goes beyond what art. 53 says, so I don't rely on it)
