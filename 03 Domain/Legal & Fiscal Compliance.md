---
status: draft
updated: 2026-12-07
---
# Legal & Fiscal Compliance

> 🇹🇳 First market: **Tunisia**.
> Each finding has a **source**, a **date** and a **status**:
> - ✅ **verified**: read in the official text;
> - 🟡 **official notice**: Ministry of Finance page, but not the legal text itself;
> - ⚠️ **unverified**: press or vendor sources only, or not found. Never design on it until the accountant confirms.
> - *Added 2026-12-06:* **✅ (DGELF)**: read in the **official consolidated code** published by the Ministry of Finance (DGELF) on jibaya.tn. It is official, but it is a consolidation, not the JORT, and it stops at its update date (the VAT Code copy is "à jour au 1er janvier 2023", so LF 2024–2026 changes are not in it).
> - *Added 2026-12-06:* **✅ (copy)**: read in a non-official consolidation (lois.tn) that agrees with an official text where both were read. Good enough to design on, not to quote in a dispute.
> - *Added 2026-12-06 (review fix):* **✅ (DGI copy)**: read in a copy of the text that the DGI / Ministry of Finance publishes on jibaya.tn, not in the JORT itself. Official publisher, but not the authentic publication.
> - *Added 2026-12-06 (review fix):* **✅ (reading)**: a conclusion we draw **directly** from ✅ texts quoted in the rows next to it, where we found no other reading. It is not a quote and never counts as plain ✅: the accountant confirms it before anything fiscal is built on it alone.
> - *Added 2026-12-06 (review fix):* **inference**: a conclusion that needs a step the texts don't state. Never design on it alone.
> - *Added 2026-12-06 (review fix):* for laws, decrees and arrêtés, **the Arabic text is the authentic one**. Every text in this note was read in French; jort.tn states that its French pages are an automatic transcription and that only the Arabic text is authoritative. Where a reading turns on wording (R3, art. 1 §II 11), the Arabic has to be checked by a person (Q24a).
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

