# PARTIE 2 - Questions à préparer en plus (scénarios et dépannage)

> ⚠️ La plupart de ces questions sont **formulées par moi** à partir de l'offre (installation / maintenance / support matériel, parc et stocks, fournisseurs, maintenance préventive, KPI/SLA, tests, documentation) et de ton parcours. Elles sont *probables*, pas confirmées ; les questions rapportées sont signalées. Pour chaque scénario, applique la **méthode 0.6**.

Dépannage: Quantifier -> Impact -> vérification -> action (OSI) -> documentation
## Sommaire

- [2.1 Dépannage terrain en entrepôt](#21-dépannage-terrain-en-entrepôt)
- [2.2 Réseau](#22-réseau)
- [2.3 Windows, comptes et applications](#23-windows-comptes-et-applications)
- [2.4 Matériel, maintenance préventive et déploiement](#24-matériel-maintenance-préventive-et-déploiement)
- [2.5 Parc, stocks et fournisseurs](#25-parc-stocks-et-fournisseurs)
- [2.6 Tickets, priorités, sécurité et communication](#26-tickets-priorités-sécurité-et-communication)
- [2.7 PowerShell, scripts et gestion du changement](#27-powershell-scripts-et-gestion-du-changement)

## 2.1 Dépannage terrain en entrepôt

### Q2.1 - « Une station de pack est en panne : que fais-tu ? »

> **Réponse modèle** : « Je commence par **qualifier** : quelle station, quel symptôme exact (écran noir, application bloquée, pas de scan, pas d'impression), depuis quand, et si d'autres stations sont touchées - ça me dit si le problème est local ou plus large. J'évalue l'**impact** : une station à l'arrêt, c'est de la capacité perdue, donc je priorise selon le nombre de stations touchées et le moment (pic, fin de shift). Ensuite je vérifie le plus simple d'abord : alimentation, câbles réseau/USB, voyants du thin client, du scanner, de l'imprimante. J'**isole** en remplaçant un seul élément à la fois par un équipement qui fonctionne (câble, scanner, thin client). Si un équipement de remplacement permet de relancer la station tout de suite, je le fais pour remettre l'opérateur en production, puis je diagnostique l'équipement retiré à côté. Si je soupçonne le réseau (plusieurs stations, même switch ou même port), je rassemble les infos - station, port, VLAN, heure - et j'escalade à l'équipe réseau. Avant de fermer, je **fais tester** à l'opérateur (scan, impression, application) et je note la cause et l'action dans le ticket. »

### Q2.2 - « Une seule station est touchée, ou plusieurs ? Pourquoi c'est important ? »

> **Réponse modèle** : « Ça détermine le **périmètre** de la panne. Une seule station → problème local : équipement, câble, port, configuration du poste ou compte. Plusieurs stations d'une même zone → je pense à un **switch**, un lien d'uplink, un VLAN, le DHCP ou l'alimentation d'un rack. Tout le site ou toute une application → serveur, WAN ou service central. Ça change aussi la **priorité** (plus il y a de stations, plus c'est urgent) et **à qui j'escalade**. »

### Q2.3 - « Écran noir sur une station »

> **Réponse modèle** : « Je regarde d'abord le **voyant de l'écran** : éteint → alimentation (prise, câble secteur, bouton) ; allumé ou orange/clignotant → l'écran est alimenté mais **ne reçoit pas de signal**. Je vérifie la **source d'entrée** (HDMI, DisplayPort, VGA) et je reconnecte le câble vidéo des deux côtés. Je regarde ensuite si le **thin client / PC est allumé** (voyant, ventilateur, bip). Pour isoler : un autre câble, puis **un autre écran** sur la même station, puis le même écran sur une station qui fonctionne. Écran HS → je le remplace ; thin client qui ne démarre pas → alimentation puis remplacement. Je fais valider l'affichage par l'opérateur et je note le n° de série de l'équipement remplacé. »

### Q2.4 - « Un même incident revient chaque semaine »

> **Réponse modèle** : « Un incident qui revient est un **problème** à traiter à la racine, pas à re-corriger à chaque fois. Je regroupe les tickets (même équipement, même zone, même créneau), je cherche ce qui est commun : câble tiré par le passage, chaleur/poussière, firmware obsolète, changement récent… J'applique la méthode des **5 pourquoi**, puis une **action corrective** (remplacement, protection du câblage, mise à jour, procédure) et je mesure le **avant/après** (nombre de tickets sur la période).  Exemple: j'avais décidé de remplacer une ZT411 après que 7 tickets pour le meme problème (l'imprimante arrête d'imprimer) sur la même station sont arrivés en en 2 jours. 🧩 *[Exemple perso à ajouter : recâblage des 72 stations / remplacement des scanners 1900 → 1960 - quelle cause récurrente visais-tu ?]* »

## 2.2 Réseau

### Q2.5 - Différence entre adresse IP et adresse MAC

> **Réponse modèle** : « L'adresse **IP** est logique (couche 3) : elle est attribuée (DHCP ou statique), peut changer et sert à router les paquets entre réseaux. L'adresse **MAC** est physique (couche 2), sur 48 bits (AA:BB:CC:DD:EE:FF), liée à la carte réseau, et sert à la livraison locale entre équipements d'un même réseau ; les switchs raisonnent avec les MAC. **ARP** fait le lien : « qui a l'IP 192.168.1.1 ? » → réponse avec sa MAC. En pratique, j'utilise la MAC pour identifier un équipement sur un switch, faire une **réservation DHCP** ou l'enregistrer à l'inventaire. »

### Q2.6 - Comment vérifier la configuration réseau d'un PC Windows ?

| Commande | Ce qu'elle apporte |
|---|---|
| `ipconfig /all` | IP, masque, passerelle, DNS, **DHCP activé ?**, serveur DHCP, bail, adresse MAC |
| `ping <cible>` | Joignabilité (ICMP) et temps de réponse |
| `tracert <cible>` | Chemin saut par saut → où ça bloque |
| `nslookup <nom>` | Résolution DNS (et serveur interrogé) |
| `arp -a` | Table IP ↔ MAC (utile pour un conflit d'IP) |
| `netstat -ano` | Connexions et ports à l'écoute, avec le PID |
| `route print` | Table de routage |
| `Test-NetConnection <hôte> -Port <n>` | Test d'un port TCP précis (PowerShell) |

Interface graphique : `ncpa.cpl` (cartes réseau), Paramètres > Réseau.

### Q2.7 - « Un câble Ethernet est-il défectueux ? Comment le savoir ? »

> **Réponse modèle** : « Symptômes : lien qui tombe ou intermittent, **vitesse négociée à 100 Mbit/s au lieu de 1 Gbit/s** (une paire abîmée), pertes de paquets, erreurs CRC sur le port du switch. Je teste en **échangeant le câble** par un câble sain, en changeant de port, et avec un **testeur de câble** (continuité / ordre des paires). Je vérifie aussi les connecteurs RJ45 (broches, sertissage), la **longueur** (maximum 100 m en cuivre), les courbures serrées et le passage près de câbles d'alimentation. Un câble défectueux est remplacé, pas réparé « à la volée », et je note l'emplacement dans le ticket. »

### Q2.8 - « Un poste est en 169.254.x.x : que fais-tu ? »

> **Réponse modèle** : « Une adresse **169.254.x.x** est une adresse **APIPA** : le poste n'a **pas obtenu de bail DHCP** et s'est auto-attribué une adresse locale. Je vérifie dans l'ordre : le **lien physique** (câble, voyant du port), le **port du switch** (actif, bon VLAN), puis le **DHCP** (serveur joignable, relais/ip helper pour ce VLAN, étendue pas pleine). Je tente `ipconfig /release` puis `ipconfig /renew`, je teste sur un autre port ou avec un autre câble, et je regarde si d'autres équipements du même VLAN ont le même symptôme. Si le problème est côté VLAN ou DHCP, j'escalade à l'équipe réseau avec : **MAC, emplacement / port, VLAN attendu, heure**. »

### Q2.9 - « Le Wi-Fi est connecté mais l'application interne est inaccessible »

> **Réponse modèle** : « « Connecté au Wi-Fi » signifie seulement que le lien radio est établi : ça ne garantit ni une IP valide ni l'accès à l'application. Je vérifie : le **bon SSID** (réseau corporate et non invité), l'IP obtenue (`ipconfig /all` : pas de 169.254), le **DNS** (`nslookup`), le **proxy / pare-feu / VPN**, l'authentification (802.1X / certificat / mot de passe expiré), un éventuel portail captif, et la qualité du signal. Je teste l'accès à une autre ressource interne pour savoir si c'est l'application ou tout le réseau. »

### Q2.10 - « Les terminaux mobiles (MC33, COW) perdent le Wi-Fi ou sont lents »

> **Réponse modèle** : « Je regarde si c'est **un appareil, une zone ou tout le site**. Un appareil → batterie, profil Wi-Fi, certificat/authentification, pilote. Une zone → **couverture** (signal faible), interférences, **point d'accès** défaillant ou saturé, roaming entre points d'accès. Tous → contrôleur Wi-Fi, DHCP, authentification (RADIUS). Je note la zone, l'heure, l'adresse MAC de l'appareil et le point d'accès associé, et j'escalade à l'équipe réseau. »

### Q2.11 - « Un équipement alimenté en PoE ne démarre pas »

> **Réponse modèle** : « Je vérifie la compatibilité de **norme PoE** (802.3af ≈ 15,4 W · 802.3at / PoE+ ≈ 30 W · 802.3bt jusqu'à 60–90 W), le **budget PoE** restant du switch, que le port PoE est activé, la **qualité et la longueur du câble** (≤ 100 m), puis je teste un autre port et un autre câble. Si besoin, injecteur PoE ou alimentation locale en dépannage. »

### Q2.12 - « Que se passe-t-il quand je tape amazon.fr dans mon navigateur ? »

*(Question classique de culture réseau, rapportée dans des témoignages pour un poste Amazon **plus avancé que le tien** (ingénieur support cloud) : à connaître dans les grandes lignes, pas dans les moindres détails.)*

> **Réponse modèle** : « Le navigateur vérifie ses caches et le poste consulte sa configuration de résolution, notamment le fichier hosts. Si nécessaire, il fait une **requête DNS** vers son serveur DNS, généralement en UDP sur le port 53, pour obtenir une adresse IP. Si la destination est hors de son réseau, le poste envoie les paquets à sa **passerelle par défaut** : il trouve sa MAC par ARP en IPv4 ou par découverte des voisins en IPv6. Les routeurs acheminent ensuite les paquets jusqu'au serveur. Pour une connexion HTTPS classique, le navigateur ouvre une **connexion TCP** sur le port 443 (SYN, SYN-ACK, ACK), puis une **négociation TLS** (certificat, clés de session) pour chiffrer l'échange. Il envoie ensuite une requête **HTTP GET**, le serveur répond et le navigateur affiche la page. HTTP/3 peut aussi utiliser QUIC sur UDP au lieu de TCP. En entreprise, un proxy ou un pare-feu peut s'intercaler. Si ça ne marche pas, je vérifie chaque étape : DNS (`nslookup`), passerelle (`ping`), port TCP 443 (`Test-NetConnection -Port 443`), certificat et heure du poste. »

---

## 2.3 Windows, comptes et applications

### Q2.13 - « Un PC est lent : comment tu diagnostiques ? »

> **Réponse modèle** : « Je commence par **qualifier** : depuis quand, tout est lent ou une seule application, après quel changement (mise à jour, nouveau logiciel) ? J'ouvre le **Gestionnaire des tâches** : CPU, mémoire, disque, réseau - pour voir ce qui est saturé et quel processus en est la cause. Je regarde aussi l'**espace disque libre**, les programmes au **démarrage**, les mises à jour ou scans antivirus en cours, l'état du disque (un vieux HDD est un classique) et la **température** (ventilateur, poussière). J'agis du plus simple au plus lourd : fermer ou désactiver les programmes inutiles, libérer de l'espace, installer les mises à jour, réparer le système (`DISM` puis `sfc /scannow`), changer un disque ou ajouter de la RAM, et en dernier recours **réinstaller après sauvegarde**. »

### Q2.14 - « Comment identifier ce qui consomme CPU / RAM / disque / réseau ? »

| Outil | Usage |
|---|---|
| **Gestionnaire des tâches** (`Ctrl+Maj+Échap`) | Vue d'ensemble : processus, performances, démarrage |
| **Moniteur de ressources** (`resmon`) | Détail disque / réseau / mémoire **par processus** |
| **Moniteur de performances** (`perfmon`) | Compteurs sur la durée |
| **Process Explorer** (Sysinternals) | Analyse fine des processus |
| **Observateur d'événements** (`eventvwr.msc`) | Erreurs / avertissements système et applications |

PowerShell : `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5` (5 processus les plus gourmands en CPU).

### Q2.15 - Authentification vs autorisation

> **Réponse modèle** : « L'**authentification** consiste à prouver **qui on est** (mot de passe, MFA, certificat, badge). L'**autorisation** détermine **ce qu'on a le droit de faire** une fois identifié (permissions, groupes). Exemple : je me connecte à un partage réseau avec succès (authentification OK) mais j'obtiens « Accès refusé » (autorisation manquante). Je m'appuie aussi sur le principe du **moindre privilège** : n'accorder que les droits nécessaires. »

### Q2.16 - « Un utilisateur ne peut pas se connecter : comment tu identifies le problème ? »

*(Question rapportée explicitement dans des témoignages « IT Support Technician ».)*

> **Réponse modèle** : « Je commence par **préciser de quelle connexion on parle** : session Windows, application, Wi-Fi/réseau ou VPN, et quel est le **message d'erreur exact**. Puis je cadre : un seul utilisateur ou plusieurs ? un seul poste ou tous ? Ça marchait avant, et qu'est-ce qui a changé (mot de passe, mise à jour, nouveau poste) ? Ensuite je teste les causes les plus fréquentes : mot de passe erroné ou expiré, majuscules/clavier (AZERTY/QWERTY), **compte verrouillé ou désactivé**, poste hors réseau ou contrôleur de domaine injoignable, **heure du poste décalée** (Kerberos tolère généralement 5 minutes d'écart selon la configuration), relation de confiance poste-domaine rompue, profil corrompu, ou groupes/permissions manquants - auquel cas l'authentification réussit mais l'accès est refusé. Je vérifie le statut du compte avec les outils et droits qui me sont délégués, je teste avec un autre poste ou un autre compte pour isoler, et je regarde les journaux (Observateur d'événements : 4625 = échec de connexion, 4740 = compte verrouillé). **Avant toute réinitialisation de mot de passe, je vérifie l'identité** de la personne selon la procédure. Si je suis bloqué, j'escalade avec : compte, poste, message exact, heure, tests réalisés. Enfin je **fais confirmer** par l'utilisateur et je documente dans le ticket. »

| Symptôme / message | Cause probable | Action |
|---|---|---|
| « Nom d'utilisateur ou mot de passe incorrect » | Saisie, Verr. Maj., clavier, mot de passe changé | Ressaisir, vérifier la disposition du clavier, réinitialiser **après vérification d'identité** |
| « Ce compte est verrouillé » | Trop de tentatives (lockout) | Déverrouiller **et** chercher la source (ancien mot de passe sur un mobile, session ouverte ailleurs) |
| « Le mot de passe a expiré » | Politique d'expiration | Faire changer le mot de passe |
| « Impossible de contacter le contrôleur de domaine » | Réseau / DNS / VPN | `ipconfig /all`, `ping`, `nslookup`, `nltest /sc_query:domaine` |
| « La relation d'approbation entre cette station de travail et le domaine principal a échoué » | Mot de passe machine désynchronisé | Réparer le canal sécurisé (`Test-ComputerSecureChannel -Repair`) ou rejoindre à nouveau le domaine (droits requis) |
| Erreurs Kerberos / authentification aléatoire | Heure décalée | Resynchroniser (`w32tm /resync`) |
| Connexion réussie mais « Accès refusé » | **Autorisation** (groupes / permissions) | `whoami /groups`, demander l'accès via la procédure |

**Événements Windows utiles** : **4624** connexion réussie · **4625** échec de connexion · **4740** compte verrouillé · **4768 / 4771** Kerberos.

### Q2.17 - Services Windows

> **Réponse modèle** : « Un service est un programme qui tourne en arrière-plan, sans session ouverte (spooler d'impression, mises à jour…). Je les gère avec `services.msc` : je vois l'**état** (en cours / arrêté), le **type de démarrage** (automatique, automatique différé, manuel, désactivé), les **dépendances** et le compte utilisé. En ligne de commande : `Get-Service`, `Restart-Service nom`, `net stop / net start`, `sc query`. Si un service ne démarre pas, je regarde l'**Observateur d'événements** (journal Système), ses dépendances et ses droits. »

### Q2.18 - « L'impression est bloquée / la file d'attente ne se vide pas »

> **Réponse modèle** : « Je vérifie d'abord que l'imprimante n'est pas en pause / hors connexion et que la bonne imprimante est sélectionnée. Si la file est bloquée, j'annule les travaux ; s'ils restent coincés, je **redémarre le spooler** et je vide son dossier, depuis une invite de commandes en administrateur : »

```bat
net stop spooler
del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
net start spooler
```

> « Ensuite je vérifie le pilote, le port (IP / USB), je fais une page de test et je confirme avec l'utilisateur. »

### Q2.19 - « Outlook / Office ne s'ouvre pas ou ne se connecte pas »

> **Réponse modèle** : « Je teste d'abord en **mode sans échec** (`outlook.exe /safe`) pour écarter un complément défectueux ; je vérifie la **connexion réseau** et si Outlook n'est pas en mode hors connexion ; je contrôle le compte (mot de passe expiré, MFA, licence). Si ça persiste : **nouveau profil** Outlook, **réparation d'Office** (Applications installées > Modifier > Réparation), mises à jour, et vérification du fichier de données (OST/PST) - l'OST peut être recréé depuis le serveur. »

### Q2.20 - « Le PC ne démarre plus / écran bleu »

> **Réponse modèle** : « J'observe : voyants, bips, message à l'écran ; sur un écran bleu je note le **code d'arrêt**. Je débranche les périphériques et je vérifie l'alimentation. Puis j'essaie le **mode sans échec** ou l'**environnement de récupération (WinRE)** : réparation du démarrage, restauration du système, désinstallation d'une mise à jour récente. Je teste le **disque** (SMART, `chkdsk`) et la **mémoire** (diagnostic mémoire Windows), je regarde les journaux et les **changements récents** (pilote, mise à jour). Si le disque est défaillant, je le remplace et je réinstalle après avoir tenté de sauvegarder les données. »

À savoir - **démarrage de Windows** : POST (matériel) → UEFI/BIOS → Gestionnaire de démarrage Windows → chargeur du système → noyau → services → ouverture de session.

### Q2.21 - « Précautions avant de réinstaller / réimager un poste »

> **Réponse modèle** : « Je m'assure d'abord que le problème n'est pas matériel ou réseau. Je **sauvegarde les données** de l'utilisateur (ou je vérifie qu'elles sont sur un serveur / cloud), je note les licences et la configuration spécifique, j'obtiens l'accord de l'utilisateur ou du manager, et je choisis un moment qui limite l'impact. Je prends en compte le **chiffrement BitLocker** (clé de récupération). Après l'installation : mises à jour, GPO, antivirus, tests, puis **mise à jour de l'inventaire** et du ticket. »

### Q2.22 - « Les mises à jour Windows échouent »

> **Réponse modèle** : « Je lis le **code d'erreur**, je vérifie l'**espace disque**, la connexion (et le serveur de mises à jour d'entreprise), l'état des services `wuauserv` et `bits`, j'utilise l'**utilitaire de résolution des problèmes** Windows Update, puis `DISM /Online /Cleanup-Image /RestoreHealth` suivi de `sfc /scannow`. En dernier recours, installation manuelle du correctif (KB). »

---

## 2.4 Matériel, maintenance préventive et déploiement

### Q2.23 - Firmware, pilote (driver), système d'exploitation : quelle différence ?

> **Réponse modèle** : « Le **firmware** est le logiciel embarqué dans le matériel (scanner, imprimante, switch, BIOS) qui gère son fonctionnement de base. Le **pilote** est un logiciel installé sur l'OS qui lui permet de communiquer avec un périphérique. Le **système d'exploitation** gère l'ensemble des ressources. Une mise à jour de firmware apporte des corrections, de la sécurité ou des fonctions, mais comporte un **risque** : si elle est interrompue (coupure, câble débranché), l'appareil peut devenir inutilisable. D'où les précautions : alimentation stable, version compatible, **test sur un appareil pilote** avant le déploiement. »

### Q2.24 - « La mise à jour échoue sur un appareil : que fais-tu ? »

> **Réponse modèle** : « Je ne relance pas à l'aveugle. Je lis le **message d'erreur / le journal**, je vérifie la connexion (USB, câble, alimentation), la compatibilité de version et l'état de l'appareil. J'essaie **une fois** avec un autre port ou câble. Si ça échoue encore, **j'isole l'appareil** (marqué « ne pas utiliser »), je ne le remets pas en production avec une version incohérente, et j'escalade ou je l'envoie en retour fournisseur. Je documente le cas. »

### Q2.25 - Maintenance préventive : que fais-tu et pourquoi ?

*(Mot-clé de l'offre : « maintenance proactive et préventive », « optimiser la disponibilité ».)*

> **Réponse modèle** : « L'objectif est de **réduire les pannes et d'augmenter la disponibilité** des équipements avant qu'ils ne tombent. Je planifie des **tournées** avec une checklist : nettoyage (poussière, optiques de scanners, têtes d'impression), contrôle des **câbles** et connecteurs (usure, jeu), niveau des **consommables**, tests de fonctionnement, **mises à jour** (firmware, correctifs), remplacement préventif des pièces à durée de vie limitée (batteries), contrôle de la température des locaux techniques. Je consigne chaque intervention et je suis les indicateurs : nombre d'incidents par équipement avant/après. »

| Équipement | Actions préventives (à titre indicatif) |
|---|---|
| Scanners | Nettoyer la fenêtre de lecture, contrôler câble et connecteur, test de lecture |
| Imprimantes d'étiquettes | Nettoyer tête / rouleau / capteurs, contrôler consommables, calibrer |
| Stations (thin client, écran) | Dépoussiérer, contrôler câbles et alimentation, mises à jour |
| Locaux techniques (IDF) | Température, poussière, ventilation, câblage propre, onduleur |
| COW / terminaux mobiles | Batteries, chargeurs, câbles, roulettes, Wi-Fi |

### Q2.26 - Sondes de température et nettoyage des IDF

*(Ta mission : « Nous avons installé des sondes de température et nettoyé 26 IDF avant Q4 pour sécuriser le réseau ».)*

> **Réponse modèle** : « Les **IDF** sont les locaux techniques (armoires de brassage intermédiaires) où se trouvent les switchs qui desservent les stations. La **chaleur et la poussière** sont des causes classiques de ralentissements et de pannes. Avant Q4, période de pic où une panne réseau coûte très cher, nous avons nettoyé **26 IDF** et installé des **sondes de température** pour être alertés **avant** la surchauffe. J'ai moi-même 🧩 *[ta part : nettoyage, pose des sondes, relevés, suivi]*. »

**Pour les relances** : température recommandée en salle IT ≈ **18–27 °C** (recommandation ASHRAE) · nettoyage avec du matériel adapté (aspirateur antistatique, air comprimé avec précaution) **sans disperser la poussière dans les équipements**, en respectant les consignes de sécurité du site · contrôle ventilateurs et aérations, rangement du câblage, accès sécurisé · checklist par IDF et suivi des alertes.

## 2.5 Parc, stocks et fournisseurs

*(Trois lignes de l'offre : « Gestion du parc informatique et des stocks », « Assurer la liaison avec des fournisseurs et des prestataires tiers », « Gestion des actifs : inventaire du matériel et des pièces de rechange ».)*

### Q2.27 - « Comment gères-tu un parc informatique et un inventaire ? »

> **Réponse modèle** : « Gérer un parc, c'est savoir **à tout moment ce qu'on possède, où c'est, dans quel état, et qui l'utilise**, de l'achat jusqu'à la mise au rebut. Pour chaque équipement, je garde : un **identifiant unique** (étiquette / code-barres / n° de série), le modèle, l'**emplacement** (station, zone), le **statut** (en stock, déployé, en réparation, retiré), la version de firmware, la date d'achat et de **garantie**, et l'**historique des interventions**. Je mets l'inventaire à jour **à chaque mouvement** (installation, remplacement, retour) et je le **vérifie physiquement** par des contrôles réguliers pour corriger les écarts. Cela sert à anticiper les renouvellements, justifier les achats, suivre les garanties et repérer les équipements qui tombent souvent en panne. »

**Cycle de vie d'un équipement** : réception → étiquetage et enregistrement → configuration → déploiement → exploitation et maintenance → retrait → recyclage / destruction.

**Relances probables**
- « L'inventaire ne correspond pas à la réalité : que fais-tu ? » → *Je fais un contrôle physique, je rapproche les deux listes, je cherche **pourquoi** il y a un écart (mouvement non enregistré ? équipement déplacé ?) et je corrige le **processus**, pas seulement la ligne.*
- « Quel outil utilises-tu ? » → 🧩 *[ne cite que l'outil que tu as réellement vu ou utilisé ; sinon explique la logique et dis que tu t'adapteras vite à l'outil du site].*

## 2.6 Tickets, priorités, sécurité et communication

### Q2.28 - Incident, demande de service, problème, changement : quelle différence ?

*(Vocabulaire ITIL, très souvent attendu.)*

| Terme | Définition | Exemple | Objectif |
|---|---|---|---|
| **Incident** | Interruption ou dégradation **non planifiée** d'un service | Le scanner ne lit plus | Rétablir le service **vite** |
| **Demande de service** | Demande **standard**, prévue | Créer un compte, déplacer une station | Satisfaire la demande |
| **Problème** | **Cause racine** d'un ou plusieurs incidents | Les imprimantes d'une zone se bloquent chaque semaine | Supprimer la cause |
| **Changement** | Modification **planifiée** de l'infrastructure | Mise à jour firmware, migration réseau | Modifier **sans casser**, avec retour arrière |

> **Réponse modèle** : « Un incident, je le **répare** pour rétablir le service ; un problème, j'en cherche la **cause** pour qu'il ne revienne pas ; un changement doit être **évalué, approuvé, planifié et réversible**. Par exemple, une imprimante qui se bloque chaque semaine : chaque panne est un incident, la cause (mauvais pilote, câble, consommable) est le problème, et le correctif déployé sur toutes les imprimantes est un changement. »

### Q2.29 - Niveaux de support N1 / N2 / N3

| Niveau | Rôle |
|---|---|
| **N1** | Premier contact : qualification, diagnostic de base, résolution des cas courants, escalade |
| **N2** | Diagnostic approfondi, interventions techniques, configuration |
| **N3** | Experts / ingénieurs : cause racine, correctifs, relation avec les éditeurs et fournisseurs |

> **Réponse modèle** : « Sur site, le technicien est la **main sur le terrain** : il traite les incidents courants et les interventions physiques, et il escalade vers le support à distance ou les ingénieurs quand il faut une expertise ou un accès qu'il n'a pas. Ce qui compte, c'est d'**escalader avec un ticket complet**, pas de transmettre un problème brut. » 🧩 *[Vérifie l'organisation réelle de ton site avant l'entretien.]*

### Q2.30 - SLA et KPI : lesquels connais-tu ?

*(L'offre cite : « tous les indicateurs clés de performance (KPI) et les accords de niveau de service (SLA) du service sont respectés ».)*

| Indicateur | Sens | Pourquoi c'est utile |
|---|---|---|
| **SLA** | Engagement de service (ex. résolution sous X heures) | Cadre ce qu'on promet à l'utilisateur |
| **Taux de respect du SLA** | % de tickets traités dans le délai | Mesure la tenue de l'engagement |
| **MTTR** | Temps moyen de résolution / rétablissement | Mesure la rapidité de réparation |
| **FCR** | % de tickets résolus dès le premier contact | Mesure l'efficacité du premier niveau |
| **Backlog** | Nombre de tickets ouverts en attente | Alerte sur une surcharge |
| **Taux de réouverture** | % de tickets rouverts après clôture | Reflète la qualité des résolutions |
| **CSAT** | Satisfaction de l'utilisateur | Reflète le ressenti du client interne |
| **Disponibilité** | % de temps où l'équipement est opérationnel | Cœur de l'objectif de l'offre |
| **MTBF** | Temps moyen entre deux pannes | Identifie les équipements fragiles |
| **Exactitude de l'inventaire** | Écart entre stock réel et théorique | Fiabilité de la gestion du parc |

> **Réponse modèle** : « Le **SLA** est l'engagement, les **KPI** mesurent si on le tient : taux de respect du SLA, temps moyen de résolution, résolution au premier contact, backlog, taux de réouverture et disponibilité des équipements. Je m'en sers pour **agir** : si le backlog monte ou si un équipement a un MTBF faible, je cherche la cause (consommable, câble, modèle) et je propose une amélioration plutôt que de simplement corriger tickets après tickets. »

### Q2.31 - « Comment expliques-tu un problème technique à un utilisateur non technique ou à un manager ? »

*(L'offre : « Vous représenterez le visage de l'informatique ».)*

> **Réponse modèle** : « J'adapte mon langage : je parle d'**impact et de prochaine étape**, pas de jargon. Je dis ce qui se passe, ce que je fais, **combien de temps** je pense que ça prendra, et ce que l'utilisateur peut faire en attendant. Je **vérifie qu'il a compris**, je tiens parole sur les délais (ou je préviens si ça change), et je reviens vers lui une fois résolu. Pour un manager, je donne en premier **l'impact et la décision attendue**, puis le détail technique s'il le demande. »

**Exemple** : au lieu de « le switch a un port en erreur », dire : « La station est coupée du réseau à cause d'un câble défectueux ; je le remplace maintenant, retour prévu dans 10 minutes. » *(Exemple de formulation, à adapter.)*

---

## 2.7 PowerShell, scripts et gestion du changement

*(Tu as écrit dans ton expérience : « Nous avons créé un script PowerShell pour synchroniser la mise à jour firmware de 10 scanners ». **Attends-toi à ce qu'on te demande de l'expliquer en détail.**)*

### Q2.32 - PowerShell : c'est quoi, et quelle différence avec CMD ?

> **Réponse modèle** : « PowerShell est un **interpréteur de commandes et un langage de script** basé sur .NET. Ses commandes, les **cmdlets**, suivent la forme *Verbe-Nom* (`Get-Service`, `Restart-Service`). La grande différence avec CMD : le **pipeline transmet des objets**, pas du texte, donc je peux filtrer et trier sur des propriétés (`Get-Service | Where-Object Status -eq 'Stopped'`). Il permet d'**automatiser** des tâches répétitives, de les exécuter sur **plusieurs machines à distance** et de produire des **rapports** (CSV). Pour apprendre une commande : `Get-Help`, `Get-Command`, `Get-Member`. »

**À savoir** : *Windows PowerShell 5.1* est intégré à Windows ; *PowerShell 7* est une version multiplateforme à installer séparément. L'« execution policy » est une **protection contre les erreurs**, pas une vraie barrière de sécurité.

### Q2.33 - « Explique-moi ton script PowerShell de mise à jour firmware »

> **Réponse modèle** (à adapter à ton vrai script) : « Le **besoin** : mettre à jour le firmware de 10 scanners de façon **synchronisée** plutôt qu'un par un à la main, pour gagner du temps, avoir **la même version partout** et éviter les erreurs de manipulation. Le **principe** : le script lit la liste des appareils, vérifie qu'ils sont **joignables** et relève leur **version actuelle**, lance la mise à jour via 🧩 *[l'outil ou la commande du constructeur]*, attend la fin, **relit la version** pour valider, et écrit un **journal** (appareil, version avant / après, OK ou KO, message d'erreur). Les appareils en échec sont traités à part. **Résultat** : 🧩 *[ex. 10 scanners sur 10 à jour en x minutes au lieu de y ; 0 appareil bloqué]*. »

⚠️ **Honnêteté** : tu as écrit « *Nous* ». Précise **ta part** : 🧩 *[j'ai écrit / testé / exécuté / adapté le script]*. Ne revendique pas des lignes de code que tu ne saurais pas expliquer.

**Relances probables**
- « Pourquoi PowerShell plutôt que de le faire à la main ? » → *Gain de temps, même procédure pour tous, journal exploitable, moins d'erreurs, réutilisable.*
- « Que se passe-t-il si un scanner se déconnecte en pleine mise à jour ? » → *Le script détecte l'échec, journalise, n'enchaîne pas à l'aveugle ; l'appareil est vérifié et repris à part (voir Q2.24).*
- « Comment sais-tu que la mise à jour a réussi ? » → *Relecture de la version et test de lecture.*
- « Comment l'as-tu testé ? » → *Sur 1 appareil pilote, puis sur un petit lot, avant les 10.*
- « Comment l'améliorerais-tu ? » → *Paramètres (liste, version cible), meilleure gestion des erreurs, rapport automatique, exécution parallèle (`ForEach-Object -Parallel` sous PowerShell 7), versionnement du script (Git / GitLab).*

### Q2.34 - Commandes PowerShell utiles et mini-script

| Besoin | Commande |
|---|---|
| Voir / redémarrer un service | `Get-Service` · `Restart-Service Spooler` |
| Tester la connexion (ping) | `Test-Connection -ComputerName 10.0.0.1 -Count 2` |
| Tester un port TCP | `Test-NetConnection 10.0.0.1 -Port 443` |
| Configuration IP | `Get-NetIPConfiguration` |
| Derniers événements système | `Get-WinEvent -LogName System -MaxEvents 20` |
| Top 5 processus CPU | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 5` |
| Compte verrouillé ? | `Get-ADUser jdupont -Properties LockedOut` |
| Déverrouiller un compte | `Unlock-ADAccount -Identity jdupont` |
| Lire / écrire un CSV | `Import-Csv liste.csv` · `Export-Csv resultat.csv -NoTypeInformation` |
| Chercher dans un fichier (grep) | `Select-String -Path log.txt -Pattern "erreur"` |
| Correctifs installés | `Get-HotFix` |
| Espace disque | `Get-Volume` |

*(Les commandes Active Directory nécessitent le module ActiveDirectory / RSAT et les droits adéquats.)*

**Mini-script : tester une liste de postes et exporter ceux qui ne répondent pas**

```powershell
$postes = Get-Content .\postes.txt
$resultats = foreach ($p in $postes) {
    [pscustomobject]@{
        Poste     = $p
        Joignable = Test-Connection -ComputerName $p -Count 1 -Quiet
    }
}
$resultats | Where-Object { -not $_.Joignable } |
    Export-Csv .\injoignables.csv -NoTypeInformation -Encoding UTF8
```

**Modèle pour une mise à jour sur une liste d'appareils** (la ligne de l'outil du constructeur est à adapter : ceci est un **schéma pédagogique**, pas ton script réel)

```powershell
$appareils = Import-Csv .\appareils.csv      # colonnes : Nom, IP
$journal = foreach ($a in $appareils) {
    $statut = 'OK'; $detail = ''
    try {
        if (-not (Test-Connection -ComputerName $a.IP -Count 1 -Quiet)) { throw 'Injoignable' }
        # & .\OutilConstructeur.exe --device $a.IP --firmware .\firmware.bin
        # if ($LASTEXITCODE -ne 0) { throw "Code retour $LASTEXITCODE" }
    }
    catch { $statut = 'KO'; $detail = $_.Exception.Message }
    [pscustomobject]@{ Nom = $a.Nom; IP = $a.IP; Statut = $statut; Detail = $detail; Heure = Get-Date }
}
$journal | Export-Csv .\journal.csv -NoTypeInformation -Encoding UTF8
$journal | Where-Object Statut -eq 'KO'
```

*Note : `-NoTypeInformation` est utile sous **Windows PowerShell 5.1** (sinon une ligne `#TYPE` s'ajoute en tête du CSV) ; sous PowerShell 7 il est inutile et un avertissement « obsolète » peut s'afficher. Les deux extraits ont été exécutés avec succès sous PowerShell 7 sur une liste de test.*

---

