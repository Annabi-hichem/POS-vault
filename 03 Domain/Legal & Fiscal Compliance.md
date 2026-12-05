---
status: draft
updated: 2026-12-05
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
| *Added 2026-12-05.* The Ministry's overview page still lists **18 %, 12 %, 6 %** (the rates before 2018). **It is stale on rates**, so it neither confirms nor refutes 19/13/7 (Q11). | finances.gov.tn, "Aperçu général sur la fiscalité" (no date; footer © 2019; read 2026-12-05) | 🟡, stale |
| *Added 2026-12-05.* The same page names **exempt** goods, including « certains produits alimentaires de base (couscous, pâtes alimentaires de qualité ordinaire, farine, semoules, …) ». So "exempt" is a legal category that a grocery sells. **What a receipt must print for it** (« Exonéré » or « 0 % ») is not found (Q5c). | Same page | 🟡 for the category; wording ⚠️ |

## Tax regime (forfait or réel)
| Finding | Source | Status |
|---|---|---|
| The *régime forfaitaire* applies to individual businesses with BIC income that are « non soumises à la taxe sur la valeur ajoutée selon le régime réel », with turnover ≤ **100 000 DT**. The forfait tax is final for income tax on BIC and replaces « la taxe sur la valeur ajoutée en régime réel ». So a shop under the forfait charges no VAT under the real regime. | finances.gov.tn, "Aperçu général sur la fiscalité" (no date; read 2026-12-05) | 🟡 (page partly stale; check the threshold against LF 2026 art. 91, Q19) |
| What a shop under the forfait must print on a ticket, and whether it must hand one over | Not found | ⚠️ (Q19, Q22) |
| When a change of regime takes effect, and whether a refund follows the original ticket's regime | Not found | ⚠️ (Q20, Q21) |

## Receipts, invoices, numbering, retention
| Finding | Source | Status |
|---|---|---|
| **Invoice mentions (VAT Code art. 18):** date, number, seller's *matricule fiscal*, customer identity and address, customer tax ID (retailers have an exception), description, price excluding VAT, VAT rate and amount | copeps.fr, Tuniscope (01/2026) | ⚠️ |
| **Mandatory mentions on a till receipt** (not an invoice) | Not found (searched again 2026-12-05) | ⚠️ |
| *Added 2026-12-05.* The invoice mentions quoted from art. 18 include « les taux et montants de la TVA et, le cas échéant, le montant de la taxe suspendue ». **No wording for exempt goods.** | Tuniscope (23/01/2026) | ⚠️ |
| Invoice numbering must be continuous. *2026-12-05:* the Ministry lists among VAT obligations « l'utilisation des factures ou des notes d'honoraires numérotées dans une série ininterrompue ». It covers invoices, **not tickets**. | Advisory sites; finances.gov.tn, "Aperçu général sur la fiscalité" (no date; read 2026-12-05) | 🟡 |
| *Added 2026-12-05.* A paper copy of an **e-invoice** must carry « Copie de la facture électronique enregistrée auprès de l'organisme agréé sous le numéro de référence unique… ». This is the only official copy-marking rule found. It covers e-invoices, **not till tickets**, so it doesn't settle « DUPLICATA » on a reprint. | idaraty.tn, "Utilisation de la facture électronique" (last update 2026-11-09; cites LF 2026 art. 53) | 🟡 |
| A reprinted till ticket must be marked « DUPLICATA »; a customer may receive only a duplicate | Not found | ⚠️ (Q5a, Q5b) |
| An obligation to hand a ticket to every customer (forfait or réel) | Not found | ⚠️ (Q22) |
| Correcting a wrong payment method (refund + new sale, or a correction record) | No legal text expected; accounting practice | ⚠️ (Q23) |
| The full text of the VAT Code (art. 18) | Consolidated PDFs exist on chaexpert.com (2016, 2018, 2022), an accounting firm's site, not an official publication. Our tools couldn't extract their text. | Not read: get a readable official copy, or ask the accountant |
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
- Ministère des Finances, "Aperçu général sur la fiscalité" (no date, partly stale; read 2026-12-05): https://www.finances.gov.tn/fr/apercu-general-sur-la-fiscalite
- Portail de l'administration tunisienne, "Utilisation de la facture électronique" (last update 2026-11-09; read 2026-12-05): https://www.idaraty.tn/fr/procedures/utilisation-de-la-facture-electronique
- Tuniscope (23/01/2026), art. 18 invoice mentions: https://www.tuniscope.com/article/423074/business/economie/facturation-electronique-132422