### Summary update 2026-12-06 (after the research round below)
Items 2 and 3 above are now backed by official texts. Details and quotes: [[#Research round 2026-12-06 (three AI reports, verified)]].
- **Item 2 → ✅ (reading) for the NACEF scope** (drawn from the positive definition, R1); **"no other register obligation" still ⚠️ (Q1a).** NACEF covers only businesses that sell prepared or ready-to-eat food or drink **and** offer on-site consumption, as a main or secondary activity (arrêté of 14/10/2025 art. 1, JORT n° 125; decree 2019-1126 art. 1). A grocery or supérette **without on-site consumption is outside**. **Still a no-go trigger:** a supérette that adds a coffee machine or ready meals **with** a place to consume them could fall inside ("à titre … secondaire"). ADR-006's "no on-site consumption" must stay a hard condition of the v1 customer.
- **Item 3 → 🟡.** The official procedures portal lists the e-invoicing obligations; retail sales to consumers are not among them, and medicine and fuel sales are covered "sauf les détaillants" (idaraty.tn, updated 2026-11-09).
- **New, major: most of a grocery's food sales are VAT-exempt at retail.** VAT Code art. 1 §II 11 (✅ DGELF): retailers become VAT-liable from **100 000 DT** of annual turnover, but **food (except alcohol), price-homologated products and medicines are exempt** when sold at retail (reading 🟡, Q24a; text as of 1/1/2023, LF 2024–26 unchecked). So "Exonéré" is the main VAT code of a grocery, not an edge case. Non-food (cleaning, hygiene) stays taxable. **Exempt is a legal category of its own:** the Code has no 0 % rate (art. 7), and exempt sales give no deduction right (art. 9).
- **New, major: the retailer's daily document is a "facture globale".** VAT Code art. 18 II (✅ DGELF): a VAT-liable retailer invoices professional buyers and anyone who asks, and **every day issues one global invoice** for the other sales. Retailers without compliant accounting record that turnover daily « sur la base de l'arrêté de caisse ». This is the first official text that gives a till's daily closing a legal role for our business type. And art. 6 I 11) lets the VAT on those sales be computed from **purchase ratios**, not from the till's per-rate split.
- **New: retention 10 years ✅** (law 96-112 art. 25, JORT); invoices at least 3 years (law 2015-36 art. 33).
- **New: displayed price = cash price, all taxes included ✅** (law 2015-36 art. 29). Confirms ADR-010 A1. It also bears on ADR-014. Our reading of « prix au comptant » is a cash price as opposed to a credit price, not a price exact to the millime, so art. 29 neither allows nor forbids rounding (✅ (reading)); it is the text to weigh against rounding cash **up** (Q16f).
- **No new no-go** for grocery / supérette retail.

### Summary update 2026-12-07 (trade register)
- **« Registre de commerce » is outdated.** Law 2018-52 (JORT n° 89, 06/11/2018, ✅) repealed law 95-44 on the registre du commerce (art. 64), replaced the old registration numbers (art. 62) and made the **tax identifier the enterprise's single identifier** (art. 14). The commercial register lives on as a sub-register of the RNE (art. 8). Invoices must show the RNE number (art. 50, fine 250–10 000 DT, art. 58); whether a till ticket must is open (Q5d). Not a no-go. Details: [[#Trade register: RC or RNE (added 2026-12-07)]].

## Research round 2026-12-06 (three AI reports, verified)
> **Inputs:** three AI research reports (ChatGPT, Gemini, Claude), kept unchanged as unverified input in `03 Domain/Research inputs/` ([[2026-12-06 ChatGPT]], [[2026-12-06 Gemini]], [[2026-12-06 Claude]]). The reports are **not sources**. Every row below was re-read in the source named, on 2026-12-06, and quoted in the original language. A row that could not be opened stays ⚠️, whatever the reports said.
> **Reading limits:** official PDFs were read as extracted text. The decree 2019-1126 is the DGI's processed copy ("1126 traité fr.pdf"), not the JORT page. The VAT Code is the DGELF consolidation as of 1 January 2023: **changes made by LF 2024, LF 2025 and LF 2026 are not in it**.
> **Review fix (2026-12-06):** quotes were added to every ✅ row that lacked one. The DGELF PDF could not be re-extracted on this round (our tools no longer return its text), so the added VAT Code quotes come from **lois.tn**, whose pages also say « Mis à jour au 1er janvier 2023 », and are graded ✅ (copy). The quotes were extracted by the fetch tool from the page, in short pieces; they were not typed from a printed copy. **Tableau A and B entries could not be quoted** and are downgraded to ⚠️ until they are.

### R1. NACEF scope (decree 2019-1126 art. 1, arrêté of 14/10/2025)
| Finding | Source (date) | Status |
|---|---|---|
| Decree art. 1: « Les entreprises prestataires de services de consommation sur place … doivent mettre en place « une caisse enregistreuse » ». | Décret gouvernemental n° 2019-1126 du 26/11/2019, DGI copy: https://jibaya.tn/wp-content/uploads/2025/10/1126%20trait%C3%A9%20fr.pdf | ✅ (DGI copy) |
| Arrêté art. 1 defines the businesses covered: those that act « à titre principale ou secondaire, de vente de nourriture et/ou de boissons préparés ou prêts à la consommation et fournissent à leurs clients des services de consommation sur place. » | Arrêté du ministre des finances du 14/10/2025, JORT n° 125, p. 2664: https://jort.tn/view/journal-officiel/fr/2025/125/arrete-2025-10-14-fixant-criteres-classification-entreprises-prestataires-services/ (also https://jibaya.tn/wp-content/uploads/2025/10/arrete-14Oct25.pdf) | ✅ |
| Phases (arrêté art. 2): « Les entreprises prestataires de services de consommation sur place doivent se conformer avec les dispositions du décret gouvernemental n° 2019-1126 … dans les délais suivants : » from 1/11/2025, « Les personnes morales exerçant les activités suivantes : » « Restaurants classés touristiques, » « Salons de thé, » « Cafés de deuxième et troisième catégorie. »; from 1/7/2026, « Les autres personnes morales exerçant les activités de prestation de services de consommation sur place »; from 1/7/2027, « Les personnes physiques soumises au régime réel et au dépôt des déclarations mensuelles d'impôts »; from 1/7/2028, « Les autres personnes physiques exerçant les activités de prestation de services de consommation sur place ». Upgrades the 🟡 row in the NACEF table below. | Same (JORT French page, quote re-read 2026-12-06; the page states its French text is an automatic transcription, Arabic authentic) | ✅ |
| **Verdict:** the test has two parts, both needed: (1) selling prepared or ready-to-eat food or drink, and (2) providing on-site consumption. A grocery or supérette with no on-site consumption fails (2), so it is **outside**. No text says "épiceries are excluded"; the conclusion follows from the positive definition. | Reading of the two texts above | ✅ (reading) |
| **Caveat, possible no-go:** "à titre … secondaire" means a supérette that sells coffee, sandwiches or ready meals **and** gives a place to consume them would be covered, from 1/7/2026 (company) or 1/7/2027–2028 (individual). | Same | ✅ (reading); where "a place to consume" starts (a standing shelf? two chairs?) is not defined: ⚠️, Q2 |
| Legal basis art. 59 ter Code IRPP/IS (cited by ChatGPT and Claude, from lois.tn and the arrêté's visas). | Not read | ⚠️ |

### R2. Consumer law: law 2015-36 art. 29 and 33
| Finding | Source (date) | Status |
|---|---|---|
| Art. 29: « Le prix affiché est le prix au comptant toutes taxes comprises et en monnaie nationale. » **Confirms ADR-010 A1** (shelf price is TTC) as a legal rule, not only practice. | Loi n° 2015-36 du 15/09/2015, JORT n° 77 (25/09/2015): https://jort.tn/view/journal-officiel/fr/2015/77/loi-2015-36/ | ✅ |
| Art. 29: « Le détaillant ou prestataire de service est tenu de délivrer la facture à tout consommateur qui en fait la demande. » So the till must be able to produce an **invoice on request** for any customer. | Same | ✅ |
| Art. 29 also makes an invoice compulsory for some sectors or above an amount: « La facture est obligatoirement délivrée pour les achats effectués dans certains secteurs » … « La liste des secteurs et le seuil du montant sont fixés par arrêté du ministre chargé du commerce. » **That arrêté was not found.** | Same; arrêté not found | ✅ that it exists in the law; content ⚠️ (Q28c) |
| Art. 33: the invoice mentions (number, parties, tax IDs, dates, quantity, designation, unit price HT, payment terms, VAT rates and amounts, discounts), and « Le vendeur et l'acheteur doivent la conserver pour une période minimale de trois ans ». Which sales art. 33 covers (all, or between professionals) was not noted in this reading. | Same | ✅ (retention quote); scope ⚠️ |
| Art. 46: « Sont punis d'une amende de 50 dinars à 2.000 dinars : » among others the breaches on price display and invoicing to consumers « tels que prévus respectivement aux articles 29 et 30 de la présente loi », and on invoicing « tels que prévus par l'article 33 de la présente loi ». | Same (re-read 2026-12-06) | ✅ (amount and the articles named; the full wording of each paragraph not read). That refusing an invoice on request falls under it: ✅ (reading) |
| **Nothing in the law on rounding** a price or a cash payment. | Same (whole law read) | ✅ (absence) |

### R3. VAT Code: the retail food exemption
| Finding | Source (date) | Status |
|---|---|---|
| Art. 1 §II 11): VAT applies to « La vente des produits en l'état par les commerçants détaillants qui réalisent un chiffre d'affaires annuel global égal ou supérieur à 100000 dinars. Ce seuil couvre toutes les ventes quel que soit leur régime fiscal. » | Code de la TVA, DGELF consolidation « à jour au 1er janvier 2023 »: https://jibaya.tn/wp-content/uploads/2024/02/Code-de-la-taxe-sur-la-valeur-ajoutee-2023_compressed.pdf | ✅ (DGELF) |
| Same paragraph: « Sont exonérés de la taxe sur la valeur ajoutée lors de la vente par les commerçants détaillants, les produits alimentaires à l'exclusion des boissons alcoolisées, vins et bière et les produits soumis au régime de l'homologation administrative des prix et les médicaments et les produits pharmaceutiques ». Footnote (LF 2021 art. 25): VAT on medicines « au stade du gros et du détail » abandoned. | Same | ✅ (DGELF) |
| **How to read it:** the list after « à l'exclusion de » covers only the alcohol items; **price-homologated products and medicines are exempt too**, not excluded from the exemption. Three supports: (1) the Ministry's FAQ lists retail VAT « à l'exclusion des produits alimentaires, des médicaments et produits pharmaceutiques et des produits soumis à l'homologation administrative des prix », i.e. all three outside VAT (🟡); (2) the medicine footnote only makes sense if medicines sit inside the exemption (inference); (3) grammar of the French: « et les produits soumis … » can be read as a second subject of « Sont exonérés » (reading). ChatGPT read it the other way (homologated products excluded from the exemption); Gemini read it as we do; a small-model parse of the Arabic lois.tn text also said "excluded". **None of these AI readings is evidence, in either direction.** The Arabic (authentic) text has not been read by a person; ask the accountant to confirm on the Arabic (Q24a). | finances.gov.tn, « Quels sont les secteurs soumis à la TVA ? » (no date; footer © 2019; read 2026-12-06): https://www.finances.gov.tn/fr/node/890 ; French wording: DGELF consolidation (row above) | The French wording is ✅ (DGELF). The FAQ is 🟡. Our reading rests on the FAQ, so it is 🟡 at most, open until a person reads the Arabic (Q24a). |
| Art. 2 III (LF 2022 art. 33): retailers selling alcoholic drinks are VAT-liable « nonobstant les dispositions du paragraphe premier du numéro 11 de l'article premier du présent code », i.e. notwithstanding the paragraph that sets the 100 000 DT threshold. | DGELF consolidation; quote from lois.tn art. 2 (« Mis à jour au 1er janvier 2023 »): https://www.lois.tn/code/tva/art/2 | ✅ (DGELF), quote ✅ (copy) |
| So a grocery that sells beer is liable **whatever its turnover**, at least on its alcohol sales (which sales: Q25). | Reading of the row above | ✅ (reading) |
| Art. 7 rates: « Sont soumis à la taxe sur la valeur ajoutée au taux de 19% » the operations not subject to another rate; « au taux de 7 %, les opérations portant sur les biens et les services repris au tableau "B" figurant en annexe 2 »; « au taux de 13% les opérations suivantes : », a list that includes « Gaz de pétrole, propane et butane conditionné dans des bouteilles d'un poids net n'excédant pas treize kilogrammes » and « La vente de l'électricité basse tension destinée à la consommation domestique. » Upgrades the ⚠️ rates row in the VAT table below (as of 1/1/2023; LF 2024–2026 not checked). | DGELF consolidation; quotes from lois.tn art. 7 (« Mis à jour au 1er janvier 2023 »): https://www.lois.tn/code/tva/art/7 | ✅ (DGELF), quotes ✅ (copy) |
| **No 0 % rate** in art. 7. | Whole article read (lois.tn, DGELF) | ✅ (absence, as of 1/1/2023) |
| Art. 9 I: « La taxe sur la valeur ajoutée qui a effectivement grevé les éléments du prix d'une opération imposable est déductible ». Art. 9 II 1: « Pour les assujettis qui n'acquittent pas la taxe sur la valeur ajoutée sur la totalité de leurs affaires, » « le montant de la taxe dont la déduction est susceptible d'être opérée, est calculé selon un pourcentage » whose denominator includes « les recettes provenant d'affaires exonérées ». Art. 2: « Sont exclues du droit à l'option les personnes qui réalisent des opérations exonérées de la taxe sur la valeur ajoutée. » (with exceptions for exempt exports and for suppliers of VAT-liable buyers). | DGELF consolidation; quotes from lois.tn art. 9 and art. 2 (« Mis à jour au 1er janvier 2023 »): https://www.lois.tn/code/tva/art/9 ; https://www.lois.tn/code/tva/art/2 | ✅ (DGELF), quotes ✅ (copy) |
| **Exempt is a legal category of its own:** an exempt sale gives no deduction and reduces the pro-rata; it is not a taxable sale. | Reading of the art. 7 and art. 9 rows | ✅ (reading) |
| A "0 %" sale would be a taxable sale at a nil rate, which the Code does not provide at retail. | Reading of the art. 7 row | inference |
| **What this means for the `EXEMPT` code:** the texts show exempt is a distinct category, which supports the product owner's 2026-12-06 decision to keep `EXEMPT` as its own VAT code ([[ADR-010 Money VAT rounding and Z report]], §5 note). They do **not** by themselves prove that tickets or the Z need a separate exempt line or column: that is a design choice, to check with Q5c and Q26a. | Reading | inference |
| Tableau A (exempt at every stage) includes flour, semolina, bread, couscous, ordinary pasta (n° 41), olive oil and edible vegetable oils (n° 43–44), fresh milk (n° 1). Tableau B (7 %) includes tomato paste, harissa, sardines (n° 5), **ordinary soap (n° 6)**, sugar (n° 9 bis), finished pharmaceutical products (n° 4). At retail, the food items of Tableau B are exempt under §II 11; **non-food items such as ordinary soap stay at 7 %**. | DGELF consolidation, read 2026-12-06 (PDF p. 60–84); **no quote kept**, and the PDF could not be re-read on the review fix; lois.tn does not reproduce the tables | ⚠️ until quoted (downgraded from ✅ (DGELF) on review); Q30 |
| **What a grocery's VAT codes look like** (reading): food → Exonéré; non-food → 19 % (most), 7 % (e.g. ordinary soap), 13 % (butane bottles, if the shop sells them and they aren't price-homologated); alcohol → 19 %. A shop below 100 000 DT that sells no alcohol is **not VAT-liable for resale** under §II 11. | Reading of the rows above | inference; Q24, Q25, Q30 |
| Art. 10 3): no deduction of VAT on « les marchandises, biens et services dont le montant est supérieur ou égal à 5.000 dinars hors taxe sur la valeur ajoutée » when paid in cash (the payment condition follows in the text; not quoted). Concerns the shop's purchases, not the till. | DGELF consolidation; quote from lois.tn art. 10 (« Mis à jour au 1er janvier 2023 »): https://www.lois.tn/code/tva/art/10 | ✅ (DGELF), quote ✅ (copy); the cash condition not quoted, context only |

