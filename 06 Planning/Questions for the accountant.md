---
status: open
created: 2026-12-03
lang: fr
---
# Questions pour l'expert-comptable / le bureau de contrôle des impôts

> Les points ⚠️ (non vérifiés) de [[Legal & Fiscal Compliance]], à poser à un expert-comptable tunisien ou au Centre d'information fiscale à distance (81 100 400, numéro donné par l'avis du Ministère des Finances aux éditeurs de logiciels de caisse sur jibaya.tn, lu le 2026-12-03).
> Noter chaque réponse, avec sa source (texte, note commune, article), directement sous la question.

**Contexte à donner :** je développe un logiciel de caisse (point de vente) pour les commerces en Tunisie. Il fonctionne hors ligne, avec une imprimante de tickets, un lecteur de codes-barres et une balance électronique. La première version vise l'alimentation de détail (épicerie, supérette, vente au poids), **sans espace de consommation sur place**.

## A. Caisse enregistreuse fiscale (NACEF)
1. Un commerce de détail **sans espace de consommation sur place** (supérette, épicerie, boucherie, primeur, boulangerie sans salon) est-il soumis, aujourd'hui ou dans un calendrier annoncé, à l'obligation de caisse enregistreuse homologuée (art. 48 LF 2016, décret 2019-1126, arrêté du 14/10/2025) ?
2. Une boulangerie-pâtisserie qui vend **à emporter** mais a deux ou trois tables est-elle concernée ? Quel est le critère exact ?
3. Pour devenir **fournisseur accrédité** et faire **homologuer** un logiciel de caisse :
   - Faut-il une société (forme juridique, capital minimum) ?
   - Quels sont les frais et les délais ?
   - Le module fiscal (« S-MDF ») est-il un logiciel fourni par l'administration, ou un matériel ?
4. Un commerçant non soumis à NACEF peut-il utiliser librement un logiciel de caisse non homologué ? Y a-t-il des conditions (inaltérabilité, journal, rapport Z) ?

## B. Tickets de caisse et factures
5. Quelles **mentions obligatoires** sur un **ticket de caisse** remis à un particulier : matricule fiscal, détail de la TVA par taux, numéro, date et heure ?
6. Le **droit sur les tickets de vente** (art. 117-I n° 10 du Code des droits d'enregistrement et de timbre) :
   - Quel montant ?
   - Quels commerces sont concernés (seulement les grandes surfaces ?) ?
   - Doit-il figurer sur le ticket ?
7. Le **timbre de 1 dinar par facture** : s'applique-t-il à toute facture, y compris pour un particulier qui demande une facture ? Le nouveau barème des grandes surfaces (1,500 / 2,000 DT, art. 20 LF 2026) vise-t-il aussi les tickets ?
8. Quand un client professionnel demande une **facture**, quelles mentions sont exigées (art. 18 du Code de la TVA), et la numérotation doit-elle être continue et séparée de celle des tickets ?

## C. Facture électronique (El Fatoora / TTN)
9. Après l'art. 53 de la LF 2026, une **vente de marchandises** d'un commerce de détail à un **client professionnel** assujetti doit-elle passer par une facture électronique TEIF ? Et la vente à un **particulier** ?
10. Que dit exactement la **note commune DGI n° 02/2026** (période transitoire, adhésion TTN) ?

## D. TVA, conservation, données
11. Confirmer les **taux de TVA en vigueur** (19 %, 13 %, 7 %) et où trouver la liste à jour des produits à taux réduit et exonérés (alimentation de base, produits subventionnés).
12. **Durée de conservation** des tickets, des rapports Z et du journal de caisse, et forme acceptée (électronique seulement ?).
13. Fichier clients et fidélité : faut-il une **déclaration à l'INPDP** ?

## E. Calcul de la TVA et arrondis (pour [[ADR-010 Money VAT rounding and Z report]])
14. En épicerie, les prix affichés en rayon sont-ils toujours **TTC** ? La TVA est-elle donc extraite du prix TTC ?
15. Sur un ticket, la TVA peut-elle être calculée **par taux sur le total du ticket** (une seule fois par taux), ou faut-il la calculer **ligne par ligne** ? Quel arrondi est admis (au millime le plus proche) ?
16. **Arrondi en espèces :** peut-on arrondir le montant payé en espèces (par exemple aux 10 millimes) ? Comment l'enregistrer ?
17. **Rapport Z :** quelles informations l'expert-comptable attend-il ? Proposition :
    - ventes TTC, remises, retours;
    - HT / TVA / TTC par taux;
    - montants par mode de paiement;
    - écart de caisse;
    - numéros du premier et du dernier ticket;
    - grand total cumulé.
    Faut-il autre chose ?
18. **TVA sur un retour partiel :** un retour est un nouveau ticket, dont la TVA est calculée par taux sur son propre total. Si on rend une ligne à la fois, la TVA rendue peut différer d'au plus 1 millime par taux de la TVA facturée (exemple : deux lignes de 1,000 DT à 19 % → 0,319 DT facturés ; rendues séparément → 0,160 + 0,160 = 0,320 DT). Est-ce accepté ? *(hypothèse A7, [[ADR-011 Ticket lifecycle numbering refunds and data folder]])*
19. **Assujettissement à la TVA :** une épicerie ou une supérette est-elle en général assujettie à la TVA, ou au régime forfaitaire (art. 91 LF 2026, chiffre d'affaires ≤ 100 000 DT) ? Un commerçant non assujetti doit-il imprimer un ticket **sans** détail de TVA ?

## Réponses
| N° | Réponse | Source | Date |
|---|---|---|---|
|  |  |  |  |
