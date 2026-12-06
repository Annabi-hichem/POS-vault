---
status: open
created: 2026-12-03
updated: 2026-12-06
lang: fr
---
# Questions pour l'expert-comptable / le bureau de contrôle des impôts

> Les points ⚠️ (non vérifiés) de [[Legal & Fiscal Compliance]], à poser à un expert-comptable tunisien ou au Centre d'information fiscale à distance (81 100 400, numéro donné par l'avis du Ministère des Finances aux éditeurs de logiciels de caisse sur jibaya.tn, lu le 2026-12-03).
> Noter chaque réponse, avec sa source (texte, note commune, article), directement sous la question.
> **« Déjà trouvé »** sous une question n'est pas une réponse : c'est ce que nous avons lu, à faire confirmer ou corriger. Niveaux : ✅ lu dans le texte officiel · 🟡 page officielle (ministère, portail de l'administration), pas le texte de loi · ⚠️ presse, éditeur, ou introuvable.

**Contexte à donner :** je développe un logiciel de caisse (point de vente) pour les commerces en Tunisie. Il fonctionne hors ligne, avec une imprimante de tickets, un lecteur de codes-barres et une balance électronique. La première version vise l'alimentation de détail (épicerie, supérette, vente au poids), **sans espace de consommation sur place**.

## Ordre de l'appel (mis à jour le 2026-12-06)
1. **Utiles dès le Sprint 1** (calcul et enregistrement des ventes et retours ; sans réponse, on code sur l'hypothèse nommée) : Q14, Q15, **Q16** (arrondi en espèces : touche toute vente en espèces dont le total ne finit pas par 0), Q18. **Q16 doit avoir sa réponse avant la première vente réelle** (condition du pilote), même si le code est écrit avant sur l'hypothèse A4.
2. **Sprint 2** (impression du ticket) : Q5 (avec 5a, 5b, 5c), Q19, Q21, Q22.
3. **Plus tard** : Q20 (Sprint 3, paramètres du magasin), Q23 (Sprint 5, paiement), Q17 (Sprint 6, rapport Z), Q12 (Sprint 8, sauvegardes).
4. **Avant le pilote** : Q1 et Q4 (un « oui » à Q1 bloquerait le type de commerce choisi), Q6, Q7, Q11, et Q16 si elle n'a pas encore de réponse.
5. **Hors première version** : Q2, Q3 (seulement si Q1 = oui), Q8 à Q10 (factures), Q13 (fidélité).

## A. Caisse enregistreuse fiscale (NACEF)
1. Un commerce de détail **sans espace de consommation sur place** (supérette, épicerie, boucherie, primeur, boulangerie sans salon) est-il soumis, aujourd'hui ou dans un calendrier annoncé, à l'obligation de caisse enregistreuse homologuée (art. 48 LF 2016, décret 2019-1126, arrêté du 14/10/2025) ?
   *Pourquoi :* si oui, la caisse doit être homologuée avant toute vente à une épicerie ; c'est le seul point qui peut bloquer le type de commerce choisi.
2. Une boulangerie-pâtisserie qui vend **à emporter** mais a deux ou trois tables est-elle concernée ? Quel est le critère exact ?
   *Pourquoi :* fixe la limite des commerces qu'on peut équiper sans homologation.
3. Pour devenir **fournisseur accrédité** et faire **homologuer** un logiciel de caisse :
   - Faut-il une société (forme juridique, capital minimum) ?
   - Quels sont les frais et les délais ?
   - Le module fiscal (« S-MDF ») est-il un logiciel fourni par l'administration, ou un matériel ?
   *Pourquoi :* coût et délai de l'homologation, si Q1 ou un futur métier l'exige.
4. Un commerçant non soumis à NACEF peut-il utiliser librement un logiciel de caisse non homologué ? Y a-t-il des conditions (inaltérabilité, journal, rapport Z) ?
   *Pourquoi :* dit si notre journal non modifiable et notre rapport Z suffisent.

## B. Tickets de caisse et factures
5. Quelles **mentions obligatoires** sur un **ticket de caisse** remis à un particulier : matricule fiscal, détail de la TVA par taux, numéro, date et heure ?
   *Pourquoi :* fixe la liste des champs obligatoires du ticket (hypothèse A8 aujourd'hui : nom, adresse, matricule fiscal).
   *Déjà trouvé :* les mentions d'une **facture** (art. 18 du Code de la TVA), citées par la presse (Tuniscope, 23/01/2026, ⚠️). Rien sur le ticket de caisse.
   - **5a. Réimpression** *(ajout 2026-12-05)* : un ticket réimprimé doit-il porter la mention « DUPLICATA » ? Faut-il aussi la date de réimpression ?
     *Pourquoi :* le logiciel marque déjà toute réimpression « DUPLICATA », pour qu'une copie ne passe jamais pour une deuxième vente.
     *Déjà trouvé :* rien pour les tickets. La seule règle officielle voisine vise la **facture électronique** : sa copie papier porte « Copie de la facture électronique enregistrée auprès de l'organisme agréé sous le numéro de référence unique… » (idaraty.tn, mis à jour le 2026-11-09, 🟡).
   - **5b.** Si le premier ticket n'est pas sorti (plus de papier, ou imprimante qui n'indique pas si elle a imprimé), le client peut-il ne recevoir **qu'un duplicata** ? Est-ce acceptable lors d'un contrôle ?
     *Pourquoi :* avec certaines imprimantes, le logiciel ne sait pas si l'original est sorti ; il imprime donc toute nouvelle copie comme duplicata.
   - **5c. Produits exonérés** : dans le détail de la TVA du ticket, faut-il écrire « Exonéré » plutôt que « 0 % » ? Une épicerie vend-elle des produits à 0 % qui **ne sont pas** exonérés ?
     *Pourquoi :* le ticket affiche aujourd'hui « 0 % » ; si les deux cas existent, il faut deux lignes séparées sur le ticket et sur le rapport Z.
     *Déjà trouvé :* le Ministère des Finances cite comme exonérés « certains produits alimentaires de base (couscous, pâtes alimentaires de qualité ordinaire, farine, semoules, …) » (finances.gov.tn, « Aperçu général sur la fiscalité », non daté, 🟡, page en partie périmée). Rien sur la mention à imprimer.
6. Le **droit sur les tickets de vente** (art. 117-I n° 10 du Code des droits d'enregistrement et de timbre) :
   - Quel montant ?
   - Quels commerces sont concernés (seulement les grandes surfaces ?) ?
   - Doit-il figurer sur le ticket ?
   *Pourquoi :* ce droit est désactivé par défaut dans le logiciel ; il faut son montant et son champ pour l'imprimer et le compter au rapport Z.
7. Le **timbre de 1 dinar par facture** : s'applique-t-il à toute facture, y compris pour un particulier qui demande une facture ? Le nouveau barème des grandes surfaces (1,500 / 2,000 DT, art. 20 LF 2026) vise-t-il aussi les tickets ?
   *Pourquoi :* décide si une facture ou un ticket émis par la caisse porte un timbre, et lequel.
8. Quand un client professionnel demande une **facture**, quelles mentions sont exigées (art. 18 du Code de la TVA), et la numérotation doit-elle être continue et séparée de celle des tickets ?
   *Pourquoi :* la facture tirée d'un ticket est prévue plus tard ; il faut ses mentions et sa numérotation.
   *Déjà trouvé :* le Ministère cite parmi les obligations des assujettis « l'utilisation des factures ou des notes d'honoraires numérotées dans une série ininterrompue » (finances.gov.tn, non daté, 🟡).

## C. Facture électronique (El Fatoora / TTN)
9. Après l'art. 53 de la LF 2026, une **vente de marchandises** d'un commerce de détail à un **client professionnel** assujetti doit-elle passer par une facture électronique TEIF ? Et la vente à un **particulier** ?
   *Pourquoi :* si oui, les ventes aux professionnels demandent une connexion TTN, hors première version aujourd'hui.
10. Que dit exactement la **note commune DGI n° 02/2026** (période transitoire, adhésion TTN) ?
    *Pourquoi :* même raison que Q9 ; nous n'avons lu que des sites d'éditeurs.

## D. TVA, conservation, données
11. Confirmer les **taux de TVA en vigueur** (19 %, 13 %, 7 %) et où trouver la liste à jour des produits à taux réduit et exonérés (alimentation de base, produits subventionnés).
    *Pourquoi :* les taux livrés avec le logiciel sont marqués « non vérifiés ».
    *Déjà trouvé :* la page du Ministère des Finances lue le 2026-12-05 donne encore 18 %, 12 % et 6 % (finances.gov.tn, non daté, 🟡) : elle est périmée et ne confirme pas les taux actuels.
12. **Durée de conservation** des tickets, des rapports Z et du journal de caisse, et forme acceptée (électronique seulement ?).
    *Pourquoi :* fixe la durée des sauvegardes et ce qu'on peut archiver.
13. Fichier clients et fidélité : faut-il une **déclaration à l'INPDP** ?
    *Pourquoi :* à régler avant le module fidélité (hors première version).

## E. Calcul de la TVA et arrondis (pour [[ADR-010 Money VAT rounding and Z report]])
14. En épicerie, les prix affichés en rayon sont-ils toujours **TTC** ? La TVA est-elle donc extraite du prix TTC ?
    *Pourquoi :* tout le calcul de la TVA part du prix TTC (hypothèse A1).
15. Sur un ticket, la TVA peut-elle être calculée **par taux sur le total du ticket** (une seule fois par taux), ou faut-il la calculer **ligne par ligne** ? Quel arrondi est admis (au millime le plus proche) ?
    *Pourquoi :* hypothèse A3 ; elle change chaque montant de TVA imprimé et le rapport Z.
16. **Arrondi en espèces** *(réécrite le 2026-12-06, hypothèse A4, [[ADR-010 Money VAT rounding and Z report]] §8, ADR-014 en projet)*
    **La pratique au comptoir :** la plus petite pièce qu'on utilise en magasin est celle de 10 millimes. En pratique, un total comme **17,427 DT** ne se paie donc pas exactement en espèces (voir 16e pour les pièces de 1, 2 et 5 millimes). L'arrondi se règle au comptoir, **dans les deux sens** :
    - certains clients donnent 17,500 DT et reprennent 0,070 DT : le magasin encaisse 17,430 DT, soit **3 millimes de plus** que le total ;
    - d'autres donnent 17,420 DT directement : le magasin encaisse **7 millimes de moins** que le total.
    Est concernée toute vente en espèces dont le total ne finit pas par 0 (en général, dès qu'il y a un article pesé).
    **Ce que le logiciel propose d'enregistrer :**
    - le **total du ticket reste exact** (17,427 DT), et la **TVA est calculée sur ce total exact**, par taux, comme pour toute vente ;
    - le montant encaissé en espèces est toujours un multiple de 10 millimes (17,430 ou 17,420 DT), sauf paiement exact (voir 16e) ;
    - l'écart, **au plus 9 millimes dans un sens ou dans l'autre**, est enregistré automatiquement comme une **ligne de paiement distincte « Arrondi »** sur le ticket (ici 3 millimes en faveur du magasin, ou 7 millimes en faveur du client) ; il n'est ni une remise ni un supplément de prix ;
    - le **rapport Z** affiche le **total des arrondis de la journée**, avec les montants par mode de paiement.
    **Questions :**
    - **16a.** Cet enregistrement vous convient-il ? Sinon, comment voulez-vous que l'écart soit enregistré ?
    - **16b.** La ligne « Arrondi » doit-elle être **imprimée sur le ticket** remis au client, ou suffit-il qu'elle figure dans le journal de caisse et au rapport Z ?
    - **16c.** L'arrondi change-t-il la **base de la TVA** ? Nous supposons que **non** : la TVA reste calculée sur le total exact du ticket (17,427 DT), et non sur le montant encaissé.
    - **16d.** Pour un **retour remboursé en espèces**, même règle : remboursement arrondi aux 10 millimes, et écart sur une ligne « Arrondi » du ticket de retour ?
    - **16e.** Les pièces de 1, 2 et 5 millimes ont encore cours légal. Si un client paie le montant exact avec ces pièces, le commerçant doit-il les accepter, et faut-il alors enregistrer le paiement exact, sans arrondi ?
    - **16f.** Encaisser jusqu'à 9 millimes de plus que le total affiché (arrondi en faveur du magasin) est-il permis au regard de la réglementation des prix ? Sinon, à qui poser la question ?
    *Pourquoi :* le logiciel doit savoir s'il enregistre l'arrondi, et comment (hypothèse A4). Sans arrondi enregistré, chaque vente en espèces laisse quelques millimes d'écart entre la caisse et le tiroir, qui s'additionnent en écart de caisse au rapport Z. Et la ligne « Arrondi » fait partie de l'enregistrement de la vente, qui ne se modifie plus une fois écrit : la changer après les premières ventes coûte cher.
    *Déjà trouvé :* **aucun texte tunisien** sur l'arrondi des paiements en espèces, ni sur la façon de l'enregistrer (recherche du 2026-12-06, ⚠️). La presse décrit un arrondi surtout en faveur du commerçant, faute de petite monnaie (La Presse, 17/09/2026, ⚠️). Les pièces de 1, 2 et 5 millimes restent officiellement en circulation mais ne sont plus utilisées (presse citant la BCT, 2019 à 2026, ⚠️).
17. **Rapport Z :** quelles informations l'expert-comptable attend-il ? Proposition :
    - ventes TTC, remises, retours;
    - HT / TVA / TTC par taux;
    - montants par mode de paiement;
    - écart de caisse;
    - numéros du premier et du dernier ticket;
    - grand total cumulé.
    Faut-il autre chose ?
    *Pourquoi :* le contenu du Z est fixé dans le logiciel (hypothèse A6) ; un ajout demande une nouvelle version.
18. **TVA sur un retour partiel :** un retour est un nouveau ticket, dont la TVA est calculée par taux sur son propre total. Si on rend une ligne à la fois, la TVA rendue peut différer d'au plus 1 millime par taux de la TVA facturée (exemple : deux lignes de 1,000 DT à 19 % → 0,319 DT facturés ; rendues séparément → 0,160 + 0,160 = 0,320 DT). Est-ce accepté ? *(hypothèse A7, [[ADR-011 Ticket lifecycle numbering refunds and data folder]])*
    *Pourquoi :* décide si un retour partiel peut rendre 1 millime de TVA de plus que facturé.
19. **Assujettissement à la TVA :** une épicerie ou une supérette est-elle en général assujettie à la TVA, ou au régime forfaitaire (art. 91 LF 2026, chiffre d'affaires ≤ 100 000 DT) ? Un commerçant non assujetti doit-il imprimer un ticket **sans** détail de TVA, **et avec quelle mention (par exemple « TVA non applicable ») ?** *(complété le 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11)*
    *Pourquoi :* décide ce que le ticket et le Z affichent pour un magasin non assujetti ; aujourd'hui, rien n'est imprimé à la place du détail de la TVA.
    *Déjà trouvé :* le régime forfaitaire vise les entreprises individuelles « non soumises à la taxe sur la valeur ajoutée selon le régime réel », avec un chiffre d'affaires d'au plus 100 000 DT, et l'impôt forfaitaire remplace « la taxe sur la valeur ajoutée en régime réel » (finances.gov.tn, non daté, 🟡, page en partie périmée). Rien sur la mention à imprimer.
20. *(ajout 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11)* Le passage de non assujetti à assujetti à la TVA (ou l'inverse) prend effet à quelle date, et faut-il le signaler sur les tickets ou le rapport Z ?
    *Pourquoi :* le logiciel applique un changement de régime à la session qui suit un rapport Z ; si la loi impose une date (1er janvier, 1er du mois), il faut la saisir à l'avance.
21. *(ajout 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11, hypothèse A10)* Un retour d'un ticket émis avant un changement d'assujettissement à la TVA doit-il reprendre la TVA du ticket d'origine, ou suivre le régime en vigueur au moment du retour ?
    *Pourquoi :* le logiciel suit aujourd'hui le régime du jour du retour. Exemple : une vente faite au forfait, rendue après le passage au réel, réduirait la TVA du rapport Z d'une TVA jamais facturée.

## F. Remise du ticket et corrections (ajout 2026-12-05)
22. Le commerçant doit-il **remettre un ticket à chaque client**, même si le client ne le demande pas ? La réponse change-t-elle entre le **régime forfaitaire** et le **régime réel** ?
    *Pourquoi :* si ce n'est pas obligatoire, on peut proposer une option « ne pas imprimer le ticket » ; si ça l'est, une vente sans ticket (panne d'imprimante) doit rester rare et tracée.
    *Déjà trouvé :* rien d'officiel sur le ticket. Le Ministère ne cite que les factures numérotées (voir Q8, 🟡).
23. **Erreur de mode de paiement** : le caissier enregistre « Carte » alors que le client a payé en espèces. Corriger par un **retour du ticket entier** suivi d'une **nouvelle vente** avec le bon mode vous convient-il ? Ou voulez-vous une **écriture de correction** dédiée, qui fait passer le montant d'un mode de paiement à l'autre sans retour ? Et si l'erreur n'est vue qu'au rapport Z, après le départ du client ?
    *Pourquoi :* le retour gonfle le total des retours du Z pour des marchandises jamais rendues, et ne marche que si le client est encore là ; votre réponse décide quand on développe la correction dédiée.
    *Déjà trouvé :* rien (question de pratique comptable).

## Réponses
| N° | Réponse | Source | Date |
|---|---|---|---|
|  |  |  |  |