### R4. Decree 2019-1126 art. 4, 6 and 7 (NACEF tills only)
| Finding | Source (date) | Status |
|---|---|---|
| Art. 4: the till must not allow anyone to modify or erase recorded operations (« modifier ou d'effacer les opérations effectuées »). | Decree, DGI copy (above) | ✅ (DGI copy) |
| Art. 6: the till produces « un rapport électronique quotidien de clôture de compte, un rapport électronique financier des recettes et des ventes ayant eu lieu au cours de la journée ». Contents not listed in the decree (probably in the *cahier des charges*). | Same | ✅ (DGI copy) |
| Art. 7, ticket mentions: numéro de ticket; identifiant du module des données fiscales; date de l'opération; raison sociale, nom commercial et matricule fiscal; type de l'opération (achat, remboursement, formation); « type de ticket (normal, copie avec un numéro différent, pro-forma) »; liste des achats, quantité et **prix hors taxes**; montant total; « montant et taux des taxes »; mode de paiement; « montant payé par le client et montant rendu, code QR ». | Same | ✅ (DGI copy) |
| **Scope:** NACEF tills only. For a grocery it is **not a legal requirement**, but it is the only official ticket model in Tunisia. Two points differ from our current ticket: prices **HT** per line, and a reprint is a "copie" **with a different number** (not the same number marked DUPLICATA). | Reading of art. 1 and art. 7 | ✅ (reading) for the scope; use as a model: decision for the product owner |
| No official ticket-mentions list for **non-NACEF** retailers was found by any of the three reports or by this round. The shop 02 field sample (no matricule fiscal, no VAT rate) fits that. | All sources above | ⚠️ (absence) |

### R5. Stamp duties
| Finding | Source (date) | Status |
|---|---|---|
| CDET art. 117-I-10°: « Les tickets de vente délivrés aux clients par les grandes surfaces commerciales … et les magasins à rayons multiples relevant de la direction des grandes entreprises ou de la direction des moyennes entreprises ou … sous franchise d'une marque ou d'une enseigne commerciale étrangère » : **« 100 millimes sur chaque ticket de vente »**. Added by LF 2022 art. 54 (décret-loi n° 2021-21 du 28/12/2021), from 1/2/2022. Upgrades the "amount ⚠️" row in the stamp table below. | lois.tn, CDET art. 117 (updated 1/1/2025): https://lois.tn/code/det/art/117?ed=fr&lang=fr ; LF 2022 art. 54: https://lois.tn/doc/38627 | ✅ (copy) |
| **Scope:** large stores (as defined by the town-planning code), multi-department stores **under the DGE or DME** (large/medium-business tax offices), and foreign-brand franchisees. A neighbourhood grocery or ordinary supérette is not in it. A supérette chain under the DME, or a foreign-brand franchise, would be. Claude's report placed it in "art. 135 bis" (from the press): wrong article. | Same | ✅ (copy) scope; whether a given client is "DME" is a per-shop fact |
| Who bears the 100 millimes (added to the customer's total or paid by the shop), and whether it must be printed: not found. | — | ⚠️ (Q6) |
| LF 2026 art. 20: 50 % of this ticket duty goes to social security; new n° 6 bis for invoices of large stores (1.500 / 2.000 DT). Already ✅ in the stamp table below. | LF 2026, JORT n° 148 | ✅ |
| General invoice stamp (art. 117-I n° 6): 1 DT in the text read, but **amended by LF 2023 art. 69**; the current amount was not read. The "grande surface = more than 1 500 m²" definition is press only. | lois.tn (above); press via Claude's report | ⚠️ (Q7) |

### R6. Retention
| Finding | Source (date) | Status |
|---|---|---|
| Law 96-112 (accounting system of companies) art. 25: « Les états financiers relatifs à un exercice comptable ainsi que les documents, les livres, les balances et les pièces justificatives y afférentes sont conservés pendant dix ans au moins. » (The Arabic text is the authentic one.) Upgrades the "believed to be 10 years" row below. | JORT n° 105 (31/12/1996), p. 2578: https://jort.tn/view/journal-officiel/fr/1996/105/loi-96-112/ | ✅ |
| Ministry FAQ: « Les registres et les documents comptables doivent être conservés pendant une période qui ne peut être inférieure à dix ans. » | finances.gov.tn, « Quelle est la durée de conservation de la comptabilité ? » (no date; read 2026-12-06): https://www.finances.gov.tn/ar/node/940 | 🟡 |
| Whether tickets, Z reports and the till journal count as « pièces justificatives » (so 10 years), and whether electronic-only storage is accepted: not stated. | — | ⚠️ (Q12) |

### R7. Coins of 1, 2 and 5 millimes: discharging power
| Finding | Source (date) | Status |
|---|---|---|
| ChatGPT quotes law 58-109 (18/10/1958) art. 2 from the BCT's 2024 compilation: « Le pouvoir libératoire des pièces de monnaie est limité à : cent … millimes pour les pièces de un et deux … millimes, un demi-dinar pour les pièces de cinq … millimes … ». A search-engine summary of another BCT compilation gives the same limits (1 and 2 millimes: 100 millimes; 5: ½ DT; 10: 1 DT; 20: 2 DT; 50: 5 DT; 100: 10 DT). | BCT, « Réglementation bancaire » 2024: https://www.bct.gov.tn/bct/siteprod/documents/2024_Reglementation_Bancaire.pdf (over 10 MB, could not be fetched); https://www.bct.gov.tn/bct/siteprod/documents/reg_bancaire.pdf (fetched, 6 MB, no text extracted) | ⚠️ (not opened; plausible, two consistent summaries) |
| If confirmed: these coins are legal tender **within a limit per payment**. A customer could pay 17,427 exactly with up to 100 millimes of 1- and 2-millime coins or up to 500 millimes of 5-millime coins. It strengthens the ADR-014 point that an **exact cash payment** must stay possible (Q16e). It changes nothing else. | Reading | inference |

### R8. Daily global invoice and VAT on retail sales (VAT Code art. 18 and art. 6)
| Finding | Source (date) | Status |
|---|---|---|
| Art. 18 II: « Les assujettis à la taxe sur la valeur ajoutée autres que ceux soumis au régime forfaitaire sont tenus, sauf dans le cas où le contrat fait foi, d'établir une facture pour chacune des opérations qu'ils effectuent. » | DGELF consolidation; same wording on lois.tn (updated 1/1/2023): https://www.lois.tn/code/tva/art/18 | ✅ (DGELF), ✅ (copy) |
| Invoice mentions (art. 18 II): « la date de l'opération ; » « l'identification du client et son adresse ainsi que le numéro de sa carte d'identification fiscale » (the rest of the sentence concerns a client who must file a déclaration d'existence; not quoted); « le numéro de la carte d'identification fiscale d'assujetti à la taxe sur la valeur ajoutée » (the seller); « la désignation du bien ou du service et le prix hors taxe ; » « les taux et les montants de la taxe sur la valeur ajoutée. » Upgrades the ⚠️ invoice-mentions row below. | Same; quotes from lois.tn art. 18 (re-read 2026-12-06) | ✅ (DGELF), quotes ✅ (copy) |
| Retailers: invoices are due for sales to the State and public bodies, VAT-liable persons, companies and BIC/BNC individuals, « ainsi qu'aux autres ventes réalisées par les commerçants détaillants chaque fois que le client demande la facture. Pour les ventes réalisées à des personnes, autres que celles visées au présent paragraphe, le commerçant détaillant est tenu quotidiennement d'établir une facture globale. » | Same (both copies) | ✅ (DGELF), ✅ (copy) |
| Retailers without accounting that complies with the accounting law must record, day by day, purchases, invoiced turnover, and the turnover under global invoices « sur la base de l'arrêté de caisse », and their stock once a year. | DGELF consolidation | ✅ (DGELF) |
| Art. 18 III: « d'utiliser des factures numérotées dans une série ininterrompue ». Invoices only; nothing on tickets. | DGELF consolidation | ✅ (DGELF) |
| Art. 6 I 11): for retail VAT payers, VAT per rate is computed « sur la base du chiffre d'affaires mensuel provenant des ventes pour lesquelles des factures ont été délivrées » and, for global-invoice sales, « sur la base d'une assiette résultant de l'application de pourcentages au chiffre d'affaires mensuel relatif aux ventes pour lesquelles il a été délivré des factures globales … Ces pourcentages sont fixés sur la base des achats soumis à chaque taux par rapport au montant global des achats mensuels. » Whether this method is compulsory or optional was not settled in this reading. | DGELF consolidation | ✅ (DGELF) wording; reach ⚠️ (Q27) |
| **What it means:** (1) the shop's daily closing has a legal role: it is the basis for the daily global invoice; (2) the declared VAT on non-invoiced sales may come **from purchases**, not from the VAT the till printed, so ADR-010's per-rate VAT on tickets matters less for the declaration than for invoices; (3) the till must tell apart **sales invoiced individually** from **sales under the global invoice**, or the same sale is counted twice. Gemini had this right. | Reading | inference; Q26, Q27 |

