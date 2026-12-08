# PARTIE 0 - À lire d'abord

## Sommaire

- [0.1 Mode d'emploi](#01-mode-demploi)
- [0.2 Déroulé probable (non confirmé)](#02-déroulé-probable-non-confirmé)
- [0.4 Les 10 règles d'or](#04-les-10-règles-dor)
- [0.5 Méthode de réponse technique](#05-méthode-de-réponse-technique-à-appliquer-partout)
- [0.6 Méthode universelle de dépannage](#06-méthode-universelle-de-dépannage-ta-réponse-passepartout)

## 0.1 Mode d'emploi

- Chaque question a une **réponse modèle** (en citation) formulée comme tu pourrais la dire à l'oral : **30 à 90 secondes**. Ne l'apprends pas par cœur : comprends la logique, puis reformule avec tes mots.
- **Priorité** : ⭐⭐⭐ = à maîtriser absolument · ⭐⭐ = probable · ⭐ = bonus si tu as le temps. (C'est mon estimation à partir de l'offre et des témoignages trouvés, pas une statistique officielle.)
- 🧩 **[À COMPLÉTER]** = un chiffre ou un détail personnel que je ne connais pas : mets le vrai ou supprime la phrase. **N'invente jamais** : les interviewers Amazon creusent chaque réponse (« Dive Deep »).
- ⚠️ = piège ou point d'honnêteté.
- Les réponses sont à la **première personne (« je »)** : Amazon veut savoir ce que *toi* tu as fait.

## 0.2 Déroulé probable (non confirmé)

| Étape | Ce qui est souvent rapporté | Ce que ça veut dire pour toi |
|---|---|---|
| 1ʳᵉ Entretien téléphonique 45 à 60 minutes | Présentation, **2 à 8 questions Leadership Principles (méthode STAR)**, questions techniques (réseau, Windows, dépannage) | Prépare des histoires + les bases réseau / OS |
| 2ᵉ Entretien visio (manager IT et/ou ingénieur) | Présentation, **2 à 8 questions Leadership Principles (méthode STAR)**, questions techniques (réseau, Windows, dépannage) | Prépare des histoires + les bases réseau / OS |
| Éventuel 3ᵉ entretien / panel | Surtout comportemental (« raconte-moi une fois où… »), parfois mix Windows / Linux / réseau | Évite de raconter deux fois la même histoire |
| Décision | Débrief collectif des interviewers | Sois cohérent d'un entretien à l'autre |

Témoignages US (poste *IT Support Engineer I*) : 1ʳᵉ interview très orientée **réseau (DNS, DHCP, OSI, ports TCP/UDP)** + 2–3 questions LP ; interview finale = **mix Windows / Linux / réseau** (VLAN, STP, OSPF, AD) avec relances après chaque réponse, puis questions « Tell me about a time when… ». Ton poste (technicien terrain en centre de distribution) est plus **opérationnel** : matériel, dépannage, tickets, parc, maintenance préventive.

👉 **Demande au recruteur le format exact** (durée, nombre d'interviewers, partie technique oui/non, langue). C'est normal de le demander.

## 0.4 Les 10 règles d'or

1. **« Je », pas « nous »** : cite l'équipe pour le contexte, mais détaille **tes** actions. « J'ai participé » ≠ « j'ai fait » : sois exact sur ta part.
2. **STAR + Leçon** : Situation (1 phrase) → Tâche (1 phrase) → **Action (70 % du temps)** → Résultat **chiffré** → Ce que j'ai appris. 2 minutes maximum par histoire.
3. **Pense à voix haute** en technique : l'interviewer évalue ta **méthode** autant que la réponse finale.
4. **Ne devine pas.** Si tu ne sais pas : « Je n'ai pas pratiqué X en détail, mais voici ce que je sais… et voici comment je le vérifierais. » C'est mieux qu'une réponse fausse dite avec aplomb.
5. **Clarifie avant de répondre** à un scénario : impact ? combien d'utilisateurs ? depuis quand ? urgence ?
6. **Sécurité d'abord, client ensuite, technique après** (santé et sécurité est la 1ʳᵉ responsabilité de l'offre).
7. **Chiffre tes résultats** (nombre, %, délai) - mais uniquement des chiffres que tu peux justifier.
8. **Calibre ton auto-évaluation** : si tu te donnes 8/10 en Windows ou réseau, on te le fera prouver. 6/10 assumé + exemples vaut mieux que 9/10 qui s'effondre.
9. **Reste calme et confiant** : plusieurs candidats rapportent des refus plus liés au manque d'assurance qu'au niveau technique.
10. **Pose des questions** à la fin (Partie 7) : ça montre ton intérêt et ta compréhension du poste.

**Les Leadership Principles les plus utiles pour ce poste** : Customer Obsession · Ownership · Dive Deep · Bias for Action · Earn Trust

## 0.5 Méthode de réponse technique (à appliquer partout)

> **D → E → V → O** :
> **D**éfinis en une phrase → **E**xplique le fonctionnement en 3–4 étapes → **V**ois un exemple concret (idéalement vécu sur le site) → **O**util / commande pour vérifier.

Exemple (DHCP) : *« DHCP attribue automatiquement la configuration IP (D). Le client envoie un Discover, le serveur propose une adresse, le client la demande, le serveur confirme (E). Sur le site, un scanner/poste qui n'a pas d'IP ou qui est en 169.254.x.x me fait penser à un problème de bail DHCP (V). Je vérifie avec `ipconfig /all` puis `ipconfig /renew` (O). »*

## 0.6 Méthode universelle de dépannage (ta « réponse passe-partout »)

À utiliser dès qu'on te dit « un utilisateur appelle, X ne marche pas… » :

1. **Qualifier** : quoi exactement (message d'erreur), qui, où, depuis quand, qu'est-ce qui a changé, **combien de personnes/stations touchées**, impact sur la production.
2. **Sécurité & priorité** : risque (électrique, câble au sol, chute) ? Priorité = **impact × urgence**.
3. **Observer** : alimentation, câbles, voyants, messages à l'écran.
4. **Isoler** : une cause à la fois - matériel / réseau / système / application / compte. Comparer avec un équipement qui marche (« swap test »).
5. **Corriger ou contourner** : solution définitive, ou **workaround** pour relancer la production (ex. équipement de remplacement), avec les droits et procédures autorisés.
6. **Vérifier avec l'utilisateur** (test réel) avant de clôturer.
7. **Documenter** (ticket : cause, action, durée) et **prévenir la récidive** (analyse de cause racine, maintenance préventive, procédure/KB). **Escalader** au bon niveau, avec toutes les infos, si je suis bloqué ou hors périmètre.

> 💡 Escalader n'est **pas** un échec : c'est une compétence, à condition de transmettre un dossier complet.
