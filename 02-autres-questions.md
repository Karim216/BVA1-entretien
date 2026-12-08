# PARTIE 2 - Questions à préparer en plus (scénarios et dépannage)

> ⚠️ Ces questions sont **formulées par moi** à partir de l'offre (installation / maintenance / support matériel, parc et stocks, fournisseurs, maintenance préventive, KPI/SLA, tests, documentation) et de ton parcours. Elles sont *probables*, pas confirmées. Pour chaque scénario, applique la **méthode 0.6**.

## Sommaire

- [2.1 Dépannage terrain en entrepôt](#21-dépannage-terrain-en-entrepôt)
- [2.2 Réseau](#22-réseau)
- [2.3 Windows, comptes et applications](#23-windows-comptes-et-applications)
- [2.4 Matériel, maintenance préventive et déploiement](#24-matériel-maintenance-préventive-et-déploiement)
- [2.5 Parc, stocks et fournisseurs](#25-parc-stocks-et-fournisseurs)
- [2.6 Tickets, priorités, sécurité et communication](#26-tickets-priorités-sécurité-et-communication)
- [2.7 PowerShell, scripts et gestion du changement](#27-powershell-scripts-et-gestion-du-changement)
- [2.8 Documentation, amélioration continue et tests](#28-documentation-amélioration-continue-et-tests)

## 2.1 Dépannage terrain en entrepôt

### Q2.1 - « Une station de pack est en panne : que fais-tu ? » ⭐⭐⭐

> **Réponse modèle** : « Je commence par **qualifier** : quelle station, quel symptôme exact (écran noir, application bloquée, pas de scan, pas d'impression), depuis quand, et si d'autres stations sont touchées - ça me dit si le problème est local ou plus large. J'évalue l'**impact** : une station à l'arrêt, c'est de la capacité perdue, donc je priorise selon le nombre de stations touchées et le moment (pic, fin de shift). Ensuite je vérifie le plus simple d'abord : alimentation, câbles réseau/USB, voyants du thin client, du scanner, de l'imprimante. J'**isole** en remplaçant un seul élément à la fois par un équipement qui fonctionne (câble, scanner, thin client). Si un équipement de remplacement permet de relancer la station tout de suite, je le fais pour remettre l'opérateur en production, puis je diagnostique l'équipement retiré à côté. Si je soupçonne le réseau (plusieurs stations, même switch ou même port), je rassemble les infos - station, port, VLAN, heure - et j'escalade à l'équipe réseau. Avant de fermer, je **fais tester** à l'opérateur (scan, impression, application) et je note la cause et l'action dans le ticket. »

### Q2.2 - « Une seule station est touchée, ou plusieurs ? Pourquoi c'est important ? » ⭐⭐⭐

> **Réponse modèle** : « Ça détermine le **périmètre** de la panne. Une seule station → problème local : équipement, câble, port, configuration du poste ou compte. Plusieurs stations d'une même zone → je pense à un **switch**, un lien d'uplink, un VLAN, le DHCP ou l'alimentation d'un rack. Tout le site ou toute une application → serveur, WAN ou service central. Ça change aussi la **priorité** (plus il y a de stations, plus c'est urgent) et **à qui j'escalade**. »

### Q2.3 - « Écran noir sur une station » ⭐⭐⭐

> **Réponse modèle** : « Je regarde d'abord le **voyant de l'écran** : éteint → alimentation (prise, câble secteur, bouton) ; allumé ou orange/clignotant → l'écran est alimenté mais **ne reçoit pas de signal**. Je vérifie la **source d'entrée** (HDMI, DisplayPort, VGA) et je reconnecte le câble vidéo des deux côtés. Je regarde ensuite si le **thin client / PC est allumé** (voyant, ventilateur, bip). Pour isoler : un autre câble, puis **un autre écran** sur la même station, puis le même écran sur une station qui fonctionne. Écran HS → je le remplace ; thin client qui ne démarre pas → alimentation puis remplacement. Je fais valider l'affichage par l'opérateur et je note le n° de série de l'équipement remplacé. »

### Q2.4 - « Une imprimante Zebra est allumée mais n'imprime pas » ⭐⭐⭐

> **Réponse modèle** : « Je sépare le problème **imprimante** du problème **communication**. D'abord l'imprimante elle-même : voyants et messages (pause, tête ouverte, fin de ruban ou d'étiquettes), capot bien fermé, étiquettes et ruban correctement chargés, **calibration** du média. Puis j'imprime une **étiquette de test / de configuration directement depuis l'imprimante** (selon le modèle). Si le test sort bien, l'imprimante est saine : je cherche côté liaison - câble USB ou réseau, IP de l'imprimante (`ping`), **file d'impression bloquée** (annuler les travaux, redémarrer le spooler), mauvaise imprimante ou mauvais pilote sélectionné, mauvais port (impression brute sur le port TCP **9100**). Si le test ne sort pas : nettoyage de la tête, vérification du média, puis remplacement ou escalade fournisseur. Je finis par un test d'impression réel avec l'opérateur. »

### Q2.5 - « Les étiquettes sortent blanches, illisibles ou décalées » ⭐⭐

> **Réponse modèle** : « **Blanches / pâles** : type de média incompatible (thermique direct ou transfert thermique), ruban absent ou à l'envers, **intensité (darkness)** trop faible, vitesse trop élevée, **tête d'impression sale ou usée**. **Illisibles** : tête sale, rouleau d'impression usé, mauvaise résolution/format - c'est critique car un code-barres mal imprimé bloque le colis au scan. **Décalées** : capteur de média non calibré ou taille d'étiquette mal configurée. Mes actions : nettoyer la tête et le rouleau avec le produit adapté, contrôler média et ruban, ajuster intensité et vitesse, **recalibrer**, puis tester la lisibilité avec un scanner. Si la tête est usée : remplacement. »

### Q2.6 - « Le scanner ne lit plus les codes-barres » ⭐⭐⭐

> **Réponse modèle** : « Je vérifie d'abord s'il y a un **signe de vie** (voyant, bip, lumière de visée). Puis le **câble et le port USB** - le câble abîmé est la cause la plus fréquente. Je teste dans un éditeur de texte : un scanner se comporte comme un clavier, donc s'il « tape » le code, le matériel fonctionne et le problème vient de l'application. Je teste un **autre code-barres** (le code est peut-être abîmé), je nettoie la fenêtre de lecture, puis je teste le scanner sur **un autre poste / port**, et un autre scanner sur ce poste. Je contrôle la configuration (retour aux paramètres usine via les codes de programmation du constructeur, mode clavier USB) et la version de firmware. Si c'est le matériel : échange standard immédiat pour ne pas bloquer la station, et envoi de l'ancien en réparation/retour fournisseur. »

### Q2.7 - « L'utilisateur est connecté mais l'application ne s'affiche pas / ne fonctionne pas » ⭐⭐

> **Réponse modèle** : « Je cadre : tous les utilisateurs ou un seul ? toutes les applications ou une seule ? Je lis le **message d'erreur exact**. Puis je teste en couches : réseau (IP, `ping` passerelle, `nslookup` du nom de l'application), accès à l'URL / au service (`Test-NetConnection -Port 443`), navigateur (cache, certificat, **heure du poste**), compte et permissions (test avec un autre compte, un autre poste). Si l'application est indisponible pour tous, je vérifie le statut du service avec l'équipe concernée. J'escalade avec : message exact, heure, poste, compte, tests déjà faits. »

### Q2.8 - « Un même incident revient chaque semaine » ⭐⭐

> **Réponse modèle** : « Un incident qui revient est un **problème** à traiter à la racine, pas à re-corriger à chaque fois. Je regroupe les tickets (même équipement, même zone, même créneau), je cherche ce qui est commun : câble tiré par le passage, chaleur/poussière, firmware obsolète, changement récent… J'applique la méthode des **5 pourquoi**, puis une **action corrective** (remplacement, protection du câblage, mise à jour, procédure) et je mesure le **avant/après** (nombre de tickets sur la période). 🧩 *[Exemple perso à ajouter : recâblage des 72 stations / remplacement des scanners 1900 → 1960 - quelle cause récurrente visais-tu ?]* »

### Q2.9 - « Tu remplaces l'équipement ou tu continues à diagnostiquer ? » ⭐⭐

> **Réponse modèle** : « En production, je privilégie la **remise en service rapide** : j'échange l'équipement pour relancer l'opérateur, puis je diagnostique l'équipement retiré à côté. Sauf si je soupçonne une cause commune - par exemple le même port de switch ou le même câble - car le nouvel équipement tomberait en panne aussi. Je garde toujours la trace des n° de série retirés/installés et je mets à jour l'inventaire. »

### Q2.10 - « Qu'envoies-tu au support à distance quand tu escalades ? » ⭐⭐

> **Réponse modèle** : « Un dossier complet pour éviter les allers-retours : **identifiant de l'équipement / de la station**, symptôme et **message d'erreur exact** (capture), heure de début, **périmètre** (combien de stations / d'utilisateurs), **ce que j'ai testé et le résultat**, changements récents, **impact** (opérateurs et colis concernés), priorité demandée et mon contact. »

---

## 2.2 Réseau

### Q2.11 - Différence entre adresse IP et adresse MAC ⭐⭐

> **Réponse modèle** : « L'adresse **IP** est logique (couche 3) : elle est attribuée (DHCP ou statique), peut changer et sert à router les paquets entre réseaux. L'adresse **MAC** est physique (couche 2), sur 48 bits (AA:BB:CC:DD:EE:FF), liée à la carte réseau, et sert à la livraison locale entre équipements d'un même réseau ; les switchs raisonnent avec les MAC. **ARP** fait le lien : « qui a l'IP 192.168.1.1 ? » → réponse avec sa MAC. En pratique, j'utilise la MAC pour identifier un équipement sur un switch, faire une **réservation DHCP** ou l'enregistrer à l'inventaire. »

### Q2.12 - IP statique ou DHCP : quand utiliser l'un ou l'autre ? ⭐⭐

> **Réponse modèle** : « Le **DHCP** pour les postes et équipements utilisateurs : configuration centralisée, moins d'erreurs et pas de conflits. L'**adresse fixe** pour l'infrastructure (serveurs, switchs, imprimantes réseau) afin d'avoir une adresse prévisible. Mieux vaut une **réservation DHCP** qu'une IP saisie à la main sur l'équipement : l'adresse reste stable mais la gestion reste centralisée. Le risque de l'IP statique manuelle : doublons et oublis de mise à jour du masque, de la passerelle ou du DNS. »

### Q2.13 - Switch, routeur, hub, point d'accès, pare-feu : quelles différences ? ⭐⭐

| Équipement | Couche | Rôle |
|---|---|---|
| **Hub** (obsolète) | 1 | Répète le signal vers tous les ports |
| **Switch** | 2 | Transmet les trames selon la **table d'adresses MAC** ; un domaine de collision par port |
| **Routeur** | 3 | Relie des **réseaux différents** et route selon les adresses IP ; sépare les domaines de broadcast |
| **Switch L3** | 2 + 3 | Commute **et** route (routage inter-VLAN) |
| **Point d'accès Wi-Fi** | 1–2 | Relie les clients sans fil au réseau filaire |
| **Pare-feu** | 3–7 | Filtre le trafic selon des règles (ports, IP, applications) |

### Q2.14 - Comment vérifier la configuration réseau d'un PC Windows ? ⭐⭐⭐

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

### Q2.15 - Méthode du « ping en échelle » (très apprécié) ⭐⭐⭐

> **Réponse modèle** : « Je teste du plus proche au plus lointain pour **localiser** où ça casse : »

| Étape | Test | Si ça échoue… |
|---|---|---|
| 1 | `ping 127.0.0.1` | Pile TCP/IP du poste en cause |
| 2 | `ping <IP du poste>` | Carte réseau / pilote |
| 3 | `ping <passerelle>` | Réseau local : câble, port, **VLAN**, switch, DHCP |
| 4 | `ping <IP distante interne>` | Routage / sortie du réseau / pare-feu |
| 5 | `ping <nom>` | **DNS** |

⚠️ Lecture : « *Délai d'attente de la demande dépassée* » = pas de réponse (hôte éteint **ou ICMP filtré**) · « *Hôte de destination inaccessible* » = un routeur (ou le poste lui-même) dit qu'il ne sait pas atteindre la cible.

### Q2.16 - « Le PC joint une IP mais pas le nom » ⭐⭐⭐

> **Réponse modèle** : « Ça pointe vers le **DNS**. Je vérifie avec `ipconfig /all` quel serveur DNS est configuré, puis `nslookup nom` pour voir si la résolution répond. Causes fréquentes : serveur DNS mal renseigné (DHCP, saisie manuelle), serveur DNS injoignable, cache à vider (`ipconfig /flushdns`), entrée erronée dans le fichier `hosts`, suffixe DNS manquant. Si le serveur DNS est en cause, j'escalade avec le résultat des tests. »

### Q2.17 - « Le PC joint le réseau local mais pas les autres réseaux / Internet » ⭐⭐

> **Réponse modèle** : « Je soupçonne la **passerelle par défaut** : absente, fausse, ou masque incorrect. Je vérifie avec `ipconfig /all`, je teste `ping passerelle`, puis `tracert` vers une IP distante pour voir où ça s'arrête, et `route print` pour la table de routage. Autres causes : VLAN sans routage inter-VLAN, règle de pare-feu, problème en amont (routeur / lien WAN) - dans ce cas j'escalade avec mes tests. »

### Q2.18 - « Un câble Ethernet est-il défectueux ? Comment le savoir ? » ⭐⭐

> **Réponse modèle** : « Symptômes : lien qui tombe ou intermittent, **vitesse négociée à 100 Mbit/s au lieu de 1 Gbit/s** (une paire abîmée), pertes de paquets, erreurs CRC sur le port du switch. Je teste en **échangeant le câble** par un câble sain, en changeant de port, et avec un **testeur de câble** (continuité / ordre des paires). Je vérifie aussi les connecteurs RJ45 (broches, sertissage), la **longueur** (maximum 100 m en cuivre), les courbures serrées et le passage près de câbles d'alimentation. Un câble défectueux est remplacé, pas réparé « à la volée », et je note l'emplacement dans le ticket. »

### Q2.19 - « Un poste est en 169.254.x.x : que fais-tu ? » ⭐⭐⭐

> **Réponse modèle** : « Une adresse **169.254.x.x** est une adresse **APIPA** : le poste n'a **pas obtenu de bail DHCP** et s'est auto-attribué une adresse locale. Je vérifie dans l'ordre : le **lien physique** (câble, voyant du port), le **port du switch** (actif, bon VLAN), puis le **DHCP** (serveur joignable, relais/ip helper pour ce VLAN, étendue pas pleine). Je tente `ipconfig /release` puis `ipconfig /renew`, je teste sur un autre port ou avec un autre câble, et je regarde si d'autres équipements du même VLAN ont le même symptôme. Si le problème est côté VLAN ou DHCP, j'escalade à l'équipe réseau avec : **MAC, emplacement / port, VLAN attendu, heure**. »

### Q2.20 - « Le Wi-Fi est connecté mais l'application interne est inaccessible » ⭐⭐

> **Réponse modèle** : « « Connecté au Wi-Fi » signifie seulement que le lien radio est établi : ça ne garantit ni une IP valide ni l'accès à l'application. Je vérifie : le **bon SSID** (réseau corporate et non invité), l'IP obtenue (`ipconfig /all` : pas de 169.254), le **DNS** (`nslookup`), le **proxy / pare-feu / VPN**, l'authentification (802.1X / certificat / mot de passe expiré), un éventuel portail captif, et la qualité du signal. Je teste l'accès à une autre ressource interne pour savoir si c'est l'application ou tout le réseau. »

### Q2.21 - « Avant d'activer un port de switch / un VLAN Access, que vérifies-tu ? » ⭐⭐

*(Lien direct avec ta mission SoC Phase 2 - **où tu as participé aux MCM** : formule ta part exacte.)*

> **Réponse modèle** : « J'ai besoin d'un **changement validé** (MCM / autorisation) et d'une fenêtre adaptée. Je confirme **l'équipement** (nom, MAC, emplacement, port) et le **VLAN cible** selon le type d'équipement. Je vérifie l'état du port (`shutdown`, erreurs), la vitesse/duplex et les protections éventuelles. J'ai un **plan de retour arrière**. Après activation, je teste : lien actif, **IP obtenue**, accès à l'application, et je documente. Pour les modifications plus larges (trunk, routage, DHCP), je passe par l'équipe réseau. »

### Q2.22 - « Deux PC du même réseau ne se pingent pas » ⭐

> **Réponse modèle** : « Je vérifie : le **pare-feu Windows** (l'écho ICMP est souvent bloqué par défaut - ce n'est pas forcément une panne), le **sous-réseau et le masque** (même réseau ? même VLAN ?), un **conflit d'IP**, le câble/port, et sur Wi-Fi l'**isolation des clients**. Je teste aussi dans l'autre sens et avec un autre protocole (port applicatif) pour ne pas conclure sur le seul ping. »

### Q2.23 - « Je n'arrive pas à me connecter en RDP » ⭐

> **Réponse modèle** : « Je vérifie : la machine est joignable (`ping`, mais le ping peut être filtré) ; le port **3389** répond (`Test-NetConnection -Port 3389`) ; le **Bureau à distance est activé** sur la cible ; la **règle de pare-feu** est active ; l'utilisateur est dans le groupe **Utilisateurs du Bureau à distance** ; le service `TermService` tourne ; **NLA** et identifiants ; pas de limite de sessions. »

### Q2.24 - « Message de conflit d'adresse IP » ⭐

> **Réponse modèle** : « Deux équipements ont la même IP : souvent une **IP statique** saisie dans la plage DHCP. Je regarde `ipconfig /all` et `arp -a` pour trouver l'**adresse MAC** de l'autre équipement, je l'identifie (switch, DHCP), puis je corrige : passage en DHCP, réservation, ou nouvelle IP statique **hors plage DHCP**. Je documente l'adresse attribuée pour éviter la récidive. »

### Q2.25 - « Les terminaux mobiles (MC33, COW) perdent le Wi-Fi ou sont lents » ⭐⭐

> **Réponse modèle** : « Je regarde si c'est **un appareil, une zone ou tout le site**. Un appareil → batterie, profil Wi-Fi, certificat/authentification, pilote. Une zone → **couverture** (signal faible), interférences, **point d'accès** défaillant ou saturé, roaming entre points d'accès. Tous → contrôleur Wi-Fi, DHCP, authentification (RADIUS). Je note la zone, l'heure, l'adresse MAC de l'appareil et le point d'accès associé, et j'escalade à l'équipe réseau. »

### Q2.26 - « Un équipement alimenté en PoE ne démarre pas » ⭐

> **Réponse modèle** : « Je vérifie la compatibilité de **norme PoE** (802.3af ≈ 15,4 W · 802.3at / PoE+ ≈ 30 W · 802.3bt jusqu'à 60–90 W), le **budget PoE** restant du switch, que le port PoE est activé, la **qualité et la longueur du câble** (≤ 100 m), puis je teste un autre port et un autre câble. Si besoin, injecteur PoE ou alimentation locale en dépannage. »

---

## 2.3 Windows, comptes et applications

### Q2.27 - « Un PC est lent : comment tu diagnostiques ? » ⭐⭐⭐

> **Réponse modèle** : « Je commence par **qualifier** : depuis quand, tout est lent ou une seule application, après quel changement (mise à jour, nouveau logiciel) ? J'ouvre le **Gestionnaire des tâches** : CPU, mémoire, disque, réseau - pour voir ce qui est saturé et quel processus en est la cause. Je regarde aussi l'**espace disque libre**, les programmes au **démarrage**, les mises à jour ou scans antivirus en cours, l'état du disque (un vieux HDD est un classique) et la **température** (ventilateur, poussière). J'agis du plus simple au plus lourd : fermer ou désactiver les programmes inutiles, libérer de l'espace, installer les mises à jour, réparer le système (`DISM` puis `sfc /scannow`), changer un disque ou ajouter de la RAM, et en dernier recours **réinstaller après sauvegarde**. »

### Q2.28 - « Comment identifier ce qui consomme CPU / RAM / disque / réseau ? » ⭐⭐

| Outil | Usage |
|---|---|
| **Gestionnaire des tâches** (`Ctrl+Maj+Échap`) | Vue d'ensemble : processus, performances, démarrage |
| **Moniteur de ressources** (`resmon`) | Détail disque / réseau / mémoire **par processus** |
| **Moniteur de performances** (`perfmon`) | Compteurs sur la durée |
| **Process Explorer** (Sysinternals) | Analyse fine des processus |
| **Observateur d'événements** (`eventvwr.msc`) | Erreurs / avertissements système et applications |

PowerShell : `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5` (5 processus les plus gourmands en CPU).

### Q2.29 - Authentification vs autorisation ⭐⭐

> **Réponse modèle** : « L'**authentification** consiste à prouver **qui on est** (mot de passe, MFA, certificat, badge). L'**autorisation** détermine **ce qu'on a le droit de faire** une fois identifié (permissions, groupes). Exemple : je me connecte à un partage réseau avec succès (authentification OK) mais j'obtiens « Accès refusé » (autorisation manquante). Je m'appuie aussi sur le principe du **moindre privilège** : n'accorder que les droits nécessaires. »

### Q2.30 - Services Windows ⭐⭐

> **Réponse modèle** : « Un service est un programme qui tourne en arrière-plan, sans session ouverte (spooler d'impression, mises à jour…). Je les gère avec `services.msc` : je vois l'**état** (en cours / arrêté), le **type de démarrage** (automatique, automatique différé, manuel, désactivé), les **dépendances** et le compte utilisé. En ligne de commande : `Get-Service`, `Restart-Service nom`, `net stop / net start`, `sc query`. Si un service ne démarre pas, je regarde l'**Observateur d'événements** (journal Système), ses dépendances et ses droits. »

### Q2.31 - « L'impression est bloquée / la file d'attente ne se vide pas » ⭐⭐⭐

> **Réponse modèle** : « Je vérifie d'abord que l'imprimante n'est pas en pause / hors connexion et que la bonne imprimante est sélectionnée. Si la file est bloquée, j'annule les travaux ; s'ils restent coincés, je **redémarre le spooler** et je vide son dossier, depuis une invite de commandes en administrateur : »

```bat
net stop spooler
del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
net start spooler
```

> « Ensuite je vérifie le pilote, le port (IP / USB), je fais une page de test et je confirme avec l'utilisateur. »

### Q2.32 - « Outlook / Office ne s'ouvre pas ou ne se connecte pas » ⭐⭐

> **Réponse modèle** : « Je teste d'abord en **mode sans échec** (`outlook.exe /safe`) pour écarter un complément défectueux ; je vérifie la **connexion réseau** et si Outlook n'est pas en mode hors connexion ; je contrôle le compte (mot de passe expiré, MFA, licence). Si ça persiste : **nouveau profil** Outlook, **réparation d'Office** (Applications installées > Modifier > Réparation), mises à jour, et vérification du fichier de données (OST/PST) - l'OST peut être recréé depuis le serveur. »

### Q2.33 - Thin client vs PC classique ⭐⭐

> **Réponse modèle** : « Un **thin client** est un poste léger, avec peu de stockage et de ressources, qui affiche une application ou une session exécutée sur un serveur. **Avantages** : gestion centralisée, peu de données locales (sécurité), pas de réinstallation complexe, **remplacement rapide** en cas de panne - donc moins d'arrêt de production. **Limites** : dépend du réseau et du serveur ; peu adapté aux applications lourdes en local. Le **PC classique** est autonome et plus puissant, mais plus lourd à gérer (image, correctifs, disque). Sur les stations, quand un thin client tombe en panne, je le remplace et la station repart. » *(🧩 Adapte à ce que tu connais réellement des TC640 / TC655.)*

### Q2.34 - « Le PC ne démarre plus / écran bleu » ⭐⭐

> **Réponse modèle** : « J'observe : voyants, bips, message à l'écran ; sur un écran bleu je note le **code d'arrêt**. Je débranche les périphériques et je vérifie l'alimentation. Puis j'essaie le **mode sans échec** ou l'**environnement de récupération (WinRE)** : réparation du démarrage, restauration du système, désinstallation d'une mise à jour récente. Je teste le **disque** (SMART, `chkdsk`) et la **mémoire** (diagnostic mémoire Windows), je regarde les journaux et les **changements récents** (pilote, mise à jour). Si le disque est défaillant, je le remplace et je réinstalle après avoir tenté de sauvegarder les données. »

À savoir - **démarrage de Windows** : POST (matériel) → UEFI/BIOS → Gestionnaire de démarrage Windows → chargeur du système → noyau → services → ouverture de session.

### Q2.35 - « Précautions avant de réinstaller / réimager un poste » ⭐⭐

> **Réponse modèle** : « Je m'assure d'abord que le problème n'est pas matériel ou réseau. Je **sauvegarde les données** de l'utilisateur (ou je vérifie qu'elles sont sur un serveur / cloud), je note les licences et la configuration spécifique, j'obtiens l'accord de l'utilisateur ou du manager, et je choisis un moment qui limite l'impact. Je prends en compte le **chiffrement BitLocker** (clé de récupération). Après l'installation : mises à jour, GPO, antivirus, tests, puis **mise à jour de l'inventaire** et du ticket. »

### Q2.36 - Outils de prise en main à distance ⭐

- **Bureau à distance (RDP)**, port 3389 · **Assistance rapide** (Quick Assist) / Assistance à distance Windows · outils d'entreprise (SCCM / Configuration Manager, Intune, outils de gestion de parc) · pour les tablettes sous Fully Kiosk : **Remote Admin**.
- **Règles** : demander le **consentement** de l'utilisateur, ne jamais lui demander son mot de passe, tracer l'intervention dans le ticket, respecter la confidentialité (RGPD).

### Q2.37 - « Les mises à jour Windows échouent » ⭐

> **Réponse modèle** : « Je lis le **code d'erreur**, je vérifie l'**espace disque**, la connexion (et le serveur de mises à jour d'entreprise), l'état des services `wuauserv` et `bits`, j'utilise l'**utilitaire de résolution des problèmes** Windows Update, puis `DISM /Online /Cleanup-Image /RestoreHealth` suivi de `sfc /scannow`. En dernier recours, installation manuelle du correctif (KB). »

---

## 2.4 Matériel, maintenance préventive et déploiement

### Q2.38 - Firmware, pilote (driver), système d'exploitation : quelle différence ? ⭐⭐

> **Réponse modèle** : « Le **firmware** est le logiciel embarqué dans le matériel (scanner, imprimante, switch, BIOS) qui gère son fonctionnement de base. Le **pilote** est un logiciel installé sur l'OS qui lui permet de communiquer avec un périphérique. Le **système d'exploitation** gère l'ensemble des ressources. Une mise à jour de firmware apporte des corrections, de la sécurité ou des fonctions, mais comporte un **risque** : si elle est interrompue (coupure, câble débranché), l'appareil peut devenir inutilisable. D'où les précautions : alimentation stable, version compatible, **test sur un appareil pilote** avant le déploiement. »

### Q2.39 - « Comment vérifies-tu qu'un scanner fonctionne après une mise à jour de firmware ? » ⭐⭐⭐

> **Réponse modèle** : « Je contrôle que la **version affichée est bien la version cible**, que la **configuration** n'a pas été réinitialisée, puis je fais des **tests de lecture** : plusieurs codes-barres, plusieurs types de codes, et dans l'application réelle. Je consigne le n° de série et la version dans l'inventaire. Si l'un des tests échoue, l'appareil n'est pas remis en production. »

### Q2.40 - « La mise à jour échoue sur un appareil : que fais-tu ? » ⭐⭐

> **Réponse modèle** : « Je ne relance pas à l'aveugle. Je lis le **message d'erreur / le journal**, je vérifie la connexion (USB, câble, alimentation), la compatibilité de version et l'état de l'appareil. J'essaie **une fois** avec un autre port ou câble. Si ça échoue encore, **j'isole l'appareil** (marqué « ne pas utiliser »), je ne le remets pas en production avec une version incohérente, et j'escalade ou je l'envoie en retour fournisseur. Je documente le cas. »

### Q2.41 - « Comment prépares-tu un déploiement sur beaucoup d'appareils sans perturber la production ? » ⭐⭐⭐

> **Réponse modèle** : « Je planifie en trois temps. **Avant** : inventaire et liste des équipements, fenêtre horaire validée avec les managers (hors pic), préparation et étiquetage des appareils, stock tampon de câbles et d'appareils de rechange, test sur **un site ou une station pilote**, plan de retour arrière. **Pendant** : exécution **par lots**, avec une checklist, et validation avec l'opérateur à chaque station. **Après** : suivi des incidents (support renforcé), mise à jour de l'inventaire et de la documentation, retour d'expérience. Pour l'ouverture de **XLI4**, j'ai participé au déploiement des COWs, MC33, TC655, scanners RS5100, radios et imprimantes ZT/ZD, livrés à temps - 🧩 *[précise ta part : préparation, configuration, installation, tests]*. »

| Avant | Pendant | Après |
|---|---|---|
| Inventaire, planning, fenêtre validée | Exécution par lots | Suivi renforcé des incidents |
| Pilote (1–2 stations) | Checklist par station | Inventaire / documentation à jour |
| Stock tampon, plan B | Validation avec l'opérateur | Retour d'expérience (REX) |
| Communication aux managers / leads | Communication d'avancement | Communication de fin |

### Q2.42 - « Quels tests avant de remettre une station en service ? » ⭐⭐

> **Réponse modèle** : « Je teste **de bout en bout** : démarrage du poste, **réseau** (IP, accès à l'application), **authentification**, **scan** (plusieurs codes), **impression** (étiquette lisible), écran et périphériques, puis un **cycle complet du process** avec l'opérateur. Je fais valider par le lead ou l'opérateur, et je mets à jour le ticket et l'inventaire. »

### Q2.43 - Maintenance préventive : que fais-tu et pourquoi ? ⭐⭐⭐

*(Mot-clé de l'offre : « maintenance proactive et préventive », « optimiser la disponibilité ».)*

> **Réponse modèle** : « L'objectif est de **réduire les pannes et d'augmenter la disponibilité** des équipements avant qu'ils ne tombent. Je planifie des **tournées** avec une checklist : nettoyage (poussière, optiques de scanners, têtes d'impression), contrôle des **câbles** et connecteurs (usure, jeu), niveau des **consommables**, tests de fonctionnement, **mises à jour** (firmware, correctifs), remplacement préventif des pièces à durée de vie limitée (batteries), contrôle de la température des locaux techniques. Je consigne chaque intervention et je suis les indicateurs : nombre d'incidents par équipement avant/après. »

| Équipement | Actions préventives (à titre indicatif) |
|---|---|
| Scanners | Nettoyer la fenêtre de lecture, contrôler câble et connecteur, test de lecture |
| Imprimantes d'étiquettes | Nettoyer tête / rouleau / capteurs, contrôler consommables, calibrer |
| Stations (thin client, écran) | Dépoussiérer, contrôler câbles et alimentation, mises à jour |
| Locaux techniques (IDF) | Température, poussière, ventilation, câblage propre, onduleur |
| COW / terminaux mobiles | Batteries, chargeurs, câbles, roulettes, Wi-Fi |

### Q2.44 - COW (ordinateurs sur roues) : que contrôles-tu ? ⭐

> **Réponse modèle** : « Je contrôle l'**alimentation** (batterie du chariot, chargeur, câbles), l'**écran**, le **scanner** et ses câbles, la **connexion Wi-Fi** (signal, roaming), la **mécanique** (roulettes, fixations) et la **sécurité** (câbles qui traînent). Je teste la lecture d'un code, l'accès à l'application, et je consigne l'état. » 🧩 *[Ajoute ce que tu as fait sur la « refonte des COW » si tu y as participé.]*

### Q2.45 - Sondes de température et nettoyage des IDF ⭐⭐

*(Ta mission : « Nous avons installé des sondes de température et nettoyé 26 IDF avant Q4 pour sécuriser le réseau ».)*

> **Réponse modèle** : « Les **IDF** sont les locaux techniques (armoires de brassage intermédiaires) où se trouvent les switchs qui desservent les stations. La **chaleur et la poussière** sont des causes classiques de ralentissements et de pannes. Avant Q4, période de pic où une panne réseau coûte très cher, nous avons nettoyé **26 IDF** et installé des **sondes de température** pour être alertés **avant** la surchauffe. J'ai moi-même 🧩 *[ta part : nettoyage, pose des sondes, relevés, suivi]*. »

**Pour les relances** : température recommandée en salle IT ≈ **18–27 °C** (recommandation ASHRAE) · nettoyage avec du matériel adapté (aspirateur antistatique, air comprimé avec précaution) **sans disperser la poussière dans les équipements**, en respectant les consignes de sécurité du site · contrôle ventilateurs et aérations, rangement du câblage, accès sécurisé · checklist par IDF et suivi des alertes.

### Q2.46 - « Quelles informations notes-tu lors d'un remplacement d'équipement ? » ⭐⭐

> **Réponse modèle** : « **N° de série ancien et nouveau**, emplacement / station, date, **motif** du remplacement, numéro de ticket, technicien, version de firmware / configuration appliquée, **état de l'ancien équipement** (HS → retour fournisseur ou mise au rebut, ou remis en stock après test). Puis je mets à jour l'**inventaire** : c'est ce qui permet de suivre le parc, les garanties et les pannes récurrentes. »

---

## 2.5 Parc, stocks et fournisseurs

*(Trois lignes de l'offre : « Gestion du parc informatique et des stocks », « Assurer la liaison avec des fournisseurs et des prestataires tiers », « Gestion des actifs : inventaire du matériel et des pièces de rechange ».)*

### Q2.47 - « Comment gères-tu un parc informatique et un inventaire ? » ⭐⭐⭐

> **Réponse modèle** : « Gérer un parc, c'est savoir **à tout moment ce qu'on possède, où c'est, dans quel état, et qui l'utilise**, de l'achat jusqu'à la mise au rebut. Pour chaque équipement, je garde : un **identifiant unique** (étiquette / code-barres / n° de série), le modèle, l'**emplacement** (station, zone), le **statut** (en stock, déployé, en réparation, retiré), la version de firmware, la date d'achat et de **garantie**, et l'**historique des interventions**. Je mets l'inventaire à jour **à chaque mouvement** (installation, remplacement, retour) et je le **vérifie physiquement** par des contrôles réguliers pour corriger les écarts. Cela sert à anticiper les renouvellements, justifier les achats, suivre les garanties et repérer les équipements qui tombent souvent en panne. »

**Cycle de vie d'un équipement** : réception → étiquetage et enregistrement → configuration → déploiement → exploitation et maintenance → retrait → recyclage / destruction.

**Relances probables**
- « L'inventaire ne correspond pas à la réalité : que fais-tu ? » → *Je fais un contrôle physique, je rapproche les deux listes, je cherche **pourquoi** il y a un écart (mouvement non enregistré ? équipement déplacé ?) et je corrige le **processus**, pas seulement la ligne.*
- « Quel outil utilises-tu ? » → 🧩 *[ne cite que l'outil que tu as réellement vu ou utilisé ; sinon explique la logique et dis que tu t'adapteras vite à l'outil du site].*

### Q2.48 - « Comment dimensionnes-tu le stock de pièces de rechange ? » ⭐⭐

> **Réponse modèle** : « Je pars de la **consommation réelle** et du **délai de réapprovisionnement**. Formule simple : **point de commande = consommation moyenne par semaine × délai de livraison (en semaines) + stock de sécurité**. Par exemple, si on remplace en moyenne 4 câbles par semaine, que le fournisseur livre en 2 semaines et qu'on garde 4 câbles de sécurité : 4 × 2 + 4 = **12** → on recommande dès qu'on descend à 12. J'ajuste ensuite selon la **criticité** (une pièce peu chère mais qui arrête une station : on en garde plus), le **coût de stockage**, et les **pics** comme Q4. »

*(L'exemple chiffré ci-dessus est purement pédagogique : ne le présente pas comme ton vécu.)*

**À savoir** : suivre les **consommables à durée de conservation limitée** (étiquettes et rubans thermiques, batteries) et appliquer **FIFO** (premier entré, premier sorti) ; ranger et étiqueter les emplacements pour retrouver une pièce rapidement.

### Q2.49 - « Réparer ou remplacer un équipement ? » ⭐⭐

> **Réponse modèle** : « Je compare **coût et impact** : coût de la réparation (pièce + temps) contre coût du remplacement, **âge** et garantie, **fréquence des pannes** passées de cet équipement, et **criticité** (est-ce qu'il arrête la production ?). Quand c'est critique, je **remplace d'abord** par un équipement de stock pour redémarrer vite, puis je diagnostique l'ancien **hors production** : réparation, retour fournisseur sous garantie ou mise au rebut. Si un même équipement tombe en panne plusieurs fois, je remplace plutôt que de répéter la réparation. » *(Voir aussi Q2.9.)*

### Q2.50 - « Comment travailles-tu avec un fournisseur ou un prestataire ? (garantie, RMA) » ⭐⭐⭐

> **Réponse modèle** : « Je prépare un **dossier clair** pour que le fournisseur n'ait pas à me reposer des questions : modèle, n° de série, symptôme précis, **tests déjà faits**, fréquence de la panne, photos ou journaux, et le **n° de ticket**. Je vérifie la **garantie / le contrat** avant. Je demande un **numéro de retour (RMA)** si nécessaire, j'emballe et j'étiquette selon ses consignes, je suis l'expédition, et à la réception je **teste l'équipement de remplacement**, je mets à jour l'inventaire et je ferme la boucle dans le ticket. Je reste factuel et je rappelle les **normes du site** (sécurité, accès, procédures) quand un prestataire intervient. »

| Étape RMA | Ce que je fais |
|---|---|
| 1. Qualifier | Panne confirmée, tests réalisés, garantie vérifiée |
| 2. Demander | Ouvrir la demande (RMA) avec n° de série et description |
| 3. Expédier | Emballage conforme, étiquette, suivi |
| 4. Remplacer | Réception, test, configuration, mise en service |
| 5. Clôturer | Inventaire, ticket, retour d'expérience |

### Q2.51 - « Un fournisseur est en retard, ou la pièce livrée est défectueuse » ⭐⭐

> **Réponse modèle** : « Je **mesure l'impact** (combien de stations ou quelle échéance sont menacées) et je **relance** avec le n° de commande et une date précise. Je cherche des **alternatives** : stock d'un autre site, pièce compatible, autre fournisseur validé. Je prépare un **plan B d'exploitation** (rotation d'équipements, stock tampon) et j'**informe mon manager tôt**, avec les options. Si la pièce est défectueuse : je la mets de côté, je la documente, je demande son remplacement, et j'ajuste mon stock de sécurité pour la suite. »

### Q2.52 - « Que fais-tu d'un équipement en fin de vie ? » ⭐

> **Réponse modèle** : « Avant tout retour ou mise au rebut, je m'assure que les **données sont effacées de façon sécurisée** (ou que le support est détruit) selon la procédure du site, je **retire** l'équipement de l'inventaire et des outils d'administration (domaine, gestion des appareils), et je **trace** l'opération. Les équipements électroniques suivent une **filière de recyclage dédiée (DEEE : déchets d'équipements électriques et électroniques)**, pas la poubelle classique. » 🧩 *[Remplace par la procédure réelle de ton site si tu la connais.]*

---

## 2.6 Tickets, priorités, sécurité et communication

### Q2.53 - Incident, demande de service, problème, changement : quelle différence ? ⭐⭐⭐

*(Vocabulaire ITIL, très souvent attendu.)*

| Terme | Définition | Exemple | Objectif |
|---|---|---|---|
| **Incident** | Interruption ou dégradation **non planifiée** d'un service | Le scanner ne lit plus | Rétablir le service **vite** |
| **Demande de service** | Demande **standard**, prévue | Créer un compte, déplacer une station | Satisfaire la demande |
| **Problème** | **Cause racine** d'un ou plusieurs incidents | Les imprimantes d'une zone se bloquent chaque semaine | Supprimer la cause |
| **Changement** | Modification **planifiée** de l'infrastructure | Mise à jour firmware, migration réseau | Modifier **sans casser**, avec retour arrière |

> **Réponse modèle** : « Un incident, je le **répare** pour rétablir le service ; un problème, j'en cherche la **cause** pour qu'il ne revienne pas ; un changement doit être **évalué, approuvé, planifié et réversible**. Par exemple, une imprimante qui se bloque chaque semaine : chaque panne est un incident, la cause (mauvais pilote, câble, consommable) est le problème, et le correctif déployé sur toutes les imprimantes est un changement. »

### Q2.54 - Niveaux de support N1 / N2 / N3 ⭐⭐

| Niveau | Rôle |
|---|---|
| **N1** | Premier contact : qualification, diagnostic de base, résolution des cas courants, escalade |
| **N2** | Diagnostic approfondi, interventions techniques, configuration |
| **N3** | Experts / ingénieurs : cause racine, correctifs, relation avec les éditeurs et fournisseurs |

> **Réponse modèle** : « Sur site, le technicien est la **main sur le terrain** : il traite les incidents courants et les interventions physiques, et il escalade vers le support à distance ou les ingénieurs quand il faut une expertise ou un accès qu'il n'a pas. Ce qui compte, c'est d'**escalader avec un ticket complet** (voir Q2.10 et Q2.57), pas de transmettre un problème brut. » 🧩 *[Vérifie l'organisation réelle de ton site avant l'entretien.]*

### Q2.55 - SLA et KPI : lesquels connais-tu ? ⭐⭐⭐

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

### Q2.56 - « Deux incidents arrivent en même temps : lequel traites-tu en premier ? » ⭐⭐⭐

> **Réponse modèle** : « **Sécurité d'abord** : s'il y a un danger, c'est la priorité absolue. Sinon, je priorise selon **l'impact × l'urgence**. L'**impact**, c'est le nombre de personnes ou de stations touchées et ce que ça bloque (expéditions, départ de camions). L'**urgence**, c'est le temps avant que ça s'aggrave (heure limite, pic). Par exemple, une ligne entière qui n'imprime plus d'étiquettes passe avant une station isolée qui a un écran qui scintille. Ensuite, je **communique** : je préviens l'autre utilisateur que je suis occupé sur un incident critique, je lui donne un délai réaliste, et si les deux sont critiques, je **demande de l'aide** à mon manager ou à un collègue plutôt que de laisser l'un attendre en silence. »

| | Impact fort | Impact faible |
|---|---|---|
| **Urgence forte** | **P1** : traiter tout de suite | **P2** : planifier vite |
| **Urgence faible** | **P2** : planifier vite | **P3** : planifier normalement |

### Q2.57 - « Comment rédiges-tu un bon ticket ? » ⭐⭐

> **Réponse modèle** : « Un bon ticket doit permettre à **quelqu'un qui n'était pas là** de comprendre et d'agir sans me rappeler : **titre précis**, **description factuelle**, **impact** (qui / combien / quoi est bloqué), **étapes déjà faites** avec leur résultat, **informations techniques** (n° de série, IP, version), **statut** et **prochaine action**. »

```text
Titre      : Station PS-xx - scanner ne lit plus les codes
Impact     : 1 station arrêtée, opérateur redirigé, pas de retard d'expédition à ce stade
Symptôme   : Le scanner s'allume mais ne lit aucun code (test sur 3 codes)
Depuis     : Début de poste
Déjà fait  : Fenêtre de lecture nettoyée (sans effet) ; scanner testé sur une autre station = OK, donc le scanner est bon
Cause      : Câble défectueux (le test avec un câble neuf fonctionne)
Action     : Câble remplacé, 10 codes lus avec succès, station remise en service à hh:mm
Inventaire : Câble HS retiré et marqué, stock mis à jour
```

*(Exemple de forme, pas un cas réel.)*

### Q2.58 - « Que vérifies-tu avant de clore un ticket ? » ⭐⭐

> **Réponse modèle** : « Je ne clos pas parce que le message d'erreur a disparu, mais parce que le **service est réellement rétabli**, **confirmé avec l'utilisateur**. Je vérifie : les **tests** faits, la **cause** identifiée ou documentée, la **solution écrite** dans le ticket (pour les cas futurs), l'**inventaire** mis à jour si du matériel a changé, les **pièces consommées** enregistrées, et s'il faut **ouvrir un ticket « problème »** parce que l'incident est récurrent. »

⚠️ **Intégrité** : ne jamais clore un ticket simplement pour **respecter le SLA** si le problème n'est pas résolu. Si tu dois attendre une pièce ou un fournisseur, utilise le **statut prévu** par le processus et explique pourquoi dans le ticket.

### Q2.59 - « Un SLA est sur le point d'être dépassé : que fais-tu ? » ⭐⭐

> **Réponse modèle** : « Je repère les tickets à risque **tôt**, en triant par temps restant. Je **prioritise**, je **demande de l'aide ou j'escalade avant** l'échéance (pas après), je **préviens l'utilisateur** avec une nouvelle estimation honnête, et je **documente le blocage** (attente de pièce, fournisseur, accès). Si c'est dû à un manque de pièces ou de ressources, je fais ensuite remonter la **cause** pour éviter que ça se reproduise. »

### Q2.60 - « Comment prépares-tu l'intervention d'un prestataire sur le site ? » ⭐⭐

*(Offre : « communiquer clairement les problèmes techniques ainsi que les normes Amazon ».)*

> **Réponse modèle** : « **Avant** : je définis le périmètre précis, je partage les **règles du site** (sécurité, accès, équipements de protection, procédures), je réserve une **fenêtre** hors pic, j'organise l'accès (badge, IDF) et un **accompagnateur**. **Pendant** : je supervise, je vérifie le respect des **normes** (étiquetage des câbles, rangement, sécurité) et je réponds aux questions. **Après** : **tests de recette**, documentation à jour, inventaire, et retour sur la qualité du travail. »

### Q2.61 - « Tu vois un câble endommagé qui traîne dans une allée » ⭐⭐⭐

*(La santé et la sécurité sont citées en premier dans l'offre : questions de ce type probables.)*

> **Réponse modèle** : « **La sécurité passe avant tout.** Je **sécurise la zone** (balisage, signalisation, je fais éviter le passage), je préviens le **responsable de zone** et la **sécurité** du site, et je ne manipule pas un câble de puissance ou un équipement sous tension sans en avoir le droit ni la formation. Ensuite je **remplace ou répare** le câble proprement, je vérifie que le service fonctionne, et je **déclare la situation** selon la procédure du site (presque-accident / danger). Enfin je cherche la **cause** (passage, fixation, longueur) pour proposer une amélioration durable (goulotte, fixation, câble adapté). »

### Q2.62 - Sécurité informatique : les réflexes de base ⭐⭐

| Situation | Bonne réponse |
|---|---|
| **E-mail suspect (phishing)** | Ne pas cliquer, ne pas transférer, **signaler** via le canal officiel ; si l'utilisateur a cliqué : isoler le poste, changer le mot de passe, prévenir la sécurité |
| **Clé USB inconnue** | **Ne pas la brancher** ; la remettre à la sécurité (risque de logiciel malveillant) |
| **Mot de passe partagé** | **Interdit** : un compte par personne pour la traçabilité ; proposer un accès individuel |
| **Appareil perdu ou volé** | **Signaler immédiatement**, verrouiller ou effacer à distance si possible, changer les identifiants, ouvrir un ticket |
| **Données personnelles (RGPD)** | N'accéder qu'à ce qui est **nécessaire**, ne pas copier sur un appareil personnel, ne pas partager d'écran contenant des données sensibles |
| **Demande de droits ou d'accès** | Suivre la **procédure d'approbation**, appliquer le **moindre privilège** |

### Q2.63 - « Comment expliques-tu un problème technique à un utilisateur non technique ou à un manager ? » ⭐⭐

*(L'offre : « Vous représenterez le visage de l'informatique ».)*

> **Réponse modèle** : « J'adapte mon langage : je parle d'**impact et de prochaine étape**, pas de jargon. Je dis ce qui se passe, ce que je fais, **combien de temps** je pense que ça prendra, et ce que l'utilisateur peut faire en attendant. Je **vérifie qu'il a compris**, je tiens parole sur les délais (ou je préviens si ça change), et je reviens vers lui une fois résolu. Pour un manager, je donne en premier **l'impact et la décision attendue**, puis le détail technique s'il le demande. »

**Exemple** : au lieu de « le switch a un port en erreur », dire : « La station est coupée du réseau à cause d'un câble défectueux ; je le remplace maintenant, retour prévu dans 10 minutes. » *(Exemple de formulation, à adapter.)*

---

## 2.7 PowerShell, scripts et gestion du changement

*(Tu as écrit dans ton expérience : « Nous avons créé un script PowerShell pour synchroniser la mise à jour firmware de 10 scanners ». **Attends-toi à ce qu'on te demande de l'expliquer en détail.**)*

### Q2.64 - PowerShell : c'est quoi, et quelle différence avec CMD ? ⭐⭐

> **Réponse modèle** : « PowerShell est un **interpréteur de commandes et un langage de script** basé sur .NET. Ses commandes, les **cmdlets**, suivent la forme *Verbe-Nom* (`Get-Service`, `Restart-Service`). La grande différence avec CMD : le **pipeline transmet des objets**, pas du texte, donc je peux filtrer et trier sur des propriétés (`Get-Service | Where-Object Status -eq 'Stopped'`). Il permet d'**automatiser** des tâches répétitives, de les exécuter sur **plusieurs machines à distance** et de produire des **rapports** (CSV). Pour apprendre une commande : `Get-Help`, `Get-Command`, `Get-Member`. »

**À savoir** : *Windows PowerShell 5.1* est intégré à Windows ; *PowerShell 7* est une version multiplateforme à installer séparément. L'« execution policy » est une **protection contre les erreurs**, pas une vraie barrière de sécurité.

### Q2.65 - « Explique-moi ton script PowerShell de mise à jour firmware » ⭐⭐⭐

> **Réponse modèle** (à adapter à ton vrai script) : « Le **besoin** : mettre à jour le firmware de 10 scanners de façon **synchronisée** plutôt qu'un par un à la main, pour gagner du temps, avoir **la même version partout** et éviter les erreurs de manipulation. Le **principe** : le script lit la liste des appareils, vérifie qu'ils sont **joignables** et relève leur **version actuelle**, lance la mise à jour via 🧩 *[l'outil ou la commande du constructeur]*, attend la fin, **relit la version** pour valider, et écrit un **journal** (appareil, version avant / après, OK ou KO, message d'erreur). Les appareils en échec sont traités à part. **Résultat** : 🧩 *[ex. 10 scanners sur 10 à jour en x minutes au lieu de y ; 0 appareil bloqué]*. »

⚠️ **Honnêteté** : tu as écrit « *Nous* ». Précise **ta part** : 🧩 *[j'ai écrit / testé / exécuté / adapté le script]*. Ne revendique pas des lignes de code que tu ne saurais pas expliquer.

**Relances probables**
- « Pourquoi PowerShell plutôt que de le faire à la main ? » → *Gain de temps, même procédure pour tous, journal exploitable, moins d'erreurs, réutilisable.*
- « Que se passe-t-il si un scanner se déconnecte en pleine mise à jour ? » → *Le script détecte l'échec, journalise, n'enchaîne pas à l'aveugle ; l'appareil est vérifié et repris à part (voir Q2.40).*
- « Comment sais-tu que la mise à jour a réussi ? » → *Relecture de la version et test de lecture (voir Q2.39).*
- « Comment l'as-tu testé ? » → *Sur 1 appareil pilote, puis sur un petit lot, avant les 10 (voir Q2.66).*
- « Comment l'améliorerais-tu ? » → *Paramètres (liste, version cible), meilleure gestion des erreurs, rapport automatique, exécution parallèle (`ForEach-Object -Parallel` sous PowerShell 7), versionnement du script (Git / GitLab).*

### Q2.66 - « Comment vérifies-tu un script avant de le lancer à grande échelle ? » ⭐⭐⭐

> **Réponse modèle** : « Je **relis et comprends** chaque étape. Je le teste sur **un appareil pilote**, jamais directement sur tout le parc. J'utilise `-WhatIf` ou un **mode simulation** quand c'est possible, je mets une **gestion d'erreurs** (`try / catch`) et un **journal** pour savoir exactement ce qui s'est passé. Je limite l'impact : **1 appareil, puis un petit lot, puis le reste**, en m'arrêtant au premier comportement inattendu. Je prévois un **retour arrière** et je fais relire le script par un collègue quand c'est possible. »

### Q2.67 - « Comment identifies-tu les appareils où la mise à jour a échoué ? » ⭐⭐

> **Réponse modèle** : « Je m'appuie sur le **journal** produit par le script : pour chaque appareil, la version **avant**, la version **après** et le statut. Je compare avec la **version cible** : tout appareil dont la version diffère est en échec, même si le script n'a pas signalé d'erreur. Je regarde la **cause** (appareil injoignable, câble, alimentation, version incompatible), je corrige, puis je **relance uniquement les appareils concernés**. À la fin, je **rapproche** le résultat de l'inventaire : 100 % des appareils doivent être à la version cible ou clairement justifiés. »

### Q2.68 - « Comment réalises-tu un changement de façon contrôlée ? » ⭐⭐⭐

*(Exemples : mise à jour firmware, activation d'un VLAN Access, migration SoC.)*

> **Réponse modèle** : « Un changement sur un environnement de production, je le prépare : **objectif et périmètre** clairs, **évaluation des risques**, **accord** des personnes concernées, **fenêtre** adaptée (hors pic), **plan de test**, **communication** préalable, et surtout un **plan de retour arrière** : à partir de quel signal j'annule, et comment je reviens à l'état initial. Je fais d'abord un **pilote**, puis le reste par étapes. Après le changement, je **valide** (tests, retours des utilisateurs), je documente et je fais un point sur ce qui a bien ou mal fonctionné. »

| Avant | Pendant | Après |
|---|---|---|
| Objectif, périmètre, risques | Exécution par étapes | Tests de validation |
| Accord et fenêtre validés | Surveillance, critères d'arrêt | Retour des utilisateurs |
| Plan de test et de retour arrière | Communication d'avancement | Documentation, retour d'expérience |

### Q2.69 - « Quand impliques-tu l'équipe réseau ? Qu'est-ce que tu ne touches pas ? » ⭐⭐

> **Réponse modèle** : « Je traite à mon niveau ce qui relève de mon **périmètre** : câbles, ports physiques, équipements des stations, vérifications de base. J'**implique l'équipe réseau** quand il faut modifier la **configuration d'un switch ou d'un VLAN**, quand le problème touche **plusieurs zones**, quand j'ai prouvé que le **câble, le port et le poste sont bons** mais que le problème reste, ou quand une modification peut avoir un impact large. Je ne fais pas de changement de configuration que je ne **maîtrise pas** ou qui n'est **pas approuvé**. Je transmets un ticket complet avec mes tests (voir Q2.10 et Q2.57). »

⚠️ Rester dans son périmètre n'est **pas** un aveu de faiblesse : c'est de la **responsabilité**. Ajoute toujours : « et j'apprends en suivant l'intervention pour pouvoir traiter ce cas seul la prochaine fois ».

### Q2.70 - Commandes PowerShell utiles et mini-script ⭐⭐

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

## 2.8 Documentation, amélioration continue et tests

*(Trois qualifications de l'offre : « Documentation technique », « Amélioration continue », « Réaliser des essais et des tests sur les équipements utilisateur ».)*

### Q2.71 - « Comment rédiges-tu une procédure claire ? » ⭐⭐⭐

> **Réponse modèle** : « Je pars de **la personne qui va l'utiliser** : quelqu'un qui n'a jamais fait la tâche. Je mets un **objectif**, le **périmètre**, les **prérequis** (outils, accès), puis des **étapes numérotées**, une action par étape, avec le résultat attendu et **que faire en cas d'erreur**. J'ajoute les **consignes de sécurité**, qui contacter, et la **version / date / auteur**. Surtout, je la **fais tester par un collègue** qui ne connaît pas le sujet : s'il bloque, la procédure est à corriger. J'utilise des **captures d'écran** et des **commandes exactes** à copier. »

```text
Titre       : Remplacement d'un scanner sur une station Pack
Objectif    : Remettre la station en service en moins de 10 min
Prérequis   : Scanner de stock testé, câble de rechange
Sécurité    : Station hors tension, zone dégagée
Étapes      : 1. Informer l'opérateur et le lead.  2. Débrancher l'ancien scanner.
              3. Brancher le nouveau.  4. Tester 3 codes dans l'application.
              5. Mettre à jour l'inventaire et le ticket.
Si échec    : Tester sur une autre station ; si OK ailleurs → vérifier câble / port ; sinon escalader
Contact     : Support IT à distance / lead de zone
Version     : v1.0 - date - auteur
```

*(Exemple de structure, adapte-le à tes vraies procédures.)*

### Q2.72 - « Donne un exemple d'amélioration continue que tu as menée » ⭐⭐⭐

*(« Amélioration continue : expérience démontrée dans l'optimisation de processus et de procédures existants ».)*

**Structure à utiliser (5 temps)** : 1. **Constat** d'un problème répété → 2. **Mesure** de la situation de départ → 3. **Analyse** de la cause (5 pourquoi, Pareto) → 4. **Solution** testée sur un petit périmètre → 5. **Mesure** du résultat puis **standardisation** (procédure).

**Candidats dans ton parcours** *(choisis celui que tu peux défendre avec tes vrais chiffres)* :
- Le **script PowerShell** de mise à jour firmware : avant = manuel, appareil par appareil ; après = synchronisé, journal, même version partout.
- Les **sondes de température dans les IDF** : passage du **correctif au préventif** (alerte avant la surchauffe).
- Le **suivi Remote Admin des tablettes** Fire HD 8 sous Fully Kiosk : supervision à distance plutôt qu'intervention physique.
- 🧩 *[Ton expérience en tant qu'associé Pack : une amélioration de poste ou de process que tu as proposée.]*

> **Modèle de réponse** : « J'ai constaté que 🧩 *[problème répété]*. Je l'ai mesuré : 🧩 *[chiffre avant]*. J'ai analysé la cause : 🧩 *[cause]*. J'ai proposé et testé 🧩 *[solution]* sur 🧩 *[petit périmètre]*. Résultat : 🧩 *[chiffre après]*. Ensuite je l'ai **documenté** pour que ça devienne le standard. »

### Q2.73 - « Comment prouves-tu qu'une amélioration a un effet ? » ⭐⭐

> **Réponse modèle** : « Je compare **avant / après** sur le **même périmètre et une période comparable**, avec un indicateur choisi **avant** de commencer (nombre d'incidents, temps de résolution, disponibilité, temps d'intervention). Je vérifie qu'aucun autre changement ne fausse la comparaison, et je suis le résultat **dans la durée** pour voir si le gain tient. Si je n'ai pas de chiffre, je le dis clairement et je mets en place un moyen de le mesurer. »

⚠️ Évite les chiffres que tu ne peux pas justifier. Mieux vaut « environ », avec la méthode de calcul, qu'un chiffre précis inventé.

### Q2.74 - « Comment réalises-tu des essais et des tests sur des équipements utilisateur ? » ⭐⭐

*(Lien avec ta mission : remplacement des Honeywell 1900 par des 1960 ; scanners RS5100 ; TC640 → TC655.)*

> **Réponse modèle** : « Je définis d'abord un **plan de test** : l'objectif, les équipements, les **scénarios** à vérifier et les **critères de réussite**. Pour un nouveau modèle de scanner, par exemple : lecture des **différents types de codes** utilisés sur le site, **codes abîmés ou mal imprimés**, vitesse de lecture, ergonomie, compatibilité avec l'**application** et les **câbles**. Je teste d'abord en **laboratoire**, puis sur **1 ou 2 stations pilotes** pendant un poste réel avec les opérateurs, je note les résultats et leur retour, et je décide **go / no-go**. Je garde une **solution de repli** (l'ancien modèle) pendant les essais. »