### R9. "Order of 20 February 2020 prohibits rounding" (Gemini)
| Finding | Source (date) | Status |
|---|---|---|
| The order is the « Arrêté du ministre des finances du 20 février 2020, portant organisation de la comptabilité générale de l'Etat ». Art. 1: it sets « les principes et règles relatifs à l'organisation et la tenue de la comptabilité générale de l'Etat ». Annex A §38: « La comptabilité est tenue en dinars Tunisiens et en millimes. L'arrondi n'est pas admis dans l'enregistrement des opérations. L'arrondi n'est admis que pour la présentation des états financiers. » In force from 1/1/2022. | JORT n° 18 (3/3/2020), p. 608–616, copy on gbo.commerce.gov.tn: https://gbo.commerce.gov.tn/storage/downloads/July2021/V7imjbituJUzi9XzHa5O.pdf | ✅ |
| **Verdict: refuted as applied.** The order governs **the State's own accounts**, not a retailer's, and its rule is about **recording** in millimes, not about cash payments. Gemini cited it for both. | Reading of the row above | ✅ (reading) |
| Even if the private accounting standards hold a similar rule (not checked), ADR-014 is compatible: the ticket total and VAT stay exact to the millime, and the cash difference is its own recorded line, so nothing is rounded **in the records**. | Reading | inference |

### R10. E-invoicing scope
| Finding | Source (date) | Status |
|---|---|---|
| Mandatory for operations with the State, collectivités and public companies by firms under the DGE, and « pour la vente de médicaments et de produits pétroliers entre professionnels, sauf les détaillants. »; LF 2026 art. 53 adds services (already ✅ below). **Retail sales of goods to consumers are not in the list.** | idaraty.tn, « Utilisation de la facture électronique » (last update 2026-11-09; read 2026-12-06): https://idaraty.tn/fr/procedures/utilisation-de-la-facture-electronique | 🟡 |
| VAT Code art. 18 II ter (as of 1/1/2023): medicines and hydrocarbons between professionals « à l'exception des commerçants détaillants ». | DGELF consolidation | ✅ (DGELF) |
| A grocery invoicing **goods** to a VAT-liable professional buyer: not in the mandatory list read. | Reading | 🟡 (Q9) |

