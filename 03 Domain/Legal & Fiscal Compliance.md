---
status: draft
updated: 2026-12-06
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
5. *Added 2026-12-06.* **Cash rounding: no Tunisian rule found either way.** Rounding cash to 10 millimes is street practice (the 1, 2 and 5 millime coins are still legal tender ⚠️ but unused ⚠️, from press and the product owner's observation). It isn't a no-go; how to record it is an accountant question (Q16). See [[#Cash denominations and cash rounding (added 2026-12-06)]].

## Currency
- **Tunisian dinar (TND) = 1000 millimes**: amounts have **3 decimals**. Stored as integer millimes ([[Business Rules]] BR-003).

## Cash denominations and cash rounding (added 2026-12-06)
> Why: the product owner reports that 10 millimes is the smallest coin used at the counter, so in practice every cash sale whose total doesn't end in 0 (typically any weighed item) can't be paid exactly. There is no data on how often that happens. ([[Payments]] item 6, ADR-010 §8, ADR-014 (proposed), A4, Q16).
> **Source limits:** the BCT website has **no denomination page** our tools could reach (home page, indicators page and money museum checked 2026-12-06). The BCT 2025 annual report was downloaded (copy hosted by leaders.com.tn), but its text couldn't be extracted. So every denomination fact below comes from **press reports quoting BCT communiqués or the BCT annual report**: ⚠️, even when several outlets agree. Reading the 2025 annual report's circulation table would turn most rows into ✅.

### Banknotes and coins in circulation
| Finding | Source (date) | Status |
|---|---|---|
| **Banknotes in circulation at end 2025: 5, 10, 20 and 50 DT**, nothing else. Values outstanding: 50 DT 8 805.0 MDT, 20 DT 12 939.2 MDT, 10 DT 4 512.5 MDT, 5 DT 94.5 MDT. | Tunisie Numérique (06/05/2026), table from "a recent BCT report" (2025 data) | ⚠️ (press quoting the BCT) |
| Recent banknote issues, all circulating **alongside** the older notes of the same value (no withdrawal announced): 50 DT type 2022 from 23/09/2025; 10 DT type 2020 reprint from 17/10/2025; 20 DT type 2017 reprint from 16/02/2026; **5 DT type 2022 from 10/04/2026**, « ayant cours légal et pouvoir libératoire ». | L'Économiste Maghrébin (10/04/2026); allAfrica (24/09/2025); webdo (search summaries) | ⚠️ |
| **No 100 DT note.** The only mention found is a 2016 article saying one was "under study". | webdo (2016); no BCT issue found | ⚠️ (absence) |
| **5 DT exists both as a coin and as a note**, both outstanding in 2025 (coins 149 MDT, notes 94 MDT). The 5 DT and ½ DT coins were (re)issued from 23/03/2022 « ayant cours légal et pouvoir libératoire », alongside the existing coins. | Tunisie Numérique (06/05/2026); managers.tn (07/04/2022, quoting the BCT communiqué of 21/03/2022) | ⚠️ |
| **Coins outstanding at end 2025 (value):** 5 DT 149.4 MDT · 2 DT 72.2 MDT · 1 DT 165.6 MDT · **500 millimes 67.5 MDT** · **200 millimes 13.0 MDT** · 100 millimes 34.1 MDT · 50 millimes 10.6 MDT · 20 millimes 8.5 MDT · 10 millimes 2.5 MDT · **5 millimes 2.2 MDT** · 2 millimes 0.07 MDT · 1 millime 0.06 MDT. Total 525.7 MDT. | Tunisie Numérique (06/05/2026) | ⚠️ |
| *Reading note:* the article calls these figures "unités", but they are **dinar values**. Two checks:<br>(1) **the stronger one:** dividing by face value gives the piece counts the BCT gave in 2019 (5 millimes: 2 202 513 DT ÷ 0.005 = **440 million pieces**, 2019: 440 million; 1 millime: 60.3 million, 2019: 60.2 million; 2 millimes: 36.6 million, 2019: 36.5 million);<br>(2) **the weaker one:** the notes rows rounded to 0.1 MDT give 8 805.0 + 12 939.2 + 4 512.5 + 94.5 = 26 351.2 MDT. Coins add 525.7 MDT (525 675 219 DT). The rows therefore sum to 26 876.9 MDT, against a published total of 26 876.8: equal within the rounding of the rows (0.1 MDT). Unrounded, 26 351.106 + 525.675 = 26 876.781 MDT. This check is weak because the article may have computed its own total from the same rows. | Own arithmetic; webdo (08/04/2019, BCT figures at 04/04/2019) | inference |
| Recent coin issues: 2 DT and 200 millimes (12/2013); 10, 20, 50 millimes (BCT circular 2018-02 of 16/03/2018, from 19/03/2018, citing arts. 13–15 and 63 of law 2016-35 on the BCT statute); 100 millimes (02/2019); 1 DT and 200 millimes (08/2020); 5 DT and ½ DT (03/2022); **2 DT, 100 and 50 millimes from 09/07/2024**, « cours légal », alongside existing coins. | managers.tn (09/07/2024); webdo; regalert.today copy of circular 2018-02 (search summary, not read in full) | ⚠️ |
| **1, 2 and 5 millime coins: still legal tender** (no withdrawal found; the BCT still lists them as outstanding). | webdo (08/04/2019: « restent valides », attributed to the BCT); Tunisie Numérique (06/05/2026: « continuent officiellement de circuler »); webdo (29/05/2026: « aucune décision officielle n'a acté la suppression ») | ⚠️ (no BCT text read; consistent across 2019–2026) |
| **1, 2 and 5 millime coins: not in practical use at the counter.** Their outstanding stock has not moved since 2019 (see the reading note), which fits coins neither issued nor returned. Press: « extrêmement rare » (2026), « sans aucune valeur réelle sur le marché » (2022). The product owner observes 10 millimes as the smallest coin used in shops. | Tunisie Numérique (06/05/2026); L'Économiste Maghrébin (23/09/2022); product owner (2026-12-06) | ⚠️ (practice, not law) |
| **10, 20 and even 50 millime coins are scarce at the counter**; cashiers round « faute de petite monnaie ». Some large stores turn unreturned millimes into loyalty points. | webdo (29/05/2026); La Presse (17/09/2026) | ⚠️ (press) |

**What this means for the product:**
- **Banknote keys:** 5, 10, 20, 50 DT cover every note in circulation. A 5 DT key covers the coin and the note alike.
- **The 10-millime cash step is a practice, not a legal limit.** 1, 2 and 5 millime coins are still legal tender (⚠️), so a customer *could* pay 17,427 exactly. A till that can only record cash in multiples of 10 millimes would then record a rounding that didn't happen. Rare, but it's a correctness gap in "cash always a multiple of 10" (decision for the product owner, Q16e).
- **The product owner's coin list is incomplete, not wrong:** 200 and 500 millime coins and the 5 DT coin also circulate. None of them changes the 10-millime step.

### Rounding of cash payments
| Finding | Source (date) | Status |
|---|---|---|
| **No Tunisian text found** on rounding cash payments, on a minimum unit for cash settlement, on a duty to give exact change, or on how a retailer records a rounding difference. Searched in French and Arabic: VAT Code (as far as read), Ministry of Commerce, BCT. | Searches 2026-12-06 | ⚠️ (not found) |
| **No text found** making refusal of legal-tender coins an offence; the only Penal Code article cited about money is art. 185 (counterfeiting). | Searches 2026-12-06; allAfrica (23/03/2026) | ⚠️ (not found) |
| **Practice: rounding mostly in the seller's favour.** Examples: 4,990 paid with 5,000, the 10 millimes not returned; 190-millime bread paid 200. Rounding down for the customer is described as rare. The press calls it a real coin shortage, not systematic fraud. | La Presse (17/09/2026) | ⚠️ (press) |
| An **Institut national de la consommation** study (2017) put the 10 millimes not returned on bread at about 12 billion millimes a year. The consumer organisation (ODC) criticises the practice. The press attributes to BCT data that 10, 20 and 50 millime coins are available to merchants on request. | Webmanager Center (12/03/2020); alikhbariaattounsia.com (no date read) | ⚠️ (press) |
| Other jurisdictions have formal cash-rounding rules (e.g. French Polynesia's DGAE publishes one). **Context only, not evidence for Tunisia.** | service-public.pf (title seen in search, not read) | context |

**What this means for the product:**
- **Not a no-go.** Nothing found forbids rounding a cash payment, and nothing prescribes how to record it. The proposed recording (exact ticket total and VAT, a separate « Arrondi » payment line of at most ±9 millimes, a Z total) is a **design choice to confirm with the accountant (Q16)**, not a legal requirement we've found.
- **Practice goes beyond ±9 millimes.** A 4,990 ticket paid 5,000 with no change given leaves 10 millimes that no rounding line records. Under the proposed design, that shows up as a **cash count difference at Z**, which is the honest place for it. No design change is needed, but the product owner should expect small positive differences at Z in shops short of coins.
- **Direction of rounding.** The press and the consumer organisation criticise rounding that always favours the shop. No text found forbids it, but **price regulation was not researched**, so collecting up to 9 millimes above the displayed price is still open (Q16f). A till whose default always rounds up would build that practice in (decision for the product owner).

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

*Cash denominations and rounding (read 2026-12-06):*
- BCT, "Indicateurs" (circulation 29 384 MDT at 03/12/2026; no denomination detail): https://www.bct.gov.tn/bct/siteprod/indicateurs.jsp
- BCT annual report 2025 (copy hosted by Leaders, July 2026; downloaded, text not extractable with our tools): https://www.leaders.com.tn/uploads/FCK_files/BCT%20-%20R%20A%202025-%20FR%20---%20PUBLICATION%20JUILLET%202026.pdf
- Tunisie Numérique (06/05/2026), 1, 2 and 5 millime coins, 2025 table by denomination: https://www.tunisienumerique.com/tunisie-les-pieces-de-1-2-et-5-millimes-toujours-en-circulation-malgre-leur-quasi-disparition/
- webdo (08/04/2019), BCT figures for 1, 2, 5 millime coins: https://www.webdo.tn/fr/actualite/national/le-saviez-vous-la-piece-de-1-millime-toujours-valide/150560/
- L'Économiste Maghrébin (23/09/2022), 5 millimes = 21 % of coins: https://www.leconomistemaghrebin.com/2022/09/23/le-dourou-5-millimes-represente-21-des-pieces-de-monnaies-en-circulation/
- managers.tn (07/04/2022), 5 DT and ½ DT coins: https://managers.tn/2022/04/07/la-banque-centrale-injecte-de-nouvelles-pieces-de-monnaie-sur-le-marche/
- managers.tn (09/07/2024), 2 DT, 100 and 50 millime coins: https://managers.tn/2024/07/09/bct-ce-qui-change-dans-la-monnaie-tunisienne-a-savoir
- L'Économiste Maghrébin (10/04/2026), 5 DT note type 2022: https://www.leconomistemaghrebin.com/2026/04/10/bct-un-nouveau-billet-de-banque-de-cinq-dinars-en-circulation/
- allAfrica (24/09/2025), 50 DT note type 2022: https://fr.allafrica.com/stories/202509240337.html
- BCT circular 2018-02 (10, 20, 50 millime coins), third-party copy, not read in full: https://regalert.today/document/5b527dcf-059f-45c1-a51e-18399c2ca540/text
- webdo (29/05/2026), 10, 20, 50 millimes scarce: https://www.webdo.tn/fr/actualite/national/tunisie-10-20-et-50-millimes-la-petite-monnaie-en-voie-de-disparition/398778/
- La Presse (17/09/2026), millimes not returned: https://www.lapresse.tn/2026/09/17/consommation-ces-10-et-20-millimes-jamais-rendus-dans-les-supermarches/
- Webmanager Center (12/03/2020), INC study on bread change: https://www.webmanagercenter.com/2020/03/12/446072/12-milliards-de-millimes-total-des-10-millimes-non-rendus-sur-le-prix-de-la-baguette/
