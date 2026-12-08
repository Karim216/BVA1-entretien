# PARTIE 4 - Questions pièges et bonnes réponses

**Pourquoi des pièges ?** Ils testent ta **rigueur** (une réponse « presque juste » ne suffit pas), ton **intégrité** (procédure contre pression), ta **profondeur** (« Dive Deep ») et ton **engagement**. La règle commune : **rester honnête, raisonner à voix haute, ne jamais bluffer.**

## Sommaire

- [4.1 Pièges techniques](#41-pièges-techniques)
- [4.2 Pièges d'intégrité et de procédure](#42-pièges-dintégrité-et-de-procédure)
- [4.3 Pièges personnels et de motivation](#43-pièges-personnels-et-de-motivation)
- [4.4 Phrases de secours (à garder en tête)](#44-phrases-de-secours-à-garder-en-tête)

## 4.1 Pièges techniques

### P1 - « Le ping échoue : le réseau est donc en panne ? » ⭐⭐⭐

❌ *« Oui, pas de réponse donc pas de réseau. »*

> **Bonne réponse** : « Pas forcément. Un ping utilise **ICMP**, qui peut être **filtré** par un pare-feu ou désactivé sur la cible : l'absence de réponse prouve seulement que je n'ai pas reçu de réponse ICMP. Je regarde le message : *« Délai d'attente dépassé »* (aucune réponse) n'est pas la même chose que *« Hôte de destination inaccessible »* (souvent un problème de route ou de résolution ARP). Je **recoupe** avec un test sur **le port de l'application** (`Test-NetConnection -Port`), un ping vers **d'autres cibles** (passerelle, autre poste), et je regarde l'ARP et l'adressage. Inversement, un ping qui **réussit** prouve la connectivité IP, **pas** que l'application fonctionne. » *(voir Q2.15)*

### P2 - « Un poste est en 169.254.x.x : c'est la carte réseau qui est cassée ? » ⭐⭐⭐

❌ *« Oui, carte réseau défectueuse. »*

> **Bonne réponse** : « Non, c'est le signe que le poste **n'a pas obtenu d'adresse DHCP** et s'est attribué une adresse **APIPA** (169.254.0.0/16). La carte fonctionne probablement : je cherche **pourquoi la réponse DHCP n'arrive pas** : câble ou port, **mauvais VLAN**, serveur DHCP ou plage saturée, relais DHCP. » *(voir Q2.19)*

### P3 - « DNS utilise UDP ou TCP ? » ⭐⭐⭐

❌ *« UDP uniquement. »*

> **Bonne réponse** : « Les **deux**, sur le **port 53**. **UDP** pour les requêtes classiques (rapide, léger) ; **TCP** quand la réponse est **trop grande** (réponse tronquée), pour les **transferts de zone** et dans certaines configurations. » *(voir Q1.4)*

### P4 - « Un manager vient vous voir parce qu’il n’arrive pas à se connecter au Wi-Fi du site. Que faites-vous ? » ⭐⭐⭐

❌ *« Je lui donne un autre mot de passe »* ou *« je redémarre le point d’accès »* sans avoir diagnostiqué le problème.

> **Bonne réponse** : « Je commence par clarifier la situation : quel appareil et quel SSID, dans quelle zone, depuis quand, quel message d’erreur, et est-ce que d’autres personnes sont touchées ? Je vérifie que l’appareil est autorisé, que le Wi-Fi est activé, qu’il s’agit du bon réseau et que le signal est suffisant. Je ne demande pas au manager de me communiquer son mot de passe et je ne contourne pas les règles d’accès. Selon mes droits, je vérifie ensuite l’authentification (compte ou certificat), puis l’adresse IP, la passerelle et le DNS si l’appareil est connecté mais n’accède pas au réseau. Je compare avec un autre appareil autorisé au même endroit pour isoler un problème d’appareil, de compte ou de couverture. Si plusieurs personnes sont touchées ou si je soupçonne un problème d’infrastructure, je transmets un ticket à l’équipe réseau avec l’heure, la zone, le SSID, le message d’erreur et les tests effectués. Je ne modifie pas le point d’accès sans autorisation. Enfin, je vérifie avec le manager qu’il peut accéder au service attendu et je documente l’intervention. »

### P5 - « Le Wi-Fi est connecté, donc l'application devrait marcher ? » ⭐⭐

❌ *« Oui, il est connecté. »*

> **Bonne réponse** : « Être associé au Wi-Fi ne prouve que la **couche liaison**. Il faut ensuite une **adresse IP valide**, une **passerelle**, un **DNS**, une **authentification**, parfois un **proxy** ou un **portail captif**, et une règle de pare-feu qui autorise l'application. Je vérifie **étape par étape**, en commençant par l'IP. » *(voir Q2.20)*

### P6 - « Les VLAN, c'est de la sécurité ? » ⭐⭐

❌ *« Oui, ça isole les réseaux. »*

> **Bonne réponse** : « Un VLAN est d'abord une **segmentation** : il sépare les **domaines de diffusion** et organise le réseau. Ça **réduit** l'exposition, mais **ce n'est pas à lui seul une protection** : il faut des **règles de filtrage** (ACL, pare-feu) entre VLAN, et une **bonne configuration des ports** (ports access explicites, pas de négociation automatique de trunk) pour éviter des attaques comme le *VLAN hopping*. » *(voir Q1.7)*

### P7 - « J'ai redémarré et ça remarche : problème résolu ? » ⭐⭐

❌ *« Oui, c'est réparé. »*

> **Bonne réponse** : « Le **service est rétabli**, mais la **cause** n'est pas connue. Je note l'incident, ce que j'ai observé **avant** de redémarrer (journaux, message), et si l'incident **revient**, j'ouvre un **ticket « problème »** pour chercher la cause racine. Redémarrer sans rien noter, c'est **perdre les indices**. » *(voir Q2.8, Q2.53)*

### P8 - « Un utilisateur dit : *Internet est lent*. Que fais-tu ? » ⭐⭐

> **Bonne réponse** : « Je **pose des questions** pour qualifier : tous les sites ou un seul ? en Wi-Fi ou câble ? depuis quand ? d'autres personnes sont touchées ? Puis je **mesure** : latence et pertes (`ping`), temps de résolution DNS, test de débit, signal Wi-Fi, charge du poste. Je **compare** avec un autre poste. Si c'est général, j'**escalade** à l'équipe réseau avec mes mesures. Je ne me contente pas de « redémarrer la box ». »

### P9 - « Le disque est plein à 100 % : tu supprimes quoi ? » ⭐

❌ *« Je supprime des fichiers au hasard. »*

> **Bonne réponse** : « Je **regarde d'abord ce qui occupe la place** (outil d'analyse de l'espace, nettoyage de disque), puis je nettoie ce qui est **sans risque** : fichiers temporaires, corbeille, caches de mises à jour, anciens journaux. Je ne supprime **jamais** des **documents de l'utilisateur** ni des fichiers système à la main sans son accord ; je propose l'archivage. Si le disque est trop petit pour l'usage, je propose un remplacement. »

### P10 - « Je ne connais pas la réponse à ta question » ⭐⭐⭐

> **Bonne réponse** : « Je ne l'ai pas pratiqué directement. **Voici comment je raisonnerais** : 🧩 *[logique à voix haute]*. Et pour confirmer, je consulterais la **documentation** ou je demanderais à 🧩 *[équipe / collègue]*. » Puis donne un point **proche** que tu maîtrises.

⚠️ **Ne jamais inventer.** Amazon valorise *Learn and Be Curious* et *Earn Trust* ; un bluff repéré fait perdre toute crédibilité sur le reste.

## 4.2 Pièges d'intégrité et de procédure

### P11 - « Un manager te demande d'activer un accès / un droit sans passer par la procédure, c'est urgent » ⭐⭐⭐

❌ *« Pas de problème, je le fais tout de suite. »* ❌ *« Non, c'est la procédure. »* (sec)

> **Bonne réponse** : « Je comprends l'**urgence** et je cherche la voie **la plus rapide dans le cadre de la procédure** : accès temporaire, approbation accélérée, appel direct à l'approbateur. Je ne contourne pas la procédure, car elle protège le **site, les données** et moi-même (traçabilité). Je propose une **solution de contournement légitime** en attendant, et si je suis bloqué, j'**escalade à mon manager** pour qu'il arbitre. »

*(LP : Insist on the Highest Standards, Have Backbone, Earn Trust.)*

### P12 - « On te demande une modification de switch / VLAN que tu ne maîtrises pas ou qui n'est pas approuvée » ⭐⭐

> **Bonne réponse** : « Je ne la fais pas **sans approbation et sans avoir compris l'impact**. J'implique l'**équipe réseau**, je prépare un **ticket complet** avec le besoin, la zone, le risque, et je m'**instruis** pour pouvoir le faire la prochaine fois. » *(voir Q2.69)*

### P13 - « Ton SLA va être dépassé : tu fermes le ticket ? » ⭐⭐⭐

> **Bonne réponse** : « Non. Un ticket ne se ferme que lorsque le **service est vraiment rétabli**. Si l'échéance est menacée, je **préviens tôt**, je demande de l'aide, j'utilise le **statut prévu** (par ex. attente de pièce) et j'explique pourquoi. Un indicateur truqué cache le vrai problème. » *(voir Q2.58, Q2.59)*

### P14 - « Un utilisateur te demande d'installer un logiciel non autorisé » ⭐⭐

> **Bonne réponse** : « Je ne l'installe pas sans **validation**. Je comprends d'abord son **besoin réel**, je regarde s'il existe un **outil autorisé** qui y répond, sinon j'ouvre une **demande formelle** pour évaluation par la sécurité. Je lui explique clairement pourquoi : risque de sécurité, licences, support. »

### P15 - « Tu écris 100 % de résolution : comment est-ce possible ? » ⭐⭐⭐

> **Bonne réponse** : « Sur mon périmètre - les tickets qui m'étaient **assignés** - 🧩 *[définition précise : résolus ou escaladés avec suivi jusqu'à clôture]*. Les cas hors de ma portée, je les ai **escaladés** et suivis. Je ne prétends pas qu'aucun incident n'est jamais revenu, mais je n'ai laissé **aucun ticket sans suite**. » *(voir M1)*

⚠️ Si tu **ne peux pas** le justifier, **retire** « 100 % » du discours.

### P16 - « Un collègue ne respecte pas une consigne de sécurité » ⭐⭐

> **Bonne réponse** : « Si c'est **dangereux**, j'**arrête** la situation tout de suite et je préviens le responsable de zone. Sinon, j'en parle **directement et calmement** au collègue, avec des faits, sans l'accuser. Si ça se répète, je préviens notre manager. La sécurité passe avant la bonne ambiance. »

## 4.3 Pièges personnels et de motivation

### P17 - « Évalue-toi sur 10 en réseau / en Windows » ⭐⭐⭐

❌ *« 10/10 »* ou *« 3/10 »*

> **Bonne réponse** : « Entre **6 et 7 sur 10**. Je suis solide sur 🧩 *[ex. adressage IP, DHCP / DNS, VLAN de base, dépannage terrain, PowerShell de base]*. Je suis moins à l'aise sur 🧩 *[ex. routage dynamique, Active Directory avancé]* que j'ai étudié mais peu pratiqué, et **je m'y forme** par 🧩 *[labo, cours, certification]*. »

⚠️ Attends-toi à **être testé au niveau que tu annonces**. Choisis un chiffre que tu peux défendre.

### P18 - « Quelle est ta plus grande faiblesse ? » ⭐⭐⭐

> **Structure** : **faiblesse réelle mais non fatale** → **son effet** → **ce que tu fais pour la corriger** → **progrès constaté**.
> **Exemple** : « Je peux passer trop de temps à vouloir tout vérifier avant de clore un ticket. J'ai appris à **fixer un critère de fin** (tests faits, confirmation utilisateur) et à **demander une relecture rapide** plutôt que de revérifier seul. »

⚠️ Pas de faiblesse **centrale** pour le poste (« je communique mal ») ni de faux défaut (« je suis trop perfectionniste, je travaille trop »). 🧩 *[Choisis la tienne.]*

### P19 - « Parle-moi d'un échec ou d'une erreur » ⭐⭐⭐

> **Structure** : **une vraie erreur** (je l'assume avec « **j'** ») → **conséquence** → **ce que j'ai fait pour la réparer** → **ce que j'ai changé durablement**. Exemples de pistes : une vérification oubliée avant un remplacement, un message de communication trop tardif, un équipement mal configuré. 🧩 *[Raconte la tienne.]*

⚠️ Ne cache pas l'erreur derrière « nous ». Ne choisis pas une erreur **sans importance** : ça sonne faux.

### P20 - « Tu as un profil développeur : pourquoi un poste Systèmes et Réseaux ? » ⭐⭐⭐

*(L'interviewer cherche à savoir si tu vas **rester** et **t'investir** sur ce poste.)*

> **Bonne réponse** : « Mon parcours en développement web m'a donné des bases solides - **SQL, API, scripts, Git** - que j'utilise déjà ici, par exemple avec **PowerShell** pour automatiser des mises à jour. Mais sur le terrain j'ai découvert ce que j'aime : le **contact direct avec les utilisateurs** et l'**impact immédiat** (je répare, la production redémarre). Je veux **approfondir l'infrastructure, les systèmes et le réseau**, et je vois ce poste comme un vrai métier, pas comme une étape. Ce que j'ai de plus : je sais **automatiser** ce qui est répétitif. » 🧩 *[Dis ta vraie motivation.]*

⚠️ Sois **honnête** : si tu veux évoluer vers l'automatisation / le DevOps, présente-le comme **« infrastructure + automatisation »** et montre que tu veux **réussir sur ce poste d'abord**.

### P21 - « Tu dis *nous* : qu'as-tu fait, toi ? » ⭐⭐⭐

> **Bonne réponse** : « Nous étions 🧩 *[n]*. **Mon rôle** : 🧩 *[…]*. **Personnellement**, j'ai 🧩 *[action précise, avec un détail technique]*. » *(voir 3.1)*

Un détail technique concret **prouve** que tu y étais.

### P22 - « Qu'as-tu appris de nouveau récemment ? » ⭐⭐

> **Réponse** : cite **une** chose vraie : Fully Kiosk et Remote Admin, un concept réseau (VLAN Access), PowerShell, un outil de ticketing… et dis **comment** tu l'as appris et **où tu l'as appliqué**. 🧩

### P23 - « Pourquoi te choisir, toi, plutôt qu'un candidat externe plus diplômé ? » ⭐⭐

> **Bonne réponse** : « Je connais déjà le **site, les process et les équipements**, et les équipes me connaissent : je suis **opérationnel dès le premier jour**. J'ai déjà **livré** : +250 incidents traités, 250 scanners remplacés, 72 stations recâblées, l'ouverture de XLI4 dans les délais. Je maîtrise les **standards Amazon** (sécurité, qualité). Et là où j'ai encore à apprendre, **j'apprends vite** : par exemple 🧩 *[exemple]*. » *(Ne rabaisse jamais les autres candidats.)*

### P24 - « Et si tu n'es pas retenu ? » ⭐⭐

> **Bonne réponse** : « Je **demanderai un retour précis**, je travaillerai les points faibles - par exemple 🧩 *[réseau avancé, certification]* - et je **continuerai à apporter de la valeur** là où je suis, pour me représenter dans de bonnes conditions. » Reste positif, sans amertume.

### P25 - « Disponibilité, horaires, mobilité » ⭐⭐

*(L'offre exige un **permis de conduire valide** et cite des **sites distants**.)*

> **Réponse** : réponds **vrai** et **clairement** sur : permis (oui / non), **déplacements** vers d'autres sites, **horaires décalés** ou week-end, **pic Q4**, **astreinte** éventuelle. Si tu as une contrainte, dis-la **maintenant**, poliment, plutôt qu'après. 🧩 *[Tes réponses réelles.]*

## 4.4 Phrases de secours (à garder en tête)

- « Pour bien répondre, pouvez-vous **préciser** … ? » *(gagne du temps et montre de la méthode)*
- « Laissez-moi **réfléchir quelques secondes**. » *(normal et apprécié)*
- « Je ne l'ai pas pratiqué **directement**, mais voici **comment je procéderais**… »
- « Ma **première vérification**, ce serait… ; ensuite… ; et si ça ne suffit pas, j'**escaladerais** avec… »
- « **Je** » pour ce que tu as fait, « **nous** » pour l'équipe, et **jamais** de chiffre non justifiable.