### R11. Other claims in the reports
| Claim (report) | What was found | Status |
|---|---|---|
| Forfaitaires are outside the art. 18 II invoice duty (all three). | Follows from the art. 18 II wording quoted in R8 (« autres que ceux soumis au régime forfaitaire »). | ✅ (reading) |
| Cash payments of 5 000 DT or more: 20 % fine, minimum 2 000 DT (CDPF art. 83 ter, LF 2023 art. 60; ChatGPT); plus an 8 % seller fine (Gemini). Claude instead reports LF 2026 repealing LF 2019 art. 45, a different rule on property and vehicle sales. | Not read (lois.tn page not found). Rarely relevant to a grocery till. | ⚠️ (Q31) |
| Penalties for NACEF breaches: CDPF art. 94 (Gemini, press). | Not read. | ⚠️ (unchanged) |
| Matricule fiscal format `1234567/A/M/000` (Gemini, Claude). | Vendor and consultancy pages only. *2026-12-07:* the structure (13 characters: 7 digits, key, VAT code, category, 3-digit establishment) is now 🟡 from a Ministry of Finance document; separators and code values still ⚠️. See [[#Trade register: RC or RNE (added 2026-12-07)]]. | ⚠️ (structure 🟡) |
| Credit notes must carry the original invoice's number and date (Gemini). | Professional and vendor pages only; no official text read. | ⚠️ |
| 10-year retention under the Code de commerce (Claude, Gemini). | Not opened; law 96-112 art. 25 now covers the point (R6). | ⚠️ (superseded by ✅) |
| A Tunisian 0 % VAT rate for groceries (Gemini's "0 % for exports", Claude's "tea and coffee to zero rate"). | No 0 % rate in art. 7 (R3). Exports fall under other regimes, not a domestic rate. | ✅ (DGELF) as of 1/1/2023 |
| Real Tunisian receipt photos (all three). | None verified by any report. Our own field sample (shop 02) remains the only one. | — |

### Reliability of the three reports
- **ChatGPT:** most precise. Quotes matched the texts wherever checked (law 2015-36, law 96-112, CDET 117, decree art. 7). It read price-homologated products as excluded from the retail exemption, against our reading; if our reading holds, that is a **material error** (open until Q24a). It flagged its own unverified points honestly.
- **Gemini:** matched our reading of the exemption (still open, Q24a) and was right on the daily global invoice and the purchase-ratio VAT, but gave no quotes at all, labelled vendor and blog pages "Grade A", and **misapplied** the 20/02/2020 order (State accounting) to retail rounding. Its "in practice" paragraphs (VAT summary on receipts, per-till prefixes, 1-DT stamp on requested invoices) are vendor practice, not law.
- **Claude:** careful and honest about its limits, short quotes that matched the decree. Did not read the VAT Code, so it missed the exemption and the global invoice. Wrong article (135 bis) for the ticket duty, from the press.
- **Overall:** none is a source. Each found something the others missed; each had at least one error that would have reached the code.

### What this changes for the product
1. **[[ADR-006 First business type - grocery and superette]]:** confirmed, with a sharper condition. The no-go is **on-site consumption**, not food. A supérette with a coffee corner and a standing table could be inside NACEF. The onboarding of a shop must ask that question.
2. **[[ADR-010 Money VAT rounding and Z report]]:** A1 is now law (art. 29). The `EXEMPT` code is the **main** code of a grocery (reading 🟡, Q24a), and there is no 0 % rate in art. 7. There is no 0 % code. §8 ticket duty: still off by default; amount (100 millimes) and scope now known; who bears it is open. A3 (per-rate VAT) matters less for the declaration if art. 6 I 11) applies (purchase ratios), but stays the rule for invoices.
3. **[[ADR-014 Cash rounding]]:** nothing found forbids it; the 2020 order does not apply. Art. 29 (« prix au comptant TTC ») is the text the accountant should weigh against rounding **up** (Q16f). Limited discharging power of 1–5 millime coins (⚠️) supports keeping an exact-payment path (Q16e).
4. **Z report:** it now has a legal anchor for retailers: the **daily global invoice** « sur la base de l'arrêté de caisse ». It should separate sales invoiced individually from the rest, and show turnover per VAT code including Exonéré. Whether the Z can **be** the global invoice (numbering, mentions) is Q26.
5. **Receipt spec:** no legal ticket schema for non-NACEF retail. Decree art. 7 is the only official model (it wants prices HT per line, a different number on a copy, a QR code). **Invoice on request is mandatory** (art. 29), so an "invoice from a ticket" feature is a legal need for any shop, not only for B2B.
6. **Backups:** plan for **10 years** of fiscal records (law 96-112 art. 25).
7. *Added 2026-12-06 (product owner decision).* **Shop sign-up checklist: two exclusions until the accountant answers.**
   - **On-site consumption, present or planned** (Q1b, Q2): a shop that sells coffee, sandwiches or ready meals **and** gives any place to consume them (a standing counter, a coffee machine with two chairs) is not signed up. *Why:* NACEF covers on-site consumption « à titre … secondaire » (R1), and the **company phase is already in force**: the arrêté of 14/10/2025 art. 2 applies to « les autres personnes morales » from **1/7/2026**, a date already past. An individual shop follows on 1/7/2027 (régime réel, monthly filer) or 1/7/2028 (all others). A "planned" corner counts, because a shop that adds one after sign-up would need a NACEF till we can't supply. **No-go trigger** for that shop, not for the business type.
   - **A shop attached to the DGE or the DME, or a foreign-brand franchisee** (Q6): the ticket duty of CDET art. 117-I-10° (100 millimes per ticket, R5) may apply, and who bears it and whether it is printed are open. ADR-010 §8 keeps it off by default, so the till can't handle such a shop correctly yet.
   - The checklist asks both questions at sign-up; the answers are recorded with the shop. The exclusions lift when Q1b, Q2 and Q6 are answered.

#### Product owner decisions 2026-12-06
Recorded from the lead's brief of 2026-12-06. They answer the points above; none of them is an accepted ADR.
1. **Invoice on request (art. 29), pilot:** the shop uses its own **numbered paper invoice book**; each invoice cites the ticket number. Removing paper-invoiced tickets from the daily global figure, until Q26d is answered, is the procedure **proposed to the accountant (Q28d)**; who does it and how follows the answer. **Invoice from a ticket** goes on the backlog, due before the first shop after the pilot. *Why it holds:* art. 18 III asks for invoices « numérotées dans une série ininterrompue », which a numbered paper book meets; the risk is double counting a sale in the global invoice, which the removal proposed in Q28d would cover until the till separates the two.
2. **No "invoiced" flag on tickets now.** A ticket stays append-only (ADR-005); the link will come later as an append-only Invoice record that points to the ticket, not as a change to the ticket.
3. **Receipt content:** decree 2019-1126 art. 7 is used as a **proposal** in the Receipts spec, not as a legal requirement for a grocery (R4); confirmed or trimmed by Q29.
4. **[[ADR-014 Cash rounding]] kept** (status unchanged), with a **fallback to rounding always in the customer's favour** if the accountant's answer to Q16f is no.
5. **No default VAT code:** each product needs an explicit VAT code choice. *Why:* with Exonéré as the main grocery code (Q24) and 7 % / 13 % / 19 % on non-food (Q30), any default would be wrong for a large share of the catalogue.
6. **Grocery scope:** no on-site consumption (ADR-006). The coffee-corner case (coffee or ready meals with a place to consume them) stays open with the accountant (Q1b, Q2). *Superseded the same day by item 7 below and item 7 of "What this changes for the product": until answered, such a shop is excluded at sign-up.*
7. **Sign-up checklist exclusions** (2026-12-06): until answered, no shop with on-site consumption, present or planned (Q1b, Q2), and no shop attached to the DGE or DME or a foreign-brand franchisee (ticket duty, Q6). Details and reasons: "What this changes for the product", item 7.
8. **Pilot gates** (2026-12-06): besides Q16, **Q11** (LF 2024–2026 changes to rates and lists) and **Q2** must be answered before the first real sale. *Why Q11:* the seed VAT rates ship with the till. A wrong rate can be corrected for future sales by a dated entry, but every ticket already sold at it stays wrong (append-only).

## Currency
- **Tunisian dinar (TND) = 1000 millimes**: amounts have **3 decimals**. Stored as integer millimes ([[Business Rules]] BR-003).

## Cash denominations and cash rounding (added 2026-12-06)
> Why: the product owner reports that 10 millimes is the smallest coin used at the counter, so in practice every cash sale whose total doesn't end in 0 (typically any weighed item) can't be paid exactly. There is no data on how often that happens. ([[Payments]] item 6, ADR-010 §8, ADR-014 (accepted 2026-12-07), A4, Q16).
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
> *Note 2026-12-06:* the decree's articles 1, 4, 6 and 7, the arrêté's scope and its phases are now read in the texts: see R1 and R4 of the research round above. The rows below are kept as they were.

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
> *Note 2026-12-06:* the ticket duty's amount (100 millimes) and scope are now read: R5.

| Finding | Source (date) | Status |
|---|---|---|
| **Invoices of large stores** (*grandes surfaces commerciales*, as defined by the town-planning code): **1.500 DT** if the invoice is 50–100 DT, **2.000 DT** if above 100 DT. Added as n° 6 bis of art. 117-I of the stamp duty code (CDET). | LF 2026 art. 20(6), JORT n° 148 | ✅ |
| A **"droit sur les tickets de vente délivrés aux clients"** exists (CDET art. 117-I n° 10); LF 2026 assigns 50 % of it to social security. **Amount and scope not read.** | LF 2026 art. 20(7) | ✅ exists; amount ⚠️ |
| General stamp duty of **1 DT per invoice** | Vendor and advisory sites | ⚠️ |

## VAT (TVA)
> *Note 2026-12-06:* rates 19 / 13 / 7 %, the absence of a 0 % rate, and the retail food exemption are now read in the DGELF consolidation of the VAT Code (as of 1/1/2023): see R3. The second half of Q5c now has a legal answer: exempt is a legal category of its own and the Code has no 0 % rate; a grocery's main code is Exonéré (reading 🟡, Q24a). What to print for it is still open (Q5c).

| Finding | Source | Status |
|---|---|---|
| Rates **19 %** (standard), **13 %**, **7 %**. LF 2026 changes the product lists but not the rates. | Vendor sites; LF 2026 applies 7 % to specific items | ⚠️ (rates not read in the VAT Code) |
| Rates must be **configurable and dated**, never hard-coded. Product lists change every year. | Design rule | — |
| *Added 2026-12-05.* The Ministry's overview page still lists **18 %, 12 %, 6 %** (the rates before 2018). **It is stale on rates**, so it neither confirms nor refutes 19/13/7 (Q11). | finances.gov.tn, "Aperçu général sur la fiscalité" (no date; footer © 2019; read 2026-12-05) | 🟡, stale |
| *Added 2026-12-05.* The same page names **exempt** goods, including « certains produits alimentaires de base (couscous, pâtes alimentaires de qualité ordinaire, farine, semoules, …) ». So "exempt" is a legal category that a grocery sells. **What a receipt must print for it** (« Exonéré » or « 0 % ») is not found (Q5c). | Same page | 🟡 for the category; wording ⚠️ |

### VAT code labels (2026-12-06)
Question: what does the law call each rate, so that the labels and tags of the VAT codes (`STD`, `R13`, `R7`, `EXEMPT`, [[ADR-013 Shop fiscal settings]] §4) are official and stay true after a rate change?

| Finding | Source (date) | Status |
|---|---|---|
| **Art. 7 names no rate category** (only art. 7 and its footnotes were read for this). Art. 7 (chapter III « Taux ») states each rate by its number and its list only: « Sont soumis à la taxe sur la valeur ajoutée au taux de 19% » … « les opérations portant sur les biens et les services non soumis à un autre taux »; « Toutefois sont soumises à la taxe sur la valeur ajoutée : » « 1) au taux de 7 %, les opérations portant sur les biens et les services repris au tableau "B" figurant en annexe 2 »; « 2) » repealed (law 2006-80 art. 13); « 3) au taux de 13% les opérations suivantes : ». The words « taux général », « taux normal », « taux intermédiaire », « taux réduit » do not appear in the article or its footnotes. | lois.tn art. 7, French (« Mis à jour au 1er janvier 2023 »), read 2026-12-06: https://www.lois.tn/code/tva/art/7 | ✅ (copy) for the quotes; absence ✅ (copy) |
| Same in the Arabic (authentic language): « تخضع للأداء على القيمة المضافة بنسبة 19% », « بنسبة 7% العمليات المتعلقة بالمنتوجات والخدمات » (tableau B), « بنسبة 13% العمليات التالية ». No adjective (general, reduced, intermediate) on any rate. | lois.tn art. 7, Arabic (« محيّنة في غرة جانفي 2026 »), read 2026-12-06: https://www.lois.tn/code/tva-ar/art/7?lang=ar | ✅ (copy); the Arabic was read through a fetch tool, not by a person |
| **Rates unchanged at 1/1/2026:** the Arabic copy, updated to 1 January 2026, still gives 19 %, 7 % (tableau B) and 13 % (list), no 0 %. It cites LF 2023 art. 44 and LF 2025 art. 31 and 64 as changes **to the 13 % list** (two items repealed, household electricity reworded), not to the rates. The butane / propane item (« قوارير لا يتعدى وزنها الصافي ثلاثة عشر كيلو غراما ») is still in the 13 % list. | Same | 🟡 (non-official copy, read by a fetch tool; no official post-2023 text read). Narrows Q11, which stays a pilot gate; the tableau A / B lists after 2023 are still unread |
| **The administration calls 19 % the « taux général ».** The Ministry overview, in its (stale) VAT section: « 18% : taux général. » The 6 % and 12 % rates are described only by what they cover, with no name. | finances.gov.tn, « Aperçu général sur la fiscalité » (no date; footer © 2019; read 2026-12-06): https://www.finances.gov.tn/fr/apercu-general-sur-la-fiscalite | 🟡 (official notice, stale numbers) |
| **Correction:** the vault said the DGELF consolidation calls 19 % « taux général » (Q11 note, Receipt.md label table). That phrase was **our own paraphrase** in Q11, not a quote; art. 7 does not use it. The term is supported only by the Ministry page above (🟡). Q11 is corrected. | Grep of the vault, 2026-12-06 | ✅ (reading) |
| **Exempt:** the Code says « Sont exonérés de la taxe sur la valeur ajoutée … » (art. 1 §II 11, R3), its section 4 of chapter I is « Exonérations », and tableau A lists exempt operations. « Exonéré » is the Code's own word. What a **ticket** must print for exempt lines is still in no text (Q5c). | R3 sources; lois.tn table of contents: https://www.lois.tn/code/tva | ✅ (copy) for the word; ticket wording ⚠️ (Q5c) |
| Vendor and press sources call 13 % and 7 % « taux intermédiaire » / « taux réduit » or "reduced rates"; none of this is in the law. | PwC tax summaries, vatcalc.com (read 2026-12-06) | ⚠️ |

