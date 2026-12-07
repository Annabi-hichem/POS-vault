---
status: open
created: 2026-12-03
updated: 2026-12-07
lang: fr
---
# Questions pour l'expert-comptable / le bureau de contrôle des impôts

> Les points ⚠️ (non vérifiés) de [[Legal & Fiscal Compliance]], à poser à un expert-comptable tunisien ou au Centre d'information fiscale à distance (81 100 400, numéro donné par l'avis du Ministère des Finances aux éditeurs de logiciels de caisse sur jibaya.tn, lu le 2026-12-03).
> Noter chaque réponse, avec sa source (texte, note commune, article), directement sous la question.
> **« Déjà trouvé »** sous une question n'est pas une réponse : c'est ce que nous avons lu, à faire confirmer ou corriger. Niveaux : ✅ lu dans le texte officiel · 🟡 page officielle (ministère, portail de l'administration), pas le texte de loi · ⚠️ presse, éditeur, ou introuvable.

**Contexte à donner :** je développe un logiciel de caisse (point de vente) pour les commerces en Tunisie. Il fonctionne hors ligne, avec une imprimante de tickets, un lecteur de codes-barres et une balance électronique. La première version vise l'alimentation de détail (épicerie, supérette, vente au poids), **sans espace de consommation sur place**.

## Ordre de l'appel (mis à jour le 2026-12-06)
1. **Utiles dès le Sprint 1** (calcul et enregistrement des ventes et retours ; sans réponse, on code sur l'hypothèse nommée) : Q14, Q15, **Q16** (arrondi en espèces : touche toute vente en espèces dont le total ne finit pas par 0), Q18, **Q24 et Q25** (codes TVA du catalogue : l'exonération alimentaire au détail en fait le cas principal).
2. **Sprint 2** (impression du ticket) : Q5 (avec 5a, 5b, 5c), Q19, Q21, Q22, Q29.
3. **Plus tard** : Q20 (Sprint 3, paramètres du magasin), Q23 (Sprint 5, paiement), Q17 avec **Q26 et Q27** (Sprint 6 ; à poser avant de figer le contenu du rapport Z, à cause de la facture globale quotidienne), Q12 (Sprint 8, sauvegardes), Q31.
4. **Avant le pilote.**
   - **Conditions du pilote : réponse obligatoire avant la première vente réelle**, même si le code est écrit avant sur une hypothèse :
     - **Q16** (arrondi en espèces, hypothèse A4) ;
     - **Q11** (taux et listes de TVA après les LF 2024 à 2026) : les taux livrés avec la caisse ne pourront plus être corrigés pour les tickets déjà émis ; poser Q30 en même temps ;
     - **Q2** (à partir de quoi il y a consommation sur place) : la liste des contrôles à l'inscription d'un magasin en dépend.
   - **À poser aussi avant le pilote :** Q1 et Q4 (un « oui » à Q1 bloquerait le type de commerce choisi), Q6, **Q5d (iii)** (numéro RNE sur le carnet de factures papier du pilote), **Q7, Q8 et Q28** (factures : la facture sur demande est obligatoire pour tout client, art. 29 loi 2015-36 ; pendant le pilote, elle sera faite sur le carnet de factures papier du magasin, voir Q28d).
5. **Hors première version** : Q3 (seulement si Q1 = oui), Q9 et Q10 (facture électronique), Q13 (fidélité).

## A. Caisse enregistreuse fiscale (NACEF)
1. Un commerce de détail **sans espace de consommation sur place** (supérette, épicerie, boucherie, primeur, boulangerie sans salon) est-il soumis, aujourd'hui ou dans un calendrier annoncé, à l'obligation de caisse enregistreuse homologuée (art. 48 LF 2016, décret 2019-1126, arrêté du 14/10/2025) ?
   *Pourquoi :* si oui, la caisse doit être homologuée avant toute vente à une épicerie ; c'est le seul point qui peut bloquer le type de commerce choisi.
   *Trouvé le 2026-12-06 (réduit la question) :* l'arrêté du 14/10/2025 (JORT n° 125, p. 2664, ✅) vise les entreprises qui exercent « à titre principale ou secondaire, de vente de nourriture et/ou de boissons préparés ou prêts à la consommation et fournissent à leurs clients des services de consommation sur place ». Le décret 2019-1126, art. 1, dit la même chose (copie DGI, ✅). À notre lecture, une épicerie sans consommation sur place n'entre pas dans la définition. **Reste à confirmer :** (a) aucun autre texte n'impose une caisse au commerce de détail ; (b) une supérette qui vend du café ou des plats prêts à consommer **avec** un coin pour les consommer est-elle couverte par « à titre … secondaire » ? (Où commence ce « coin » : Q2.)
2. *(reformulée le 2026-12-06, à poser avant le pilote)* Une supérette vend à emporter. Elle a aussi l'un ou plusieurs des éléments suivants : (a) une machine à café, sans endroit pour consommer ; (b) un comptoir ou une tablette où l'on peut boire debout ; (c) deux chaises ou une petite table. À partir duquel de ces cas fournit-elle des « services de consommation sur place » au sens de l'arrêté du 14/10/2025 ? Le critère est-il l'aménagement du magasin, ou le fait que des clients consomment sur place ? Un aménagement seulement prévu compte-t-il ?
   *Pourquoi :* fixe la limite des commerces qu'on peut équiper sans homologation. Les contrôles à l'inscription d'un magasin en dépendent : en attendant la réponse, un magasin avec un tel coin, existant ou prévu, n'est pas équipé.
   *Trouvé le 2026-12-06 :* le critère de l'arrêté est double : vendre de la nourriture ou des boissons préparées ou prêtes à consommer, **et** fournir des « services de consommation sur place », même à titre secondaire (✅, voir Q1). Les textes ne disent pas à partir de quoi il y a « consommation sur place » (deux tables ? une tablette debout ?). C'est ce point précis qu'il faut faire trancher.
3. Pour devenir **fournisseur accrédité** et faire **homologuer** un logiciel de caisse :
   - Faut-il une société (forme juridique, capital minimum) ?
   - Quels sont les frais et les délais ?
   - Le module fiscal (« S-MDF ») est-il un logiciel fourni par l'administration, ou un matériel ?
   *Pourquoi :* coût et délai de l'homologation, si Q1 ou un futur métier l'exige.
4. Un commerçant non soumis à NACEF peut-il utiliser librement un logiciel de caisse non homologué ? Y a-t-il des conditions (inaltérabilité, journal, rapport Z) ?
   *Pourquoi :* dit si notre journal non modifiable et notre rapport Z suffisent.
   *Trouvé le 2026-12-06 :* aucun texte ne fixe de règle technique pour une caisse hors NACEF. En revanche, le Code de la TVA (art. 18 II, consolidation officielle DGELF au 01/01/2023, ✅) oblige le détaillant assujetti à établir **chaque jour une facture globale** pour les ventes sans facture, et le détaillant sans comptabilité conforme à tenir au jour le jour le chiffre d'affaires de ces ventes « sur la base de l'arrêté de caisse ». À notre lecture, la clôture de caisse a un rôle légal. Voir les nouvelles questions Q26 et Q27.

## B. Tickets de caisse et factures
5. Quelles **mentions obligatoires** sur un **ticket de caisse** remis à un particulier : matricule fiscal, détail de la TVA par taux, numéro, date et heure ?
   *Pourquoi :* fixe la liste des champs obligatoires du ticket (hypothèse A8 aujourd'hui : nom, adresse, matricule fiscal).
   *Déjà trouvé :* les mentions d'une **facture** (art. 18 du Code de la TVA), citées par la presse (Tuniscope, 23/01/2026, ⚠️). Rien sur le ticket de caisse.
   *Trouvé le 2026-12-06 :* les mentions de la **facture** sont maintenant lues dans le Code (art. 18 II, ✅ DGELF) : date ; identité et adresse du client (et son identifiant fiscal s'il doit déposer une déclaration d'existence) ; numéro de la carte d'identification fiscale du vendeur ; désignation et prix hors taxe ; taux et montants de la TVA. Pour le **ticket**, le seul modèle officiel est l'art. 7 du décret 2019-1126 (caisses NACEF seulement, ✅ copie DGI) : numéro de ticket, identifiant du module fiscal, date, raison sociale, nom commercial et matricule fiscal, type d'opération (achat, remboursement, formation), type de ticket (normal, copie avec un numéro différent, pro-forma), articles avec quantité et **prix hors taxes**, total, montant et taux des taxes, mode de paiement, montant payé et rendu, code QR. Toujours rien pour un ticket hors NACEF. Voir Q29.
   - **5a. Réimpression** *(ajout 2026-12-05)* : un ticket réimprimé doit-il porter la mention « DUPLICATA » ? Faut-il aussi la date de réimpression ?
     *Pourquoi :* le logiciel marque déjà toute réimpression « DUPLICATA », pour qu'une copie ne passe jamais pour une deuxième vente.
     *Déjà trouvé :* rien pour les tickets. La seule règle officielle voisine vise la **facture électronique** : sa copie papier porte « Copie de la facture électronique enregistrée auprès de l'organisme agréé sous le numéro de référence unique… » (idaraty.tn, mis à jour le 2026-11-09, 🟡).
     *Trouvé le 2026-12-06 :* pour les caisses NACEF, le décret 2019-1126 (art. 7, ✅ copie DGI) prévoit un « type de ticket (normal, copie avec un numéro différent, pro-forma) » : la copie y porte **un autre numéro**, et non le même numéro marqué « DUPLICATA ». Ce n'est pas obligatoire hors NACEF ; la question devient : quelle pratique préférez-vous pour une épicerie ?
   - **5b.** Si le premier ticket n'est pas sorti (plus de papier, ou imprimante qui n'indique pas si elle a imprimé), le client peut-il ne recevoir **qu'un duplicata** ? Est-ce acceptable lors d'un contrôle ?
     *Pourquoi :* avec certaines imprimantes, le logiciel ne sait pas si l'original est sorti ; il imprime donc toute nouvelle copie comme duplicata.
   - **5c. Produits exonérés** : dans le détail de la TVA du ticket, faut-il écrire « Exonéré » plutôt que « 0 % » ? Une épicerie vend-elle des produits à 0 % qui **ne sont pas** exonérés ?
     *Pourquoi :* dans le logiciel, chaque code TVA s'imprime sous son propre libellé (par exemple « Exonéré ») et a sa propre ligne sur le ticket et sur le rapport Z ; il faut savoir quel libellé imprimer, et s'il existe un autre cas que l'exonération.
     *Déjà trouvé :* le Ministère des Finances cite comme exonérés « certains produits alimentaires de base (couscous, pâtes alimentaires de qualité ordinaire, farine, semoules, …) » (finances.gov.tn, « Aperçu général sur la fiscalité », non daté, 🟡, page en partie périmée). Rien sur la mention à imprimer.
     *Trouvé le 2026-12-06 (répond à la 2e partie) :* le Code de la TVA ne prévoit **aucun taux de 0 %** (art. 7 : 19 %, 7 %, 13 %, ✅ DGELF au 01/01/2023), et une opération exonérée n'ouvre pas droit à déduction (art. 9), contrairement à une opération taxable. À notre lecture, une épicerie ne vend pas de produits « à 0 % » au sens propre, mais des produits **exonérés** ; selon l'art. 1 §II 11 (voir Q24, lecture à confirmer), ce seraient la plupart de ses produits alimentaires. Reste la 1re partie : quelle mention imprimer (« Exonéré », « Exo. », autre) ?
     *Trouvé le 2026-12-06 :* le Code emploie le mot « exonérés » (art. 1 §II 11 ; chapitre I, section « Exonérations » ; tableau A), mais aucun texte lu ne fixe la mention à imprimer sur un ticket. L'art. 7 ne donne pas non plus de nom aux taux ( « au taux de 19% », « au taux de 7 % » pour le tableau B, « au taux de 13% » pour une liste).
   - **5d. Registre de commerce ou RNE** *(ajout 2026-12-07)* : le logiciel prévoit aujourd'hui un champ facultatif « Registre de commerce », imprimé « RC : … » sous le matricule fiscal.
     - (i) Le **ticket de caisse** remis à un particulier fait-il partie des documents de l'art. 50 de la loi 2018-52, en particulier des « المقتطعات المتعلقة بنشاطه » (que nous lisons comme les « récépissés concernant son activité » de l'ancienne loi 95-44, art. 67) ? Faut-il donc y imprimer le numéro d'inscription au RNE ?
     - (ii) Le « عدد الترسيم بالسجل » de l'art. 50 est-il l'**identifiant unique** du RNE, c'est-à-dire l'identifiant fiscal (art. 14) ? Si oui, le matricule fiscal imprimé sur le ticket et sur la facture suffit-il, ou faut-il une ligne distincte (« RNE : … ») ?
     - (iii) Sur les **factures** (le carnet papier du magasin pendant le pilote, puis les factures tirées d'un ticket), quelle mention exacte faut-il pour le numéro RNE, et avec quel libellé ?
     - (iv) Si le magasin est exploité par une **société** (SARL, SUARL), le Code des sociétés commerciales impose-t-il d'autres mentions sur les factures ou les tickets (forme, capital, numéro au registre) ?
     - (v) Un commerçant inscrit avant 2019 peut-il encore utiliser son **ancien numéro de registre de commerce** sur ses documents, ou est-ce un « numéro incorrect » au sens de l'art. 58 ?
     - (vi) L'identifiant unique est-il bien formé des **8 premiers caractères du matricule fiscal** (7 chiffres et la lettre clé) ?
     *Pourquoi :* décide si le ticket et les paramètres du magasin gardent un champ distinct pour le registre, avec quel libellé. L'art. 58 punit d'une amende de 250 à 10 000 DT l'absence du numéro ou un numéro incorrect sur les documents de l'art. 50 : un ancien numéro RC imprimé par erreur serait un risque pour le commerçant.
     *Déjà trouvé (2026-12-07) :* loi n° 2018-52 du 29/10/2018 relative au registre national des entreprises (JORT n° 89 du 06/11/2018, texte arabe lu sur jort.tn par un outil, pas par une personne, ✅) :
     - l'art. 64 abroge la loi 95-44 relative au registre du commerce ;
     - l'art. 8 garde un « سجل تجاري » (registre de commerce) comme sous-registre du RNE ;
     - l'art. 14 fait de l'identifiant fiscal attribué par l'administration fiscale l'identifiant unique de l'entreprise pendant toute son existence ;
     - l'art. 62 charge le Centre de changer les numéros des personnes inscrites sous la loi 95-44 ;
     - l'art. 50 impose d'indiquer le numéro d'inscription sur « قائماته ومطالب شرائه وجداول أسعار بضاعته أو خدماته وإعلاناته وكل مراسلاته والمقتطعات المتعلقة بنشاطه » ;
     - l'art. 58 fixe l'amende : 250 à 10 000 DT.
     Aucun texte lu ne nomme le ticket de caisse. Le Code de la TVA (art. 18 II), la loi 2015-36 (art. 33) et le décret 2019-1126 (art. 7) ne demandent pas de numéro de registre, seulement le matricule fiscal. Structure du matricule fiscal selon un cahier des charges du Ministère des Finances (2007, 🟡) : 13 caractères, soit 7 chiffres, la clé, le code TVA, le code catégorie et 3 chiffres pour l'établissement secondaire. « Identifiant unique = 8 premiers caractères du matricule fiscal » : sites non officiels seulement (⚠️).
6. Le **droit sur les tickets de vente** (art. 117-I n° 10 du Code des droits d'enregistrement et de timbre) :
   - Quel montant ?
   - Quels commerces sont concernés (seulement les grandes surfaces ?) ?
   - Doit-il figurer sur le ticket ?
   *Pourquoi :* ce droit est désactivé par défaut dans le logiciel ; il faut son montant et son champ pour l'imprimer et le compter au rapport Z.
   *Trouvé le 2026-12-06 (réduit la question) :* art. 117-I-10° du CDET (lois.tn, à jour au 01/01/2025, ✅ copie ; ajouté par l'art. 54 de la LF 2022, en vigueur depuis le 01/02/2022) : « 100 millimes sur chaque ticket de vente » délivré par les grandes surfaces commerciales, les magasins à rayons multiples relevant de la direction des grandes entreprises ou de la direction des moyennes entreprises, et les exploitants sous franchise d'une marque ou enseigne étrangère. Une épicerie de quartier n'est pas visée. **Restent :** (a) une supérette à plusieurs rayons rattachée à la DME est-elle un « magasin à rayons multiples » ? (b) les 100 millimes s'ajoutent-ils au total payé par le client, ou sont-ils à la charge du magasin ? (c) faut-il les imprimer sur le ticket ?
7. Le **timbre de 1 dinar par facture** : s'applique-t-il à toute facture, y compris pour un particulier qui demande une facture ? Le nouveau barème des grandes surfaces (1,500 / 2,000 DT, art. 20 LF 2026) vise-t-il aussi les tickets ?
   *Pourquoi :* décide si une facture ou un ticket émis par la caisse porte un timbre, et lequel.
   *Trouvé le 2026-12-06 :* le timbre sur factures (art. 117-I n° 6 du CDET) était de 1 dinar dans la version lue, mais il a été **modifié par l'art. 69 de la LF 2023** ; le montant actuel n'a pas été lu (⚠️). Le barème 1,500 / 2,000 DT (n° 6 bis) vise les **factures** des grandes surfaces ; les **tickets** des grandes surfaces relèvent du droit de 100 millimes (n° 10, voir Q6). La définition « plus de 1 500 m² » ne vient que de la presse (⚠️).
8. Quand un client professionnel demande une **facture**, quelles mentions sont exigées (art. 18 du Code de la TVA), et la numérotation doit-elle être continue et séparée de celle des tickets ?
   *Pourquoi :* la facture tirée d'un ticket est prévue plus tard ; il faut ses mentions et sa numérotation.
   *Déjà trouvé :* le Ministère cite parmi les obligations des assujettis « l'utilisation des factures ou des notes d'honoraires numérotées dans une série ininterrompue » (finances.gov.tn, non daté, 🟡).
   *Trouvé le 2026-12-06 :* même règle dans le Code (art. 18 III : « d'utiliser des factures numérotées dans une série ininterrompue », ✅ DGELF). La loi 2015-36 (art. 29, JORT n° 77, ✅) oblige aussi le détaillant à « délivrer la facture à tout consommateur qui en fait la demande » : la facture sur demande concerne **aussi les particuliers**, pas seulement les professionnels. Voir Q28.

## C. Facture électronique (El Fatoora / TTN)
9. Après l'art. 53 de la LF 2026, une **vente de marchandises** d'un commerce de détail à un **client professionnel** assujetti doit-elle passer par une facture électronique TEIF ? Et la vente à un **particulier** ?
   *Pourquoi :* si oui, les ventes aux professionnels demandent une connexion TTN, hors première version aujourd'hui.
   *Trouvé le 2026-12-06 (réduit la question) :* le portail idaraty.tn (mis à jour le 2026-11-09, 🟡) limite l'obligation aux opérations avec l'État, les collectivités et les entreprises publiques par les entreprises relevant de la DGE, « pour la vente de médicaments et de produits pétroliers entre professionnels, sauf les détaillants », et aux prestations de services (art. 53 LF 2026, ✅). La vente de marchandises au particulier n'y figure pas. **Reste :** la vente de **marchandises** d'une épicerie à un professionnel assujetti est-elle hors obligation ?
10. Que dit exactement la **note commune DGI n° 02/2026** (période transitoire, adhésion TTN) ?
    *Pourquoi :* même raison que Q9 ; nous n'avons lu que des sites d'éditeurs.

## D. TVA, conservation, données
11. Confirmer les **taux de TVA en vigueur** (19 %, 13 %, 7 %) et où trouver la liste à jour des produits à taux réduit et exonérés (alimentation de base, produits subventionnés).
    *Pourquoi :* les taux livrés avec le logiciel sont marqués « non vérifiés ». **Réponse nécessaire avant la première vente réelle** : un ticket émis à un mauvais taux ne se corrige plus une fois enregistré.
    *Déjà trouvé :* la page du Ministère des Finances lue le 2026-12-05 donne encore 18 %, 12 % et 6 % (finances.gov.tn, non daté, 🟡) : elle est périmée et ne confirme pas les taux actuels.
    *Trouvé le 2026-12-06 :* la consolidation officielle du Code de la TVA (DGELF, à jour au 01/01/2023, ✅) donne 19 % (opérations « non soumis à un autre taux »), 7 % (tableau B) et 13 % (liste qui comprend le gaz butane en bouteilles de 13 kg ou moins et l'électricité basse tension). Pas de 0 %. **Reste :** les LF 2024, 2025 et 2026 ont-elles modifié les taux ou les listes utiles à une épicerie (tableaux A et B) ? Où trouver une version consolidée à jour ?
    *Corrigé et complété le 2026-12-06 :* l'art. 7 ne dit pas « taux général » (l'expression vient de la page du Ministère, 🟡). La version arabe de l'art. 7 sur lois.tn, à jour au 01/01/2026 (🟡 : copie non officielle, lue par un outil ; aucun texte officiel postérieur à 2023 lu), donne toujours 19 %, 7 % (tableau B) et 13 % ; les LF 2023 (art. 44) et 2025 (art. 31 et 64) n'y modifient que la liste à 13 %, et le gaz en bouteilles de 13 kg ou moins y figure encore. **Reste :** les listes des tableaux A et B après 2023, et une source consolidée officielle à jour.
12. **Durée de conservation** des tickets, des rapports Z et du journal de caisse, et forme acceptée (électronique seulement ?).
    *Pourquoi :* fixe la durée des sauvegardes et ce qu'on peut archiver.
    *Trouvé le 2026-12-06 (réduit la question) :* loi 96-112, art. 25 (JORT n° 105, 31/12/1996, ✅) : « Les états financiers … ainsi que les documents, les livres, les balances et les pièces justificatives y afférentes sont conservés pendant dix ans au moins. » Le Ministère dit aussi dix ans (finances.gov.tn, FAQ non datée, 🟡). La loi 2015-36 (art. 33, ✅) impose au moins trois ans pour les factures. **Reste :** les tickets, les rapports Z et le journal de caisse sont-ils des « pièces justificatives » au sens de cet article ? Une conservation **uniquement électronique** est-elle acceptée ?
13. Fichier clients et fidélité : faut-il une **déclaration à l'INPDP** ?
    *Pourquoi :* à régler avant le module fidélité (hors première version).

## E. Calcul de la TVA et arrondis (pour [[ADR-010 Money VAT rounding and Z report]])
14. En épicerie, les prix affichés en rayon sont-ils toujours **TTC** ? La TVA est-elle extraite du prix TTC, ou ajoutée à un prix HT ?
    *Pourquoi :* tout le calcul de la TVA part du prix TTC (hypothèse A1).
    *Trouvé le 2026-12-06 (répond à la 1re partie) :* loi 2015-36, art. 29 (JORT n° 77, ✅) : « Le prix affiché est le prix au comptant toutes taxes comprises et en monnaie nationale. » Le prix affiché est donc TTC par la loi. **Reste à confirmer :** la TVA s'extrait bien de ce prix TTC (et non s'ajoute).
15. Sur un ticket, la TVA peut-elle être calculée **par taux sur le total du ticket** (une seule fois par taux), ou faut-il la calculer **ligne par ligne** ? Quel arrondi est admis (au millime le plus proche) ?
    *Pourquoi :* hypothèse A3 ; elle change chaque montant de TVA imprimé et le rapport Z.
    *Trouvé le 2026-12-06 :* toujours aucun texte sur le calcul ligne par ligne ou par taux, ni sur l'arrondi. L'arrêté du 20/02/2020 cité par un rapport (« l'arrondi n'est pas admis dans l'enregistrement des opérations ») vise la **comptabilité générale de l'État**, pas un commerçant (JORT n° 18, 03/03/2020, ✅). Un point nouveau : pour les ventes sous facture globale, l'art. 6 I 11) du Code de la TVA calcule la TVA due à partir de **pourcentages d'achats** par taux (✅ DGELF). Si cette méthode s'applique, la TVA du ticket sert moins pour la déclaration. Voir Q27.
16. **Arrondi en espèces** *(réécrite le 2026-12-06, hypothèse A4, [[ADR-010 Money VAT rounding and Z report]] §8, ADR-014 acceptée le 2026-12-07)*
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
    - **16a.** Comment l'écart doit-il être enregistré ? Cet enregistrement pose-t-il un problème comptable ou fiscal ?
    - **16b.** La ligne « Arrondi » doit-elle être **imprimée sur le ticket** remis au client, ou suffit-il qu'elle figure dans le journal de caisse et au rapport Z ?
    - **16c.** L'arrondi change-t-il la **base de la TVA** ? Nous supposons que **non** : la TVA reste calculée sur le total exact du ticket (17,427 DT), et non sur le montant encaissé.
    - **16d.** Pour un **retour remboursé en espèces**, même règle : remboursement arrondi aux 10 millimes, et écart sur une ligne « Arrondi » du ticket de retour ?
    - **16e.** Les pièces de 1, 2 et 5 millimes ont encore cours légal. Si un client paie le montant exact avec ces pièces, le commerçant doit-il les accepter, et faut-il alors enregistrer le paiement exact, sans arrondi ?
    - **16f.** Encaisser jusqu'à 9 millimes de plus que le total affiché (arrondi en faveur du magasin) est-il permis au regard de la réglementation des prix ? Sinon, à qui poser la question ? *(Si la réponse est non, le logiciel arrondira toujours en faveur du client.)*
    *Pourquoi :* le logiciel doit savoir s'il enregistre l'arrondi, et comment (hypothèse A4). Sans arrondi enregistré, chaque vente en espèces laisse quelques millimes d'écart entre la caisse et le tiroir, qui s'additionnent en écart de caisse au rapport Z. Et la ligne « Arrondi » fait partie de l'enregistrement de la vente, qui ne se modifie plus une fois écrit : la changer après les premières ventes coûte cher.
    *Déjà trouvé :* **aucun texte tunisien** sur l'arrondi des paiements en espèces, ni sur la façon de l'enregistrer (recherche du 2026-12-06, ⚠️). La presse décrit un arrondi surtout en faveur du commerçant, faute de petite monnaie (La Presse, 17/09/2026, ⚠️). Les pièces de 1, 2 et 5 millimes restent officiellement en circulation mais ne sont plus utilisées (presse citant la BCT, 2019 à 2026, ⚠️).
    *Trouvé le 2026-12-06 (deuxième recherche) :*
    - **16e :** la loi n° 58-109 du 18/10/1958, art. 2, limiterait le pouvoir libératoire des pièces : 100 millimes pour les pièces de 1 et 2 millimes, un demi-dinar pour celles de 5 millimes (cité par un rapport et par un résumé de recherche du recueil de la BCT ; le PDF de la BCT n'a pas pu être lu, ⚠️). Si c'est exact, un paiement exact de 17,427 DT avec ces pièces est valable dans ces limites.
    - **16f :** la loi 2015-36, art. 29 (✅) dit que « le prix affiché est le prix au comptant toutes taxes comprises ». C'est le texte à mettre en face d'un arrondi **vers le haut** : encaisser 17,430 DT pour un prix au comptant de 17,427 DT. Aucun texte lu n'interdit ni n'autorise cet écart. La loi ne dit rien sur l'arrondi.
    - **16a / 16c :** l'arrêté du 20/02/2020 (« L'arrondi n'est pas admis dans l'enregistrement des opérations ») vise la comptabilité de l'État (✅), pas un commerçant. De toute façon, le logiciel n'arrondit pas l'enregistrement : le total et la TVA restent exacts au millime, et l'écart est une ligne à part.
17. **Rapport Z :** quelles informations l'expert-comptable attend-il ? Proposition :
    - ventes TTC, remises, retours;
    - HT / TVA / TTC par code TVA (dont Exonéré) ;
    - montants par mode de paiement;
    - écart de caisse;
    - numéros du premier et du dernier ticket;
    - grand total cumulé.
    Faut-il autre chose ?
    *Pourquoi :* le contenu du Z est fixé dans le logiciel (hypothèse A6) ; un ajout demande une nouvelle version.
    *Trouvé le 2026-12-06 :* le Code de la TVA (art. 18 II, ✅ DGELF) demande au détaillant assujetti une **facture globale quotidienne** pour les ventes sans facture, et au détaillant sans comptabilité conforme un relevé quotidien du chiffre d'affaires « sur la base de l'arrêté de caisse ». L'art. 6 I 11) distingue le chiffre d'affaires **facturé** de celui **sous facture globale**. Le Z pourrait avoir à séparer les ventes ayant fait l'objet d'une facture des autres, et à montrer une ligne « Exonéré ». Voir Q26 et Q27.
    - **17a** *(ajout 2026-12-06)* : une ligne de TVA **nette négative** sur le Z est-elle acceptable, ou faut-il la séparer ? Exemple : après un changement de taux, la session ne vend plus qu'au nouveau taux, mais un client rapporte un article vendu à l'ancien taux. Le retour reprend l'ancien taux ; si le Z compense la TVA des ventes et celle des retours (avoirs) par taux, la ligne de l'ancien taux est négative. Faut-il plutôt deux colonnes, TVA des ventes et TVA des retours, sans compensation ?
      *Pourquoi :* décide si le Z montre la TVA par taux en net, ou en deux montants séparés ; le contenu du Z ne change plus une fois écrit.
18. **TVA sur un retour partiel :** un retour est un nouveau ticket, dont la TVA est calculée par taux sur son propre total. Si on rend une ligne à la fois, la TVA rendue peut différer d'au plus 1 millime par taux de la TVA facturée (exemple : deux lignes de 1,000 DT à 19 % → 0,319 DT facturés ; rendues séparément → 0,160 + 0,160 = 0,320 DT). Est-ce accepté ? *(hypothèse A7, [[ADR-011 Ticket lifecycle numbering refunds and data folder]])*
    *Pourquoi :* décide si un retour partiel peut rendre 1 millime de TVA de plus que facturé.
19. **Assujettissement à la TVA :** une épicerie ou une supérette est-elle en général assujettie à la TVA, ou au régime forfaitaire (art. 91 LF 2026, chiffre d'affaires ≤ 100 000 DT) ? Un commerçant non assujetti doit-il imprimer un ticket **sans** détail de TVA, **et avec quelle mention (par exemple « TVA non applicable ») ?** *(complété le 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11)*
    *Pourquoi :* décide ce que le ticket et le Z affichent pour un magasin non assujetti ; aujourd'hui, rien n'est imprimé à la place du détail de la TVA.
    *Déjà trouvé :* le régime forfaitaire vise les entreprises individuelles « non soumises à la taxe sur la valeur ajoutée selon le régime réel », avec un chiffre d'affaires d'au plus 100 000 DT, et l'impôt forfaitaire remplace « la taxe sur la valeur ajoutée en régime réel » (finances.gov.tn, non daté, 🟡, page en partie périmée). Rien sur la mention à imprimer.
    *Trouvé le 2026-12-06 (réduit la question) :* le Code de la TVA (art. 1 §II 11, ✅ DGELF au 01/01/2023) soumet à la TVA « la vente des produits en l'état par les commerçants détaillants qui réalisent un chiffre d'affaires annuel global égal ou supérieur à 100000 dinars », seuil qui « couvre toutes les ventes quel que soit leur régime fiscal ». Le détaillant qui vend de l'alcool est assujetti quel que soit son chiffre d'affaires (art. 2 III). L'art. 18 II exclut les forfaitaires de l'obligation de facture (✅). **Restent :** la mention à imprimer, et Q25.
20. *(ajout 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11)* Le passage de non assujetti à assujetti à la TVA (ou l'inverse) prend effet à quelle date, et faut-il le signaler sur les tickets ou le rapport Z ?
    *Pourquoi :* le logiciel applique un changement de régime à la session qui suit un rapport Z ; si la loi impose une date (1er janvier, 1er du mois), il faut la saisir à l'avance.
21. *(ajout 2026-12-05, [[ADR-013 Shop fiscal settings]], suivi 11, hypothèse A10)* Un retour d'un ticket émis avant un changement d'assujettissement à la TVA doit-il reprendre la TVA du ticket d'origine, ou suivre le régime en vigueur au moment du retour ?
    *Pourquoi :* le logiciel suit aujourd'hui le régime du jour du retour. Exemple : une vente faite au forfait, rendue après le passage au réel, réduirait la TVA du rapport Z d'une TVA jamais facturée.

## F. Remise du ticket et corrections (ajout 2026-12-05)
22. Le commerçant doit-il **remettre un ticket à chaque client**, même si le client ne le demande pas ? La réponse change-t-elle entre le **régime forfaitaire** et le **régime réel** ?
    *Pourquoi :* si ce n'est pas obligatoire, on peut proposer une option « ne pas imprimer le ticket » ; si ça l'est, une vente sans ticket (panne d'imprimante) doit rester rare et tracée.
    *Déjà trouvé :* rien d'officiel sur le ticket. Le Ministère ne cite que les factures numérotées (voir Q8, 🟡).
23. **Erreur de mode de paiement** : le caissier enregistre « Carte » alors que le client a payé en espèces. Comment doit-on corriger : par un **retour du ticket entier** suivi d'une **nouvelle vente** avec le bon mode, ou par une **écriture de correction** dédiée, qui fait passer le montant d'un mode de paiement à l'autre sans retour ? Et si l'erreur n'est vue qu'au rapport Z, après le départ du client ?
    *Pourquoi :* le retour gonfle le total des retours du Z pour des marchandises jamais rendues, et ne marche que si le client est encore là ; votre réponse décide quand on développe la correction dédiée.
    *Déjà trouvé :* rien (question de pratique comptable).

## G. TVA de l'épicerie, facture globale, factures sur demande (ajout 2026-12-06)
> Questions issues de la recherche du 2026-12-06 (voir [[Legal & Fiscal Compliance]], « Research round 2026-12-06 »). Sources : Code de la TVA, consolidation officielle DGELF « à jour au 1er janvier 2023 » (jibaya.tn) ; les LF 2024 à 2026 n'y sont pas.

24. **Exonération des produits alimentaires au détail** (art. 1 §II 11 du Code de la TVA) : « Sont exonérés de la taxe sur la valeur ajoutée lors de la vente par les commerçants détaillants, les produits alimentaires à l'exclusion des boissons alcoolisées, vins et bière et les produits soumis au régime de l'homologation administrative des prix et les médicaments et les produits pharmaceutiques ».
    - **24a.** Dans cette phrase, « à l'exclusion de » vise-t-il seulement les boissons alcoolisées, ou aussi les produits homologués et les médicaments ? Pouvez-vous le vérifier sur le texte arabe ?
    - **24b.** Quels produits d'une épicerie assujettie restent soumis à la TVA ?
    - **24c.** Où trouver la liste des « produits soumis au régime de l'homologation administrative des prix » ? Comprend-elle des produits non alimentaires vendus en épicerie (gaz butane, par exemple) ?
    - **24d.** Ce paragraphe a-t-il changé depuis le 01/01/2023 (LF 2024, 2025, 2026) ?
    - **24e.** Les eaux, boissons non alcoolisées, café, thé, confiserie, aliments pour animaux et tabac sont-ils des « produits alimentaires » exonérés au détail ?
    *Pourquoi :* décide le code TVA de chaque article du catalogue. Le logiciel n'aura pas de code TVA par défaut : chaque article recevra un code choisi.
    *Déjà trouvé :* texte cité ci-dessus (✅, consolidation DGELF en français ; le texte arabe, qui fait foi, n'a pas été lu). La page du Ministère « Quels sont les secteurs soumis à la TVA ? » place hors TVA au détail « les produits alimentaires, … les médicaments et produits pharmaceutiques … et les produits soumis à l'homologation administrative des prix » (finances.gov.tn, non daté, 🟡). Les lectures du texte faites par des outils d'IA divergent sur 24a ; elles ne valent pas source.
25. **Épicerie sous le seuil de 100 000 DT :** un commerçant détaillant dont le chiffre d'affaires annuel global est inférieur à 100 000 DT, et qui ne vend pas d'alcool, est-il hors TVA pour la revente en l'état ? Peut-il **opter** pour la TVA ? S'il vend de la bière, est-il assujetti dès le premier dinar (art. 2 III) et sur quelles ventes ?
    *Pourquoi :* décide si le ticket d'une petite épicerie affiche un détail de TVA (voir Q19).
    *Déjà trouvé :* art. 1 §II 11 et art. 2 III (✅ DGELF). Le seuil « couvre toutes les ventes quel que soit leur régime fiscal » ; à notre lecture, les ventes exonérées comptent aussi. L'art. 2 III vise les détaillants de boissons alcoolisées « nonobstant les dispositions du paragraphe premier du numéro 11 de l'article premier ».
26. **Facture globale quotidienne** (art. 18 II : « le commerçant détaillant est tenu quotidiennement d'établir une facture globale ») :
    - **26a.** Quelles mentions doit-elle porter ? Les mêmes que toute facture (date, matricule du vendeur, désignation, prix HT, taux et montants de TVA) ?
    - **26b.** Prend-elle un numéro dans la **même série ininterrompue** que les factures individuelles (art. 18 III) ?
    - **26c.** Le rapport Z du logiciel, s'il porte ces mentions et un numéro, peut-il **tenir lieu** de facture globale, ou faut-il imprimer un document séparé ?
    - **26d.** Les ventes pour lesquelles une facture individuelle a été remise doivent-elles être **exclues** de la facture globale du jour ?
    - **26e.** Les commerçants au régime forfaitaire en sont-ils dispensés ?
    *Pourquoi :* si le Z peut servir de facture globale, il faut le prévoir dans son contenu et sa numérotation avant la première version, car les Z ne se modifient plus une fois écrits.
    *Déjà trouvé :* l'obligation (art. 18 II, ✅ DGELF). Le détaillant sans comptabilité conforme tient aussi au jour le jour le chiffre d'affaires des ventes sous facture globale « sur la base de l'arrêté de caisse » (✅ DGELF). Rien sur la forme.
27. **Calcul de la TVA due sur les ventes au détail** (art. 6 I 11) : pour les ventes sous facture globale, la TVA serait calculée « sur la base d'une assiette résultant de l'application de pourcentages au chiffre d'affaires mensuel … Ces pourcentages sont fixés sur la base des achats soumis à chaque taux par rapport au montant global des achats mensuels. »
    - **27a.** Cette méthode est-elle **obligatoire** ou **facultative** pour un détaillant assujetti ? Pouvez-vous déclarer à la place la TVA réelle par taux, calculée par la caisse ?
    - **27b.** Que doit vous fournir le logiciel chaque mois : le chiffre d'affaires TTC des ventes **facturées** (par taux) et celui des ventes **sous facture globale** (total seulement, ou par taux) ? Faut-il aussi les achats par taux (hors première version) ?
    *Pourquoi :* décide ce que le rapport Z et l'export mensuel doivent séparer, et si la TVA par taux calculée sur chaque ticket (hypothèse A3) sert à la déclaration ou seulement à l'affichage.
    *Déjà trouvé :* le texte cité (✅ DGELF, au 01/01/2023). Rien sur son caractère obligatoire.
28. **Facture sur demande d'un particulier** (loi 2015-36, art. 29 : « Le détaillant … est tenu de délivrer la facture à tout consommateur qui en fait la demande », ✅) :
    - **28a.** Quelles mentions pour une facture remise à un particulier (nom et adresse du client obligatoires ? prix HT par ligne ?) ?
    - **28b.** Porte-t-elle un timbre fiscal (voir Q7) ?
    - **28c.** L'art. 29 renvoie à un arrêté du ministre du commerce qui rend la facture obligatoire pour certains secteurs ou au-delà d'un montant. Connaissez-vous cet arrêté, et vise-t-il l'alimentation de détail ?
    - **28d.** *(ajout 2026-12-06)* Pendant le pilote, la caisse n'émettra pas encore de facture. Le magasin utilisera son **carnet de factures papier numérotées** ; chaque facture citera le numéro du ticket de caisse. En attendant la réponse à Q26d, faut-il retirer ces tickets du chiffre d'affaires global du jour ? Si oui, qui le fait (le commerçant, le cabinet) et sur quel document ? Ce carnet papier répond-il aux exigences de l'art. 18 III (série ininterrompue) ?
    *Pourquoi :* la facture sur demande devient une obligation pour tout magasin, pas une option B2B ; elle doit entrer plus tôt dans le plan.
    *Déjà trouvé :* l'art. 29 renvoie bien à un arrêté : « La liste des secteurs et le seuil du montant sont fixés par arrêté du ministre chargé du commerce. » L'art. 46 punit d'une amende de 50 à 2 000 dinars les manquements, entre autres, à l'art. 29 (JORT, texte français, ✅). L'arrêté lui-même n'a pas été trouvé.
29. **Mentions du ticket hors NACEF :** l'art. 7 du décret 2019-1126 donne la seule liste officielle (voir Q5). Pour une épicerie hors NACEF, conseillez-vous de s'en rapprocher ? En particulier : (a) le matricule fiscal ; (b) le **prix hors taxes** par ligne, alors que le rayon affiche des prix TTC : faut-il des prix HT par ligne, ou des prix TTC par ligne avec la TVA par code TVA en bas du ticket ? (c) le type d'opération (vente, remboursement) ; (d) le montant payé et le montant rendu ; (e) *(ajout 2026-12-06)* faut-il imprimer **à la fois** la « raison sociale » et le « nom commercial » (l'art. 7 cite les deux), ou l'un des deux suffit-il ?
    *Pourquoi :* fixe le modèle du ticket ; s'aligner sur l'art. 7 faciliterait un passage futur à NACEF si le commerce de détail y entrait un jour. Pour (e) : les coordonnées fiscales du magasin sont conservées en historique et ne se modifient jamais après coup (un changement crée une nouvelle version) ; il faut donc savoir avant la première vente combien de noms le ticket imprime.
30. **Taux non alimentaires dans une épicerie :** vendus au détail par une épicerie assujettie, à quel taux sont (a) le savon ordinaire ; (b) les bouteilles de gaz butane de 13 kg ou moins ; (c) les autres produits d'entretien et d'hygiène ?
    *Pourquoi :* ce sont les cas où le commerçant risque de choisir un mauvais taux pour un article.
    *Déjà trouvé :* art. 7 (✅, au 01/01/2023) : 19 % pour les opérations sans autre taux ; 7 % pour le tableau B ; 13 % notamment pour le « Gaz de pétrole, propane et butane conditionné dans des bouteilles d'un poids net n'excédant pas treize kilogrammes ». Le tableau B lu le 2026-12-06 semblait citer le savon ordinaire (n° 6), mais nous n'avons pas pu en garder le texte exact (⚠️). Pour le butane, voir aussi Q24c (prix homologués).
31. **Paiements en espèces de 5 000 DT ou plus** (art. 83 ter du CDPF, ajouté par l'art. 60 de la LF 2023, selon un rapport, ⚠️ non lu) : une amende vise-t-elle le **vendeur** qui encaisse en espèces (un rapport parle de 8 % si l'identité du client n'est pas déclarée) ? Le logiciel doit-il signaler ces ventes ou noter l'identité du client ?
    *Pourquoi :* rare en épicerie, mais si une obligation pèse sur le vendeur, la caisse doit au moins le signaler.

## Réponses
| N° | Réponse | Source | Date |
|---|---|---|---|
|  |  |  |  |
