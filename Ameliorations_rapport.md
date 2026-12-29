# Rapport de fin de mission IT Helper BVA1 : améliorations à faire

Références : numéros de sections, de tableaux et de figures **de votre version 020** (l'original). Je n'ai rien modifié ici : tout est à faire par vous. Le fichier 021 que j'avais généré peut être ignoré.

Priorité : 🔴 à corriger absolument · 🟠 à corriger si possible · 🟢 amélioration facultative

Consignes de votre manager (rappel, à respecter partout) :
1. Écrire « contribution », jamais « intervenu sans résoudre / sans fermer ».
2. Ne pas écrire « par moi / mes » à chaque fois : on sait que ce sont vos tickets.
3. Toujours donner le **volume total** à côté de votre chiffre (370 sur 1 246, pas 370 seul).
4. Moins de données inutiles, mais ne pas oublier les plus importantes.
5. Projets en format **STAR** (Situation, Tâche, Action, Résultat), avec le gain chiffré. Mettre en avant **votre** part sans vous approprier le travail des autres.

---

## 1. Erreurs et incohérences chiffrées

| # | Où | Problème | Correction proposée | Prio |
|---|---|---|---|---|
| 1 | Tableau 10 (4.6), ligne Résultat | « environ 200 colis **préservés** au lieu de près de 670 » : le tableau 11 dit « ≈ 200 colis **non traités** ». Une perte de 200 colis n'est pas 200 colis préservés. | « Perte limitée à environ 200 colis, au lieu de près de 670 sur un poste complet. » | 🔴 |
| 2 | 4.6, tableau 11 et note de clôture | Le calcul suppose **12 stations touchées** (≈ 200 colis, 670 sur 7 h), mais la note de clôture dit que **seules les stations paires** étaient touchées (6 stations, ≈ 100 colis, 335 sur 7 h). Vous donnez le grand chiffre en résultat et le petit en fin de paragraphe. | Choisissez **un** scénario comme chiffre principal (le plus fidèle à la note de clôture : 6 stations, ≈ 100 colis) et présentez l'autre comme borne haute. Alignez le Résultat, le texte et le tableau. | 🔴 |
| 3 | 4.6, hypothèses du tableau 11 | « 5 s par sortie de scotch », « 4 articles scotchés en moyenne », « 8 articles par tote » sont des **hypothèses**, présentées comme des mesures. | Écrire « estimation basée sur : … » au-dessus du tableau et arrondir (« de l'ordre de 100 à 200 colis »). Idéalement citer la source de la valeur 5 s. | 🟠 |
| 4 | Tableau 1 (page 2), colonne INCIDENTS : « 370 résolus / **résolutions effectives** » | Le tableau 5 montre que seules **356** résolutions sont « effectives » (370 = 356 + 7 doublons + 7 transferts ITS Helpdesk). Les deux tableaux se contredisent. | Remplacer par « 370 résolus » (sans « résolutions effectives »), ou mettre 356 si vous voulez parler de résolutions réelles. | 🔴 |
| 5 | Tableau 1, colonne PRJTASK : « — / tâches du chef de projet / projet scanners » | Ligne peu lisible, et « 29,7 % / 8,6 % / — » donne un tableau déséquilibré. | « 3 contributions sur 293 PRJTASK BVA1 (projet scanners) ». | 🟢 |
| 6 | 3.1 : « 76,2 % du temps » (578,3 h sur 759,1 h) | 578,3 h = tickets (481,6 h) + KTLO (96,7 h) et **exclut** les 20,5 h de PRJTASK, alors que le tableau 3 les compte dans les 502,1 h de tickets. Avec elles : 598,8 h = **78,9 %**. | Choisir une définition, l'écrire clairement (« tickets, projets et KTLO ») et aligner le texte, la figure 1 et le tableau 2. | 🔴 |
| 7 | 3.1 : « médiane de 7,2 h par jour » | 759,1 h / 105 jours = 7,23 h : c'est une **moyenne**. Une médiane serait un autre chiffre. | Vérifier dans l'export. Écrire « moyenne » si c'est le cas. | 🟠 |
| 8 | 3.1 / tableau 2 : 759,1 h « saisies » | Cela inclut 30,2 h d'absences (OOTO) : ce ne sont pas des heures travaillées. | Préciser « dont 30,2 h d'absences » ou calculer sur les heures travaillées (728,9 h). | 🟠 |
| 9 | 6.1 : « leur part passe de 29,6 % à 15,5 % » | 29,6 % = période **avant** (2 semaines), que vous jugez vous-même « trop courte pour une comparaison fiable ». Incohérent. De plus, 2,6 / 16,9 = 15,4 %. | Comparer « pendant → après » : 3,4 / 17,6 = 19,3 % → 2,6 / 16,9 = 15,4 %. Ou supprimer la phrase. | 🔴 |
| 10 | 6.1, tableau 20 : zones « autres » | Les incidents « câble » des **autres zones** baissent déjà de 10,5 à 6,2 par semaine (−41 %) entre « avant » et « pendant ». Le groupe témoin n'est pas stable : cela affaiblit la conclusion « −23 % contre −3 % ». | Le dire dans la phrase d'analyse et rester sur « associé à », pas « prouve ». | 🟠 |
| 11 | 6.2 : « 35 % des incidents restants se règlent par nettoyage, calibrage ou réglage de tête » vs 4.5 : « un tiers (59 sur 181) » | Deux chiffres différents (35 % et 33 %) selon la base (zones maintenues vs tous mes incidents imprimante). De plus 59 + 26 + 16 = 101 > 181 × 35 % : il y a des recouvrements. | Préciser la base de chaque pourcentage et dédupliquer (un incident compté une seule fois). | 🟠 |
| 12 | 6.4, tableau 22 : réouverture 1,6 % vs 2,2 % | 6 réouvertures sur 370 : la différence est trop faible pour dire « moins de réouvertures que le reste de l'équipe ». | « Taux de réouverture faible (1,6 %), comparable à l'équipe (2,2 %). » | 🟠 |
| 13 | Tableau 22, ligne « INC – ma part : 29,7 % / 100 % » | La colonne équipe affiche « 100 % », ce qui n'apporte rien. | Supprimer la ligne (le 29,7 % est déjà dans la ligne précédente avec 1 246). | 🟢 |
| 14 | Tableau 21 / 5.7 : alertes « Infrastructure Heat » | « 4 alertes après le cleaning, aucune avant ni en décembre » est présenté comme un résultat positif. Or une alerte chaleur est un **problème** : elle peut aussi montrer que les capteurs fonctionnent. L'interprétation est ambiguë. | Écrire : « les capteurs installés ont permis de détecter 4 alertes (11–28/11) ». Confirmer d'abord que les alertes viennent bien des capteurs posés. | 🔴 |
| 15 | Tableau 21 : « aucune récidive en **131 jours** » | Ce chiffre s'arrête au 28/12. Au 31/12 : 134 jours. De plus, « pas de récidive » n'est pas une preuve d'efficacité de l'action. | Recalculer, et écrire « aucune récidive constatée depuis ». | 🟠 |
| 16 | Tableau 21, SoC : « aucun incident Thin Client aux quais après (2 en septembre) » | Vous reconnaissez « volume trop faible pour conclure » : alors ne le mettez pas en résultat du projet 5.6. | Supprimer de 5.6, garder le constat prudent ici. | 🟠 |
| 17 | 5.4, Résultat : « délai médian ramené de 5,6 h à 4,3 h » | Présente une baisse octobre → novembre comme un effet de la préparation Q4. Rien ne le prouve. | « Délai médian de 5,6 h en octobre et de 4,3 h en novembre. » | 🟠 |
| 18 | 4.2 : « Le lundi concentre 113 résolutions, contre 56 à 70 les autres jours » | Le lundi absorbe l'arrivée du week-end : c'est le même phénomène que le délai de 37,6 h. Il n'est pas expliqué. | Ajouter « (incidents du week-end traités le lundi) ». | 🟢 |
| 19 | 4.3 : « Réseau et logiciels : peu nombreux à mon niveau, escaladés » | Le tableau 7 montre 8 logiciels sur 10 **résolus** par vous, donc pas escaladés. | Séparer : « Réseau : escaladé ; logiciels : résolus (8 sur 10) ». | 🟢 |
| 20 | Totaux « 436 » (tableau 7) vs « 437 » (tableau 5) | La différence (1 incident d'un autre groupe) n'est expliquée qu'en note de bas de tableau. | Ajouter une phrase en 4.2 : « 437 incidents traités, dont 436 sur BVA1 ». | 🟢 |
| 21 | 5.9 : « au moins 188 h (24,8 %) » | Calculé sans les heures de XLI4 (absentes). Avec le temps de XLI4, le total change. | Compléter les heures de XLI4, puis recalculer le total et le 24,8 %. | 🟠 |
| 22 | Conclusion : « 1er sur 10 » | Un classement entre collègues peut être perçu comme de l'auto-promotion. | Écrire « 1er contributeur sur l'équipe » dans le tableau de comparaison seulement, et enlever de la conclusion. | 🟢 |

---

## 2. Dates (la mission va jusqu'au 31/12/2026)

- 🔴 Couverture, 1.1, tableau 1 (périmètre), conclusion : « 3 août → 31 décembre 2026 ».
- 🔴 Réexporter ServiceNow au 31/12 et recalculer **tout** ce qui dépend de la date (370, 1 246, 1 336, 30, 349, 759,1 h, heures de décembre, délais, parts mensuelles, durée « avant / pendant / après » du 6.1 : « après » = 6,9 semaines au 28/12).
- 🔴 Dates dans les titres : tableaux 2, 6, 22, 6 (base), annexe (« 28/12 »), cover (« Données arrêtées au 28/12 »).
- 🔴 **Les images contiennent des dates** (figure 1 : « 03/08 – 28/12/2026 », et probablement les figures 2, 3, 8, 9, 10) : à régénérer.
- 🟠 Si vous ne pouvez pas réexporter, écrivez « période du 03/08 au 31/12/2026, données arrêtées au 28/12/2026 » partout, de façon cohérente.
- 🟠 Sommaire : numéros de page saisis à la main : à refaire à la fin (ou le transformer en table des matières automatique).

---

## 3. Placeholders « (à compléter) » encore dans le texte

| Où | À remplir |
|---|---|
| 1.2 | Objectifs fixés à l'arrivée (ou supprimer la ligne) |
| Tableau 12 (vue d'ensemble) | Heures de XLI4 |
| 5.1 Scanners | Modèle actuel et nouveau, nombre de scanners, stations par zone, temps prévu, difficulté (firmware), solution testée, temps de provisioning avant/après, temps réel vs prévu, temps gagné |
| 5.2 Recâblage | Répartition des 72 stations, nombre de TC640 → TC655, temps prévu, optimisation des gestes/planning |
| 5.3 XLI4 | Date d'ouverture, quantités traitées, tâches réalisées, livré dans les délais, temps de déploiement |
| 5.4 Q4 | Stock de spare, planning défini avec les opérations |
| 5.5 Kindle | Usage de Remote Admin, temps par tablette, retour du CSE |
| 5.6 SoC | **Contexte entièrement vide**, nombre de postes |
| 5.7 Capteurs | Nombre de capteurs, votre rôle exact, alertes issues des capteurs ? |
| Tableau 21 | Confirmer que les alertes viennent des capteurs installés |

---

## 4. Format STAR : comment réécrire chaque projet (partie 5)

Remplacez « 1. Contexte / 2. Objectif / 3. Mes actions / ✔ Résultat » par **Situation / Tâche / Action / Résultat**.

- **Situation** : le problème avec un chiffre (volume, stations concernées, date limite, risque pour les flux).
- **Tâche** : l'objectif mesurable et la contrainte (« en 20 h au lieu de 35 h prévues », « sans arrêter la production »).
- **Action** : **ce que vous avez décidé et fait** (2 à 4 phrases). Citez les décisions (test de plusieurs méthodes, regroupement des stations, planification), pas toute la liste des tâches. Quand c'est un travail d'équipe : « avec X, j'ai pris en charge… ».
- **Résultat** : prévu vs réalisé, gain en heures ou en incidents, et **ce qui aurait pris plus de temps sans cette action**. Une seule phrase de synthèse.

Modèle (remplacez les crochets par vos vraies données, ne gardez que ce que vous pouvez prouver) :

> **Situation** : Dans le cadre du lifecycle, [N] scanners [ancien modèle] devaient être remplacés par [nouveau modèle] sur [N] stations ([répartition par zone]) ; l'ancien modèle arrivait en fin de garantie.
> **Tâche** : Remplacer l'ensemble sans perturber les flux, avec [X] min prévues par station et [Y] h au total.
> **Action** : Constat d'un firmware non conforme à la livraison, avec un provisioning de [X] min par scanner, un par un. J'ai testé [solutions proposées par l'équipe] et retenu [laquelle], ce qui permet de provisionner [N] scanners à la fois. J'ai planifié les interventions avec [qui] par créneaux.
> **Résultat** : [N] scanners remplacés en [X] h au lieu de [Y] h prévues, soit [Z] minutes gagnées sur le provisioning, sans arrêt de flux.

Points précis :
- 🔴 5.2 : « 1,4 h par station » : comparez à un temps prévu pour en faire un vrai résultat.
- 🔴 5.6 : écrire le contexte (pourquoi la migration), sinon supprimer la section.
- 🟠 5.5 : 22,9 h pour 20 tablettes = 1,15 h/tablette : donner le gain obtenu avec la configuration type.
- 🟠 5.8 « Autres demandes » : mélange 5 sujets en une phrase. Garder seulement ce qui est important (ou mettre en annexe), avec le total de 27,1 h.
- 🟠 Le projet « Réouverture de XLI4 » est présenté sans ticket dédié : dire explicitement que les heures sont un minimum et d'où viennent les chiffres.

---

## 5. Formulations à corriger (consignes manager)

| Où | Avant | Après |
|---|---|---|
| Tableau 1, 5, partout | « intervenu sans résoudre/fermer » (si encore présent) | « contributions » |
| Figure 10 | « Ma part des incidents BVA1 résolus… » | « Part des incidents BVA1 résolus par l'équipe… » |
| Figure 6 | « de mes 181 incidents imprimante » | « des 181 incidents imprimante résolus » |
| Tableau 7 | « calculé sur mes résolutions » | « calculé sur les incidents résolus » |
| Tableau 6 | « Ma part des INC BVA1 de l'équipe » | « Part des INC BVA1 résolus de l'équipe » |
| Tableau 22 | « INC – ma part » | supprimer (voir #13) |
| 4.2 | « mes 370 résolutions en représentent 29,7 % » | « 370 résolutions, soit 29,7 % des 1 246 résolus » |
| 6.4, 7 | « mon rôle », « à mon niveau », « j'ai résolu » à chaque ligne | Passer en phrases neutres, garder le « je » pour les décisions importantes |
| Conclusion | « ces actions ont un effet mesurable » | « sont associées à une baisse de… » |
| Conclusion | « l'entretien préventif paie » | « semble porter ses fruits » |
| Titres de figures | titres descriptifs | titres qui disent la conclusion (« Les imprimantes représentent 46 % des incidents ») |
| 4.4 / sommaire | « Méthodologie de diagnostic » vs tableau 8 « Méthode de diagnostic » | Harmoniser |

À toujours préciser : le volume total à côté de chaque pourcentage personnel.

---

## 6. Trop de données : à alléger (consigne manager)

Aujourd'hui : 26 tableaux et 10 figures pour ~18 pages. Proposition :

**Garder dans le corps du rapport**
- Bilan chiffré (tableau 1), répartition du temps (figure 1).
- Incidents : volume, délai médian, familles (figure 4), un incident représentatif (STAR).
- Les 7 projets en STAR + la frise chronologique.
- Avant / après du recâblage et de la maintenance ZT (figures 8 et 9).
- Comparaison équipe, bilan, 3 axes + priorisation, conclusion.

**Déplacer en annexe ou supprimer**
- Tableau 4 (cycle de traitement) : un logigramme court suffit.
- Tableau 8 (méthode en 8 étapes) : résumer en 3 lignes.
- Tableau 11 (calcul d'impact) et figure 7 : mettre en annexe, garder une phrase dans 4.6.
- Tableau 9 + figure 5 (zones) : garder une seule des deux.
- Détail des postes (« 103 PCNS (9), 101 PCNS (7)… ») : garder les 2 ou 3 principaux.
- Délai par créneau, jours de la semaine, priorités : garder le seul message utile (2,0 h pendant votre présence vs 6,9 h hors plage vs 37,6 h le week-end).
- Tableaux 24, 25 (annexe) : OK en annexe.

Règles : une phrase de lecture sous chaque tableau/figure, un message par figure, arrondir les pourcentages à l'entier quand c'est possible.

---

## 7. Ce qui manque dans le rapport

- 🔴 **Résumé exécutif** d'une page (avant le sommaire détaillé ou juste après) : 5 à 6 chiffres clés + 3 messages + 3 recommandations.
- 🔴 **Prévu vs réalisé** : vous n'avez pas montré les objectifs (1.2) ni de comparaison au plan sur les projets.
- 🟠 **Difficultés rencontrées et enseignements** (3 ou 4 lignes par difficulté, ce que vous referiez autrement). Le rapport est très positif : un lecteur critique le trouvera peu crédible. La ligne « Limites » en partie 7 est trop courte.
- 🟠 **Passation** : ce qui est en cours, les documents et procédures laissés, les pièges à connaître pour la personne qui reprend.
- 🟠 **Glossaire** : INC, SCTASK, RITM, PRJTASK, KTLO, SIMt, IDF, MDF, TC, COW, PCNS, SNS, OOTO, RAD, SPOO, P2R, P4/P5, CSE, SoC, MC33, ZD621, ZT. Beaucoup ne sont jamais définis.
- 🟢 **Compétences acquises** (5 à 6 lignes) et un mot pour l'équipe.
- 🟢 **Axes d'amélioration** : ajouter un responsable proposé et une échéance pour chacun. Pour l'axe 2, quantifier l'impact (« 117 incidents hors plage × écart de délai de 6,9 h vs 2,0 h ») en précisant que c'est une hypothèse, car « Impact Élevé » n'est pas démontré.

---

## 8. Schéma à ajouter : frise chronologique (août → décembre)

À mettre au début de la partie 5, à la place du tableau 12, avec les données suivantes (d'après votre rapport) :

| Élément | Dates | Heures |
|---|---|---|
| Intégration | août | — |
| Pleine charge (pic Q4) | septembre → novembre | — |
| Consolidation | décembre | — |
| Scanners (lifecycle) | 04/08 → 21/08 | 20,5 h |
| Recâblage des stations Packs | 17/08 → 10/11 | 104,1 h |
| Maintenance préventive ZT | 13/08 → 25/09 | 23,9 h |
| Kindle Fire HD 8 | 09/09 → 01/10 | 22,9 h |
| Réouverture XLI4 | octobre → novembre (dates à préciser) | à compléter |
| Migration SoC phase 2 | 04/11 → 05/11 | 2,2 h |
| Capteurs / cleaning IDF | 04/11 → 10/11 | 5,4 h |
| Jalon : incident Pack Single 2 | 19/08 | 2,1 h |

Un diagramme de Gantt simple (Excel ou PowerPoint) suffit. Renumérotez ensuite les tableaux et figures (les légendes sont du texte, pas des champs automatiques).

---

## 9. Confidentialité et ton (à vérifier avant diffusion)

- 🟠 « Arthur Dorlodot » (5.7) : nommer une personne est-il acceptable ? Sinon « la personne pilote ».
- 🟠 4.5 : « Une même lead a déclaré 99 incidents (22,7 %) » : peut être lu comme une mise en cause. Reformuler en « une zone/une équipe » ou supprimer.
- 🟠 Cadences en colis/h, numéros de tickets, détails réseau : vérifier la classification du document.
- 🟢 Classement « 1er sur 10 », « 5e sur 10 » : à présenter comme indicateur de contribution, pas comme palmarès.

---

## 10. Checklist finale avant envoi

- [ ] Plus aucun « (à compléter) »
- [ ] Dates cohérentes partout (texte, titres, images) et chiffres actualisés au 31/12
- [ ] Chaque pourcentage personnel est accompagné du volume total
- [ ] Les corrections 1 à 22 du chapitre 1 sont faites
- [ ] Chaque projet est en STAR avec un gain chiffré
- [ ] Résumé exécutif, difficultés, passation, glossaire ajoutés
- [ ] Tableaux et figures renumérotés, sommaire mis à jour
- [ ] Relecture croisée de tous les nombres (heures, pourcentages, comptes)
- [ ] Noms, confidentialité et ton relus