**Reading (✅ (reading)):** only two codes have a designation in the law that does not depend on the number: `STD` (the residual rate, « non soumis à un autre taux », which the Ministry calls « taux général ») and `R7` (the « tableau B » rate). `R13` has none beyond its place in art. 7, item 3). A level word (« réduit », « intermédiaire ») is not in art. 7 and turns false once the law moves the rate.

**Labels: decided 2026-12-06 (V.1, V.2)** by the product owner (not legal requirements). Tags print on the **Z report only**: the receipt VAT block groups by rate (V.1), so no tag prints on a receipt.

| Code | FR label | EN label | FR tag | EN tag | Basis |
|---|---|---|---|---|---|
| `STD` | Taux général | General rate | gén. | gen. | Residual rate in art. 7 (✅ copy); « taux général » in the Ministry page (🟡). True after any change of the number. |
| `R13` | Taux de l'art. 7-3 | Art. 7-3 rate | a7-3 | a7-3 | The law's only designation: art. 7, item 3) (✅ copy). « art. 7-3 » is **our shorthand**, not a legal citation. Cryptic, but true after a change; see note 2. |
| `R7` | Taux du tableau B | Table B rate | tab.B | tab.B | Art. 7, item 1) « tableau "B" » (✅ copy). |
| `EXEMPT` | Exonéré | Exempt | — | — | « Sont exonérés » (art. 1 §II 11, ✅ DGELF); receipt wording open (Q5c). |

Notes:
1. **When tags would print.** The law changed all three rates together in 2018 (18→19, 12→13, 6→7, LF 2018 art. 43, cited in art. 7). The changes since then move **items between lists** (LF 2023 art. 44, LF 2025 art. 64); the till handles those by giving the product another code, not by a dated rate row. Two codes reaching the same rate needs the law to change a whole list's rate to equal another's: possible (press reports a wish to phase out 13 %, ⚠️) but rare.
2. **Why the receipt needs no tag** (decided 2026-12-06, V.1: the receipt groups by rate, tags on the Z only). The only official texts on what a ticket or invoice shows ask for the VAT **rates and amounts** (VAT Code art. 18 II for invoices, see Q5, ✅ DGELF; « montant et taux des taxes », decree 2019-1126 art. 7 for NACEF tickets, ✅ DGI copy). Neither knows our internal codes. Grouping the receipt VAT block by rate (Exonéré always on its own row) fits that wording and removes the tag from paper (inference: no text says "one row per rate" either). The per-code split stays useful on the Z report. A design choice for the product owner, not a legal requirement either way.
3. Arabic labels (later): the law's own terms would be « الجدول "ب" » for `R7`; no Arabic term for the 19 % rate was found in the law.

## Tax regime (forfait or réel)
| Finding | Source | Status |
|---|---|---|
| The *régime forfaitaire* applies to individual businesses with BIC income that are « non soumises à la taxe sur la valeur ajoutée selon le régime réel », with turnover ≤ **100 000 DT**. The forfait tax is final for income tax on BIC and replaces « la taxe sur la valeur ajoutée en régime réel ». So a shop under the forfait charges no VAT under the real regime. | finances.gov.tn, "Aperçu général sur la fiscalité" (no date; read 2026-12-05) | 🟡 (page partly stale; check the threshold against LF 2026 art. 91, Q19) |
| What a shop under the forfait must print on a ticket, and whether it must hand one over | Not found | ⚠️ (Q19, Q22) |
| When a change of regime takes effect, and whether a refund follows the original ticket's regime | Not found | ⚠️ (Q20, Q21) |

## Receipts, invoices, numbering, retention
> *Note 2026-12-06:* art. 18 of the VAT Code (invoice mentions, numbering, the retailer's daily global invoice) is now read: R8. Retention is now ✅ 10 years: R6. Invoice on request is ✅ mandatory: R2. The ticket rows marked "Not found" stay not found.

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

## Trade register: RC or RNE (added 2026-12-07)
> **Why:** ADR-013 §2a (A8), Receipt V1.3 (« RC : {0} », `Receipt.Header.TradeRegister`), the Login setup step (« Registre de commerce (facultatif) ») and the Data Model field `TradeRegister` all assume a « registre de commerce » number. Nothing in this note backed it.
> **Reading limits:** law 2018-52 was read on jort.tn, whose page for this law shows the **Arabic text only** (header: « traduction française (pour information, seul le texte arabe fait foi) »; no French translation of the articles on the page). The Arabic was read **through a fetch tool, not by a person**, in short quoted pieces (the page has some OCR noise). A French copy exists (ICNL, .docx, non-official) but our tools could not extract it. French words given next to the Arabic below are **our reading**, not a translation from an official text.

### Law 2018-52 (Registre national des entreprises)
| Finding | Source (date) | Status |
|---|---|---|
| Loi n° 52 de 2018 du 29/10/2018 relative au registre national des entreprises, JORT n° 89 du 06/11/2018, p. 4644–4653. | jort.tn, read 2026-12-07: https://jort.tn/view/journal-officiel/fr/2018/89/loi-2018-52/ | ✅ |
| **Art. 64 repeals the registre du commerce law:** it repeals « القانون عدد 44 لسنة 1995 المؤرخ في 2 ماي 1995 المتعلق بالسجل التجاري » (law 95-44 on the registre du commerce, as amended by law 2010-15) and all contrary provisions. | Same | ✅ (Arabic, read by tool) |
| **But the « registre de commerce » survives as a sub-register of the RNE.** Art. 8 lists sub-registers, among them « سجل تجاري يسجل به التجار والشركات التجارية » (a commercial register for traders and commercial companies), a professional register and an associations register. | Same | ✅ (Arabic, read by tool) |
| **Who must register:** art. 7 (1) « كل شخص طبيعي تونسي أو أجنبي له صفة التاجر على معنى المجلة التجارية » (every natural person who is a trader within the Commercial Code). Art. 17: a natural person files « قبل الممارسة الفعلية لنشاطه » (before actually starting the activity). Art. 14: « التسجيل إجباري وشخصي ولا يمكن التسجيل أكثر من مرة في سجل واحد ». A sole-trader grocery is therefore in the RNE. | Same | ✅ (Arabic, read by tool); "a grocer is a trader" is ✅ (reading) |
| **The identifier is the tax identifier.** Art. 14: « يعتمد المعرف الجبائي المسند من الإدارة المكلفة بالجباية كمعرف وحيد للمؤسسة طيلة وجودها. » (the fiscal identifier given by the tax administration is adopted as the enterprise's **single identifier** for its whole existence) and « ولا يمكن تسجيل المؤسسة بالسجل الوطني للمؤسسات إلا بعد الحصول على معرف جبائي. » Art. 2 defines registration as « إحداث ملف خاص بالمؤسسة وإسنادها معرفاً خاصاً بها » (creating a file and giving the enterprise its own identifier). | Same | ✅ (Arabic, read by tool) |
| **Old RC numbers were replaced.** Art. 62: « يتولى المركز تغيير عدد تسجيل الأشخاص المسجلين تطبيقا لمقتضيات القانون عدد 44 لسنة 1995 », within « 3 أشهر من تاريخ مباشرة المركز لمهامه ». Art. 63: existing registrants « أن يقوموا بتحيين المعطيات والمعلومات الخاصة بهم » within six months of the centre starting. So **an old « RC » number is no longer the trader's registration number.** | Same | ✅ (Arabic, read by tool); the conclusion is ✅ (reading) |
| **Entry into force:** art. 60, « بعد مرور ثلاثة أشهر من تاريخ نشره بالرائد الرسمي », so about 6 February 2019; until then law 95-44 kept applying. Press: the centre opened on 6 or 7 February 2019. | Same; press: Webmanager Center (12/11/2018), managers.tn (11/02/2019), Oxford Business Group | ✅ for the rule; the date is our arithmetic; the opening date ⚠️ (press) |
| **Duty to show the number on documents (art. 50):** « يجب على كل شخص مسجل، أن يبين بقائماته ومطالب شرائه وجداول أسعار بضاعته أو خدماته وإعلاناته وكل مراسلاته والمقتطعات المتعلقة بنشاطه، عدد الترسيم بالسجل » (pieced together from short quotes of one sentence). | Same | ✅ (Arabic, read by tool) |
| **What art. 50's list means:** it follows word for word, in the same order, the list of repealed law 95-44 art. 67: « Toute personne immatriculée indique le nom du tribunal ainsi que son numéro d'immatriculation » « en tête de ses factures, notes de commande, tarifs et documents publicitaires » « … toutes correspondances et récépissés concernant son activité. » So قائمات = factures, مطالب شراء = notes de commande, جداول أسعار = tarifs, إعلانات = documents publicitaires, مراسلات = correspondances, **المقتطعات = récépissés**. | Law 95-44 (JORT n° 37, 09/05/1995), French, WIPO Lex copy, read 2026-12-07: https://www.wipo.int/wipolex/edocs/lexdocs/laws/fr/tn/tn029fr.pdf | 95-44 quotes ✅ (copy) (repealed text); the word mapping is ✅ (reading) |
| **Penalty (art. 58):** « يعاقب بخطية من مائتي وخمسين دينار إلى عشرة آلاف دينار كل شخص خالف أحكام الفصل 50 », and the same for showing « عدد تسجيل غير صحيح » (an incorrect number). **250 to 10 000 DT.** | jort.tn (above) | ✅ (Arabic, read by tool) |
| No amendment of law 2018-52 found (searched in French and Arabic, 2026-12-07). | Searches | ⚠️ (absence; not a consolidated text) |

### Does a till receipt need a register number?
| Finding | Source (date) | Status |
|---|---|---|
| **Invoices: yes.** Art. 50 covers « قائماته » (factures, reading above). A shop's invoices, including the pilot's paper invoice book and a future invoice-from-ticket, must show the RNE registration number. | Art. 50, art. 58 (above) | ✅ (reading) |
| **Till ticket: not settled.** No text names the till ticket. Art. 50 also covers « المقتطعات المتعلقة بنشاطه » (récépissés concerning its activity). Whether a sales ticket is such a « récépissé » is not said anywhere we read. | Same | ⚠️ (Q5d) |
| The other mention lists we have read name **no register number**: VAT Code art. 18 II (invoice: date, client, seller's « carte d'identification fiscale », designation, HT price, VAT rates and amounts; R8); law 2015-36 art. 33 (invoice for « Toute vente d'un produit ou toute prestation de service pour une activité professionnelle »: « le nom et l'adresse des parties ainsi que leur matricule fiscal », no register number); decree 2019-1126 art. 7 (NACEF ticket: « raison sociale, nom commercial et matricule fiscal », no register number; R4). | R8 (DGELF); law 2015-36, jort.tn French page re-read 2026-12-07: https://jort.tn/view/journal-officiel/fr/2015/77/loi-2015-36/ ; R4 (DGI copy) | ✅ / ✅ (DGELF) / ✅ (DGI copy) for each text; the absence ✅ for the parts read |
| **Is « عدد الترسيم بالسجل » (art. 50) the same number as the fiscal identifier (art. 14)?** The law never says so in one sentence. Art. 2 (registration gives an identifier) and art. 14 (the fiscal identifier is the single identifier) point that way. If so, **printing the matricule fiscal already shows it.** | Art. 2, 14, 50 | inference (Q5d) |
| Companies (SARL, SUARL): the Code des sociétés commerciales may add mentions on company documents (form, capital, register number). Not read. | — | ⚠️ (Q5d) |
| **Verdict for the product:** no text read requires a register number on a retail till ticket; one text (art. 50) may, if a ticket is a « récépissé ». **Not a no-go** for grocery / supérette retail. The **real risk is the label « RC »**: it invites the shop to type its pre-2019 RC number, which art. 62 replaced; printed on a document covered by art. 50, that is « عدد تسجيل غير صحيح » under art. 58. | Reading of the rows above | ✅ (reading) for "RC is outdated"; the ticket question ⚠️ (Q5d) |

### Format of the identifier
| Finding | Source (date) | Status |
|---|---|---|
| **Matricule fiscal structure (Ministry of Finance):** « Le matricule fiscal comprend 13 caractères », laid out as N7…N1 « Numéro matricule fiscal » (7 digits), X1 « Clé du matricule fiscal » (1 letter), X2 « Code TVA », X3 « Code Catégorie », E1–E3 « N° établissement secondaire ». The same document's declarant record uses 12 (number, key, category, establishment « qui doit être égale à 000 »), without the VAT code. No separators (« / ») are given, and the allowed code values are not listed. | Ministère des Finances, « Dépôt de la liste des factures émises en suspension des taxes … Cahier des charges, Année 2007 », PDF on jibaya.tn (read 2026-12-07): https://jibaya.tn/wp-content/uploads/2023/11/cah_charg_dep_fact_compressed.pdf | 🟡 (official technical document, 2007, not a legal text). Upgrades the structure part of the R11 ⚠️ row |
| **« Identifiant unique » = the first 8 characters of the matricule fiscal** (7 digits + key letter), e.g. MF 0000120/H/P/M/000 → IU 0000120H; a French business-identifier table gives Tunisia's « IU » as `cccccccL`. | lookuptax.com, lefrancaisdesaffaires.fr (2025), noqta.tn (vendor / third-party pages, read 2026-12-07) | ⚠️ |
| The official procedures portal uses the term « Identifiant Unique » for the RNE company search (« Entrer l'Identifiant Unique »), without defining it. A second RNE procedure still lets users search by « le numéro du registre du commerce ». | idaraty.tn, « Recherche Sociétés – RNE » (last update 2026-11-30); « Bulletin Officiel – RNE » (last update 2026-06-30) | 🟡 (term in use; no format) |
| **Not to be confused:** the RNE's « identifiant numérique » required from 1/7/2026 is an **electronic-identity login** (DIGIGO for companies, Houwiyeti for individuals) for the RNE's online services, not a register number. | La Presse via allAfrica (29/06/2026) | ⚠️ (press) |

**What this means for the product (2026-12-07):**
1. **Label « RC » / « Registre de commerce » is outdated** (✅ (reading)): the law that created it is repealed (art. 64) and old numbers were replaced (art. 62). Whatever the product owner decides, the label should not invite an old RC number.
2. **A separate register field may be redundant**: the RNE identifier is the tax identifier (art. 14, ✅), and the receipt already prints « MF : … ». Whether the art. 50 number is that same identifier is inference, and whether a ticket is covered at all is open (Q5d).
3. **Invoices must carry the RNE number** (✅ (reading), art. 50): relevant for the pilot's paper invoice book (the shop's own duty) and for the invoice-from-ticket backlog item.
4. **Matricule fiscal format** is now 🟡 (13 characters, five parts). Enough to show an input mask or a hint; validating the key letter or the code values would need a source we don't have.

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

*Research round 2026-12-06 (read 2026-12-06):*
- Décret gouvernemental n° 2019-1126 du 26/11/2019, DGI copy: https://jibaya.tn/wp-content/uploads/2025/10/1126%20trait%C3%A9%20fr.pdf
- Arrêté du ministre des finances du 14/10/2025, JORT n° 125, p. 2664: https://jort.tn/view/journal-officiel/fr/2025/125/arrete-2025-10-14-fixant-criteres-classification-entreprises-prestataires-services/ ; DGI copy: https://jibaya.tn/wp-content/uploads/2025/10/arrete-14Oct25.pdf
- Loi n° 2015-36 du 15/09/2015 (concurrence et prix), JORT n° 77: https://jort.tn/view/journal-officiel/fr/2015/77/loi-2015-36/
- Code de la TVA, DGELF consolidation « à jour au 1er janvier 2023 »: https://jibaya.tn/wp-content/uploads/2024/02/Code-de-la-taxe-sur-la-valeur-ajoutee-2023_compressed.pdf
- Code de la TVA art. 18, lois.tn (updated 1/1/2023): https://www.lois.tn/code/tva/art/18
- Ministère des Finances, « Quels sont les secteurs soumis à la TVA ? » (no date): https://www.finances.gov.tn/fr/node/890
- CDET art. 117, lois.tn (updated 1/1/2025): https://lois.tn/code/det/art/117?ed=fr&lang=fr ; LF 2022 (décret-loi n° 2021-21) art. 54: https://lois.tn/doc/38627
- Loi n° 96-112 du 30/12/1996, art. 25, JORT n° 105: https://jort.tn/view/journal-officiel/fr/1996/105/loi-96-112/
- Ministère des Finances, durée de conservation (no date): https://www.finances.gov.tn/ar/node/940
- Arrêté du ministre des finances du 20/02/2020 (comptabilité générale de l'Etat), JORT n° 18 (3/3/2020), copy: https://gbo.commerce.gov.tn/storage/downloads/July2021/V7imjbituJUzi9XzHa5O.pdf
- BCT compilations (not readable with our tools): https://www.bct.gov.tn/bct/siteprod/documents/2024_Reglementation_Bancaire.pdf ; https://www.bct.gov.tn/bct/siteprod/documents/reg_bancaire.pdf

*Trade register (read 2026-12-07):*
- Loi n° 2018-52 du 29/10/2018 (registre national des entreprises), JORT n° 89 (06/11/2018), p. 4644–4653, Arabic text: https://jort.tn/view/journal-officiel/fr/2018/89/loi-2018-52/
- Loi n° 95-44 du 02/05/1995 (registre du commerce, repealed), JORT n° 37, French, WIPO Lex copy: https://www.wipo.int/wipolex/edocs/lexdocs/laws/fr/tn/tn029fr.pdf
- Loi n° 2010-15 du 14/04/2010 (amending 95-44), WIPO Lex: https://www.wipo.int/wipolex/fr/legislation/details/8218
- Ministère des Finances, cahier des charges « Dépôt de la liste des factures émises en suspension des taxes », 2007 (matricule fiscal structure): https://jibaya.tn/wp-content/uploads/2023/11/cah_charg_dep_fact_compressed.pdf
- idaraty.tn, « Recherche Sociétés – RNE » (updated 2026-11-30): https://idaraty.tn/public/index.php/fr/procedures/recherche-societes-rne ; « Bulletin Officiel – RNE » (updated 2026-06-30): https://idaraty.tn/public/index.php/fr/procedures/bulletin-officiel-rne
- La Presse via allAfrica (29/06/2026), RNE « identifiant numérique »: https://fr.allafrica.com/stories/202606290606.html
- Non-official French copy of law 2018-52 (ICNL, .docx, not extracted): https://www.icnl.org/wp-content/uploads/Loi-n°-2018-52-du-29-octobre-2018-2-1.docx
- Third-party format pages (⚠️): https://lookuptax.com/docs/fr/numero-identification-fiscale/tunisie-numero-fiscal ; https://www.lefrancaisdesaffaires.fr/wp-content/uploads/2025/04/formats-et-noms-des-numeros-dentreprise.pdf
