# PARTIE 1 - Questions techniques les plus rapportées

> Ces thèmes reviennent dans les témoignages de candidats Amazon IT Support : **OSI, DHCP (+ DORA), DNS, ports TCP/UDP, VLAN, STP/routage, « un utilisateur ne peut pas se connecter », Windows / Linux / Active Directory, Excel, SQL.** Plusieurs candidats précisent : *les questions techniques sont « faciles » si tu connais les bases, mais ne récite pas une définition - explique en profondeur et donne un exemple.*

## Sommaire

- [Q1.1 - Explique-moi le modèle OSI](#q11---explique-moi-le-modèle-osi-)
- [Q1.2 - Modèle TCP/IP, TCP vs UDP](#q12---modèle-tcpip-tcp-vs-udp-)
- [Q1.3 - C'est quoi DHCP ? Comment ça marche (DORA) ?](#q13---cest-quoi-dhcp--comment-ça-marche-dora--)
- [Q1.4 - C'est quoi DNS ? Comment ça marche ?](#q14---cest-quoi-dns--comment-ça-marche--)
- [Q1.5 - Cite des ports courants (TCP ou UDP ?)](#q15---cite-des-ports-courants-tcp-ou-udp--)
- [Q1.6 - IPv4 vs IPv6 : tableau comparatif](#q16---ipv4-vs-ipv6--tableau-comparatif)
- [Q1.7 - C'est quoi un VLAN ? Quels avantages ?](#q17---cest-quoi-un-vlan--quels-avantages--)
- [Q1.8 - C'est quoi le Spanning Tree (STP) ?](#q18---cest-quoi-le-spanning-tree-stp--)
- [Q1.9 - « Un utilisateur ne peut pas se connecter : comment tu identifies le problème ? »](#q110----un-utilisateur-ne-peut-pas-se-connecter--comment-tu-identifies-le-problème---)
- [Q1.10 - Linux : quelques commandes de base](#q112---linux--quelques-commandes-de-base-)
- [Q1.11 - Excel : quel est ton niveau ?](#q113---excel--quel-est-ton-niveau--)
- [Q1.12 - SQL : les commandes de base](#q114---sql--les-commandes-de-base-)
- [Q1.13 - « Que se passe-t-il quand je tape amazon.fr dans mon navigateur ? »](#q115----que-se-passe-t-il-quand-je-tape-amazonfr-dans-mon-navigateur---)

## Q1.1 - Explique-moi le modèle OSI

> **Réponse modèle** : « Le modèle OSI décrit en 7 couches comment les données circulent d'une application à une autre à travers un réseau. De haut en bas : **7 Application** (HTTP, DNS, SMTP…), **6 Présentation** (format, chiffrement, compression), **5 Session** (ouverture et maintien du dialogue), **4 Transport** (TCP/UDP, ports, fiabilité), **3 Réseau** (adresses IP, routage), **2 Liaison de données** (adresses MAC, trames, switchs, VLAN) et **1 Physique** (câbles, signaux, prises). Chaque couche encapsule les données de la couche du dessus. Pour moi, il sert surtout à **dépanner** : je pars du bas. Le câble est-il branché et le voyant allumé (couche 1) ? Le port est-il dans le bon VLAN (couche 2) ? IP, masque et passerelle sont-ils corrects (couche 3) ? Le port n'est-il pas bloqué (couche 4) ? L'application répond-elle (couche 7) ? »

| N° | Couche | Rôle | Unité de données | Exemples | Équipements |
|---|---|---|---|---|---|
| 7 | Application | Interface entre l'application et le réseau | Données | HTTP/HTTPS, DNS, DHCP, SMTP, FTP, SSH, RDP | Proxy, pare-feu applicatif |
| 6 | Présentation | Format, chiffrement, compression | Données | TLS/SSL (selon les auteurs), JPEG, ASCII | - |
| 5 | Session | Ouvre, maintient, ferme les sessions | Données | NetBIOS, RPC | - |
| 4 | Transport | Segmentation, ports, fiabilité | Segment (TCP) / Datagramme (UDP) | TCP, UDP | Pare-feu (filtrage par port) |
| 3 | Réseau | Adressage logique, routage | Paquet | IP, ICMP, OSPF | Routeur, switch de niveau 3 |
| 2 | Liaison de données | Adresses MAC, trames, accès au média | Trame | Ethernet, 802.1Q (VLAN), STP, Wi-Fi (ARP entre 2 et 3) | Switch, point d'accès, carte réseau |
| 1 | Physique | Transmission des bits | Bit | Câble cuivre RJ45, fibre, ondes radio | Câbles, prises, hub |

**Mnémotechnique (de 7 à 1)** : « **A**lors **P**ierre, **S**ais-**T**u **R**éparer **L**es **P**annes ? » → Application, Présentation, Session, Transport, Réseau, Liaison, Physique.
(Version anglaise de 1 à 7 : *Please Do Not Throw Sausage Pizza Away*.)

**Dépannage par couche (à citer)** :

| Couche | Question à se poser | Test |
|---|---|---|
| 1 | Câble, prise, alimentation, voyant de lien ? | Voyants, autre câble, autre port |
| 2 | Bon VLAN ? Port actif ? Conflit ou boucle ? | État du port, VLAN, `arp -a` |
| 3 | IP, masque, passerelle corrects ? | `ipconfig /all`, `ping` |
| 4 | Port filtré ? Service à l'écoute ? | `Test-NetConnection -Port`, `netstat -ano` |
| 7 | Application / service / compte OK ? | Message d'erreur, journaux, autre compte |

**Lien avec ton vécu** : recâbler 72 stations = couche 1 · activer des ports en VLAN Access (SoC Phase 2) = couche 2 · vérifier l'IP/DHCP d'un équipement = couche 3.

**Relances probables** : « À quelle couche travaille un switch ? un routeur ? un pare-feu ? » → switch **L2** (les switchs L3 font aussi du routage), routeur **L3**, pare-feu **L3/L4** (et L7 pour les pare-feux nouvelle génération). « Où se situe ARP ? » → entre L2 et L3 (il associe une IP à une adresse MAC). « Le ping utilise quoi ? » → **ICMP**, couche 3.

---

## Q1.2 - Modèle TCP/IP, TCP vs UDP

> **Réponse modèle** : « Le modèle TCP/IP est la version pratique du modèle OSI, en 4 couches : **Accès réseau** (OSI 1–2), **Internet** (IP, OSI 3), **Transport** (TCP/UDP, OSI 4) et **Application** (OSI 5–7). Au niveau transport, **TCP** est orienté connexion et fiable. On l'utilise pour le web, SSH, les mails, RDP. **UDP** est sans connexion et sans garantie, mais plus léger et plus rapide : DNS (requêtes classiques), DHCP, NTP, SNMP, voix/vidéo. »

| | TCP | UDP |
|---|---|---|
| Connexion | Oui (handshake SYN → SYN-ACK → ACK) | Non |
| Fiabilité / ordre | Garantis (accusés, retransmission) | Non garantis |
| Vitesse / overhead | Plus lourd, plus lent | Plus léger, plus rapide |
| Exemples | HTTP/HTTPS, SSH, SMTP, RDP, FTP | DNS, DHCP, NTP, SNMP, VoIP, streaming |

**Relances** : « Comment une connexion TCP se termine-t-elle ? » → échange FIN/ACK (ou RST pour une coupure brutale). « Pourquoi le DNS utilise-t-il UDP ? » → requêtes courtes et rapides ; **TCP est utilisé** pour les réponses volumineuses et les transferts de zone.

---

## Q1.3 - C'est quoi DHCP ? Comment ça marche (DORA) ?

> **Réponse modèle** : « DHCP (Dynamic Host Configuration Protocol) attribue automatiquement la configuration IP aux équipements : adresse IP, masque, passerelle par défaut, serveurs DNS, et une durée de bail. Il fonctionne en UDP, ports **67 côté serveur et 68 côté client**. Le processus s'appelle **DORA** : 1) **Discover** - le client, qui n'a pas d'IP, diffuse en broadcast « y a-t-il un serveur DHCP ? » ; 2) **Offer** - un serveur propose une adresse et des paramètres ; 3) **Request** - le client demande officiellement cette offre, toujours en broadcast ; 4) **Acknowledge** - le serveur confirme le bail et le client configure son interface. Le bail est renouvelé automatiquement à environ 50 % de sa durée. Si le serveur est dans un autre sous-réseau ou VLAN, un **relais DHCP** (`ip helper-address` sur le routeur / switch L3) transmet la requête, car le broadcast ne traverse pas les routeurs. »

| Étape | Qui → qui | Contenu |
|---|---|---|
| **D**iscover | Client → broadcast (0.0.0.0 → 255.255.255.255, UDP 68 → 67) | « Je cherche un serveur DHCP » |
| **O**ffer | Serveur → client | IP proposée, masque, passerelle, DNS, durée de bail |
| **R**equest | Client → broadcast | « J'accepte cette offre » (les autres serveurs savent qu'ils n'ont pas été retenus) |
| **A**cknowledge | Serveur → client | Bail confirmé, le client applique la configuration |

**À retenir**
- **Scope (étendue)** = plage d'adresses distribuables · **exclusion** = adresses réservées · **réservation** = IP fixe attribuée à une adresse MAC donnée (idéal pour imprimantes / équipements) · **bail** = durée de validité.
- **Renouvellement** : à **50 %** du bail (T1) en unicast vers le même serveur, à **87,5 %** (T2) en broadcast vers n'importe quel serveur.
- **APIPA** : sans réponse DHCP, Windows s'attribue une adresse **169.254.x.x** (réseau 169.254.0.0/16) → **signe d'un bail non obtenu** (câble / port / VLAN, serveur DHCP, relais, étendue pleine).
- Commandes : `ipconfig /all` (IP, serveur DHCP, dates du bail), `ipconfig /release`, `ipconfig /renew`.
- **Faux serveur DHCP (« rogue »)** : un équipement non autorisé distribue de mauvaises adresses → utilisateurs qui perdent le réseau de façon incohérente.

**Relances probables** : « Différence IP statique / DHCP ? » · « Que se passe-t-il si deux serveurs DHCP répondent ? » (le client prend généralement la première offre reçue) · « Un poste est en 169.254.x.x, que fais-tu ? » (voir Q2.19).

---

## Q1.4 - C'est quoi DNS ? Comment ça marche ?

> **Réponse modèle** : « Le DNS est l'annuaire du réseau : il traduit un nom (www.amazon.fr) en adresse IP. Quand un poste a besoin d'un nom, il regarde d'abord son cache local et le fichier hosts, sinon il interroge son **serveur DNS** (fourni par le DHCP). Si ce serveur ne connaît pas la réponse, il interroge de proche en proche les **serveurs racine**, puis ceux du **TLD** (.fr), puis le **serveur faisant autorité** pour le domaine, et met la réponse en cache pendant la durée du **TTL**. Le DNS utilise le port **53**, en **UDP** pour les requêtes classiques et en **TCP** pour les réponses volumineuses et les transferts de zone. En entreprise, il est aussi essentiel pour **Active Directory** : les postes localisent les contrôleurs de domaine grâce à des enregistrements DNS. Si un poste joint une IP mais pas un nom, je pense tout de suite au DNS. »

| Enregistrement | Rôle |
|---|---|
| **A** / **AAAA** | Nom → IPv4 / IPv6 |
| **CNAME** | Alias vers un autre nom |
| **MX** | Serveur de messagerie du domaine |
| **NS** | Serveurs de noms faisant autorité |
| **PTR** | Résolution inverse (IP → nom) |
| **TXT** | Texte libre (SPF, vérifications de domaine) |
| **SRV** | Localisation de services (utilisé par Active Directory) |
| **SOA** | Informations d'autorité sur la zone |

**Commandes** : `nslookup amazon.fr` · `nslookup -type=MX domaine.fr` · `ipconfig /displaydns` · `ipconfig /flushdns` · PowerShell : `Resolve-DnsName amazon.fr` · Linux : `dig`, `host` · fichier `C:\Windows\System32\drivers\etc\hosts`.

**Notions complémentaires** : requête **récursive** (le serveur fait tout le travail pour le client) vs **itérative** (le serveur renvoie vers le suivant) · **forwarder** (redirecteur) · zone **directe / inverse** · cache et TTL.

**Relances probables** : « DNS : TCP ou UDP ? » → **les deux** (UDP par défaut, TCP si réponse volumineuse ou transfert de zone) ⚠️ · « Différence DNS / DHCP ? » → le DHCP donne les paramètres IP, le DNS traduit les noms ; le DHCP indique aux clients **quel serveur DNS** utiliser.

---

## Q1.5 - Cite des ports courants (TCP ou UDP ?)

> **Réponse modèle** : « Un port identifie un service sur une machine, de 0 à 65535 : 0–1023 sont les ports « well-known », 1024–49151 les ports enregistrés, au-delà ce sont des ports dynamiques/éphémères. Les plus courants : **80** HTTP et **443** HTTPS (TCP), **22** SSH (TCP), **53** DNS (UDP et TCP), **67/68** DHCP (UDP), **25** SMTP (TCP), **3389** RDP (TCP), **445** SMB / partages Windows (TCP), **389** LDAP et **636** LDAPS, **123** NTP (UDP), **161** SNMP (UDP). Pour tester un port : `Test-NetConnection serveur -Port 443` ; pour voir ce qui écoute sur ma machine : `netstat -ano`. »

| Port | Protocole | Service |
|---|---|---|
| 22 | TCP | SSH / SFTP |
| 53 | UDP + TCP | DNS |
| 67 / 68 | UDP | DHCP (serveur / client) |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 9100 | TCP | Impression réseau brute (RAW/JetDirect), utilisée par de nombreuses imprimantes d'étiquettes (ex. Zebra) |

**Tester un port** : `Test-NetConnection srv -Port 443` (PowerShell) · `telnet srv 443` (si le client Telnet est installé) · `nc -zv srv 443` (Linux) · `netstat -ano | findstr :443` (qui écoute localement, avec le PID).

**Relance** : « Qu'est-ce qu'un socket ? » → une adresse IP + un port (+ un protocole), ex. `10.0.0.5:443`.

---

## Q1.6 - IPv4 vs IPv6 : tableau comparatif

> **Réponse modèle** : « IPv4 et IPv6 sont deux versions du protocole IP qui permettent d'adresser les équipements et d'acheminer les paquets entre réseaux. IPv4 utilise des adresses de 32 bits, comme `192.168.10.25`, tandis qu'IPv6 utilise 128 bits et une écriture hexadécimale, comme `2001:db8:1::25`. IPv6 offre un espace d'adressage beaucoup plus vaste. Dans les deux cas, le préfixe CIDR (par exemple `/24` ou `/64`) sépare la partie réseau de la partie hôte ; si la destination n'est pas sur le réseau local, le poste envoie le paquet à sa passerelle. Les principales différences pratiques sont la notation, la découverte des voisins, l'attribution des adresses et la gestion du broadcast : IPv6 n'utilise pas de broadcast. »

| Caractéristique | IPv4 | IPv6 |
|---|---|---|
| Taille | 32 bits | 128 bits |
| Écriture | Décimale, 4 octets séparés par des points : `192.168.10.25` | Hexadécimale, 8 groupes séparés par `:` : `2001:0db8:0001:0000:0000:0000:0000:0025` |
| Forme abrégée | Pas de compression | Les zéros en tête peuvent être omis et une suite de groupes nuls peut être remplacée une fois par `::` : `2001:db8:1::25` |
| Sous-réseau | Préfixe CIDR, ex. `/24` (masque `255.255.255.0`) | Préfixe CIDR, ex. `/64` ; pas de masque en notation décimale pointée |
| Adresses privées / locales | RFC 1918 : `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Adresses locales uniques : `fc00::/7` ; link-local automatiquement présentes : `fe80::/10` |
| Attribution courante | Configuration statique ou DHCPv4 | SLAAC, DHCPv6 ou configuration statique |
| Voisins sur le réseau local | ARP associe une IPv4 à une adresse MAC | Neighbor Discovery (NDP, via ICMPv6) |
| Diffusion | Broadcast possible, par exemple `255.255.255.255` | Pas de broadcast ; multicast et anycast sont utilisés |
| NAT | Courant pour partager une IPv4 publique entre plusieurs équipements, notamment à cause du manque d'adresses | Généralement pas nécessaire pour économiser les adresses ; les règles de pare-feu restent indispensables |

**Exemples d'adresses et de passerelles** :
- IPv4 : `192.168.10.25/24`, réseau `192.168.10.0/24`, passerelle `192.168.10.1`.
- IPv6 : `2001:db8:1::25/64`, passerelle possible `fe80::1` (adresse link-local du routeur). `2001:db8::/32` est réservé aux exemples et à la documentation, pas à un usage réel sur Internet.
- En IPv4 comme en IPv6, si la destination n'appartient pas au préfixe local, l'ordinateur transmet le paquet à sa passerelle par défaut, qui le route vers un autre réseau.

**À retenir** : le `/24` IPv4 et le `/64` IPv6 décrivent la longueur du préfixe réseau, pas le nombre d'adresses utilisables. Il ne faut pas chercher d'adresse de broadcast en IPv6. IPv6 ne signifie pas non plus « sans sécurité » : le filtrage par pare-feu reste nécessaire. Pour dépanner, vérifier l'adresse, le préfixe, la passerelle et la connectivité avec `ipconfig /all` (Windows) ou `ip addr` (Linux) ; `ping` et `ping -6` permettent de tester la connectivité IPv4 et IPv6.

**Relances probables** : « Une adresse IPv6 peut-elle être abrégée ? » → oui, les zéros en tête des groupes sont omis et une suite de groupes nuls peut être remplacée par `::` une seule fois. « IPv6 a-t-il du broadcast ? » → non, il utilise notamment le multicast. « Le NAT est-il obligatoire en IPv6 ? » → non ; les adresses sont suffisamment nombreuses, mais le pare-feu reste important.

---

## Q1.7 - C'est quoi un VLAN ? Quels avantages ?

> **Réponse modèle** : « Un VLAN est un réseau local virtuel : il permet de découper logiquement un même réseau physique en plusieurs réseaux de niveau 2 indépendants, chacun avec son propre domaine de broadcast. Les avantages : la **sécurité** (j'isole par exemple les équipements de production, les imprimantes et le Wi-Fi invité), la **performance** (moins de broadcast), la **flexibilité** (je regroupe les équipements par fonction plutôt que par emplacement physique) et une **administration** plus simple. Concrètement, sur un switch, un port **access** appartient à un seul VLAN - c'est ce qu'on utilise pour un poste, une imprimante ou un scanner - alors qu'un port **trunk** transporte plusieurs VLAN entre switchs ou vers un routeur, en ajoutant un tag **802.1Q** à la trame (VLAN ID de 1 à 4094). Pour que deux VLAN communiquent, il faut du **routage inter-VLAN** (routeur ou switch L3). Pendant la migration SoC Phase 2, j'ai participé à l'activation de ports en VLAN Access : un port dans le mauvais VLAN, c'est un équipement qui n'obtient pas d'IP ou qui n'accède pas aux bonnes ressources. »

| | Port **access** | Port **trunk** |
|---|---|---|
| Rôle | Relie un équipement final à **un** VLAN | Transporte **plusieurs** VLAN |
| Trames | Non taguées | Taguées 802.1Q (sauf VLAN natif) |
| Branché sur | Poste, imprimante, scanner, thin client | Autre switch, routeur, point d'accès |

⚠️ Sur ta mission SoC, tu as **participé** à l'exécution des MCM : dis « j'ai participé / j'ai exécuté **sous la responsabilité de [nom/rôle]** » - ne dis pas « j'ai fait la migration ».

**Relances probables** : « Un équipement est branché au bon endroit mais n'a pas d'IP : que vérifies-tu ? » → port actif (pas `shutdown`), **bon VLAN**, DHCP/relais pour ce VLAN, câble, état du lien. · « 1 VLAN = ? » → en bonne pratique **1 VLAN = 1 sous-réseau IP** (et 1 étendue DHCP).

---

## Q1.8 - C'est quoi le Spanning Tree (STP) ?

> **Réponse modèle** : « Le Spanning Tree Protocol (802.1D) évite les **boucles** dans un réseau de switchs qui ont des liens redondants. Une trame Ethernet n'a pas de durée de vie (pas de TTL) : sans STP, une boucle crée une **tempête de broadcast** qui sature le réseau et peut le paralyser. Les switchs échangent des **BPDU**, élisent un **root bridge** (celui qui a le plus petit Bridge ID : priorité + adresse MAC), calculent le meilleur chemin vers lui et **bloquent** logiquement les liens redondants. Si un lien tombe, un port bloqué repasse en forwarding. **RSTP (802.1w)** converge beaucoup plus vite. Sur le terrain, on active **PortFast** sur les ports d'accès (postes, imprimantes) et **BPDU Guard** pour couper un port si quelqu'un branche un switch non autorisé. Cas typique : quelqu'un relie deux prises avec un petit switch ou un câble → boucle → toutes les stations de la zone perdent le réseau. »

**À retenir** : rôles de ports - *root port*, *designated port*, *blocked/alternate* · états classiques - blocking → listening → learning → forwarding · RSTP = convergence en quelques secondes (contre 30–50 s pour STP classique).

---

## Q1.9 - « Un utilisateur ne peut pas se connecter : comment tu identifies le problème ? »

*(Question rapportée explicitement dans des témoignages « IT Support Technician ».)*

> **Réponse modèle** : « Je commence par **préciser de quelle connexion on parle** : session Windows, application, Wi-Fi/réseau ou VPN, et quel est le **message d'erreur exact**. Puis je cadre : un seul utilisateur ou plusieurs ? un seul poste ou tous ? Ça marchait avant, et qu'est-ce qui a changé (mot de passe, mise à jour, nouveau poste) ? Ensuite je teste les causes les plus fréquentes : mot de passe erroné ou expiré, majuscules/clavier (AZERTY/QWERTY), **compte verrouillé ou désactivé**, poste hors réseau ou contrôleur de domaine injoignable, **heure du poste décalée** (Kerberos tolère environ 5 minutes d'écart), relation de confiance poste-domaine rompue, profil corrompu, ou groupes/permissions manquants - auquel cas l'authentification réussit mais l'accès est refusé. Je vérifie le statut du compte avec les outils et droits qui me sont délégués, je teste avec un autre poste ou un autre compte pour isoler, et je regarde les journaux (Observateur d'événements : 4625 = échec de connexion, 4740 = compte verrouillé). **Avant toute réinitialisation de mot de passe, je vérifie l'identité** de la personne selon la procédure. Si je suis bloqué, j'escalade avec : compte, poste, message exact, heure, tests réalisés. Enfin je **fais confirmer** par l'utilisateur et je documente dans le ticket. »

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

---

## Q1.10 - Linux : quelques commandes de base

*(Rapporté : « some Linux commands », surtout pour des postes d'ingénieur support ; reste honnête si tu es plus à l'aise sous Windows.)*

> **Réponse modèle** : « Je me débrouille en ligne de commande Linux pour les bases : naviguer (`cd`, `ls`), lire des fichiers et des journaux (`cat`, `tail -f /var/log/...`), chercher (`grep`, `find`), gérer les droits (`chmod`, `chown`), surveiller (`top`, `ps`, `df -h`, `free -h`), le réseau (`ip a`, `ping`, `ss -tulpn`) et les services (`systemctl status`, `journalctl -u`). Je suis plus à l'aise sous Windows, mais je progresse sur Linux. » *(🧩 Garde seulement ce qui est vrai.)*

| Besoin | Commande |
|---|---|
| Où suis-je / lister | `pwd`, `ls -la` |
| Lire un fichier / suivre un log | `cat`, `less`, `tail -f /var/log/syslog` |
| Chercher du texte / un fichier | `grep -i "error" fichier`, `find / -name fichier` |
| Droits / propriétaire | `chmod 755 script.sh`, `chown user:groupe fichier` |
| Processus | `ps aux`, `top` ou `htop`, `kill PID` |
| Disque / mémoire | `df -h`, `du -sh *`, `free -h` |
| Réseau | `ip a`, `ip route`, `ping`, `ss -tulpn`, `curl`, `dig` |
| Services et journaux | `systemctl status / start / stop / restart service`, `journalctl -u service` |
| Droits admin / identité | `sudo commande`, `whoami` |
| Accès à distance | `ssh utilisateur@hôte` |

**Questions fréquentes**
- **`chmod 755`** ? → propriétaire `rwx` (7 = 4+2+1), groupe et autres `r-x` (5 = 4+1).
- **`sudo` vs `su`** ? → `sudo` exécute **une commande** avec les droits d'un autre utilisateur (souvent root) en s'authentifiant avec **son propre** mot de passe, avec traçabilité ; `su` **change d'utilisateur** et demande le mot de passe de l'utilisateur cible.
- **Load average** ? → nombre moyen de processus qui tournent ou attendent, sur 1 / 5 / 15 minutes (`uptime`) ; à comparer au nombre de cœurs.
- **Démarrage de Linux** ? → firmware (BIOS/UEFI, POST) → chargeur d'amorçage (GRUB) → noyau → `systemd` / init → services → connexion.
- **Un service ne démarre pas** ? → `systemctl status svc`, `journalctl -u svc -xe`, vérifier la config, un port déjà utilisé, les droits, l'espace disque.

---

## Q1.11 - Excel : quel est ton niveau ?

*(Rapporté : « Excel capabilities ». ⚠️ Ne te surestime pas : on peut te demander de décrire une formule.)*

> **Réponse modèle** : « J'utilise Excel pour suivre et analyser des données : 🧩 *[exemple réel : suivi d'inventaire d'équipements, liste des scanners remplacés par n° de série, suivi de tickets]*. Je maîtrise les formules courantes - `SI`, `NB.SI`, `SOMME.SI`, `RECHERCHEV` (ou `RECHERCHEX`), `INDEX/EQUIV` —, les **tableaux croisés dynamiques** pour synthétiser (par exemple le nombre de pannes par type d'équipement), les filtres et tris, la **mise en forme conditionnelle** et la suppression des doublons. »

| Français | Anglais | Usage |
|---|---|---|
| `SI` | `IF` | Condition |
| `NB.SI` | `COUNTIF` | Compter selon un critère |
| `SOMME.SI` | `SUMIF` | Additionner selon un critère |
| `RECHERCHEV` / `RECHERCHEX` | `VLOOKUP` / `XLOOKUP` | Retrouver une valeur dans un tableau |
| `INDEX` + `EQUIV` | `INDEX` + `MATCH` | Recherche plus souple |
| `SIERREUR` | `IFERROR` | Masquer / gérer une erreur |
| TCD | Pivot table | Synthèse par catégorie / période |

**Mini-exercices (fréquents en pratique)**
- *Retrouver les doublons dans une colonne de n° de série* → mise en forme conditionnelle > règles de mise en surbrillance > **valeurs en double**, ou `=NB.SI(A:A;A2)>1`.
- *Compter les tickets « Résolu »* → `=NB.SI(C:C;"Résolu")`.
- *Retrouver l'emplacement d'un n° de série dans l'inventaire* → `=RECHERCHEV(A2;Inventaire!A:D;3;FAUX)`.
- *Synthèse des pannes par mois et par type* → **tableau croisé dynamique**.

---

## Q1.12 - SQL : les commandes de base

*(Rapporté : « SQL commands ». **Atout pour toi** : ton parcours de développeur web - optimisation de requêtes SQL sous Doctrine ORM.)*

> **Réponse modèle** : « SQL sert à interroger et manipuler une base de données relationnelle. Les commandes de base : `SELECT` pour lire, `INSERT` pour ajouter, `UPDATE` pour modifier, `DELETE` pour supprimer ; `WHERE` pour filtrer, `ORDER BY` pour trier, `GROUP BY` avec `COUNT/SUM/AVG` pour agréger, et `JOIN` pour relier plusieurs tables. J'ai pratiqué SQL en développement web, notamment pour **optimiser des requêtes** 🧩 *[dis ce que tu as réellement fait : ajout d'index, réduction des données lues, suppression de requêtes en double…]*. En support IT, c'est utile pour interroger un outil de tickets ou d'inventaire. Et je sais qu'un `UPDATE` ou un `DELETE` **sans `WHERE`** touche toutes les lignes : je fais toujours un `SELECT` de contrôle d'abord. »

```sql
-- Tickets ouverts par priorité
SELECT priorite, COUNT(*) AS nb
FROM tickets
WHERE statut = 'Ouvert'
GROUP BY priorite
ORDER BY nb DESC;

-- Tickets avec le nom du demandeur
SELECT t.id, t.titre, u.nom
FROM tickets t
INNER JOIN utilisateurs u ON u.id = t.utilisateur_id
WHERE t.statut = 'Ouvert';
```

**À retenir** : `INNER JOIN` = seulement les lignes présentes des deux côtés · `LEFT JOIN` = toutes les lignes de gauche, même sans correspondance (NULL à droite) · clé primaire (identifiant unique) / clé étrangère (lien vers une autre table) · un **index** accélère les lectures · `HAVING` filtre **après** `GROUP BY` · familles : DML (`SELECT/INSERT/UPDATE/DELETE`), DDL (`CREATE/ALTER/DROP`), DCL (`GRANT/REVOKE`).

---

## Q1.13 - « Que se passe-t-il quand je tape amazon.fr dans mon navigateur ? »

*(Question classique de culture réseau, rapportée dans des témoignages pour un poste Amazon **plus avancé que le tien** (ingénieur support cloud) : à connaître dans les grandes lignes, pas dans les moindres détails.)*

> **Réponse modèle** : « Le navigateur vérifie d'abord ses caches et le fichier hosts, puis le poste fait une **requête DNS** (UDP 53) vers son serveur DNS pour obtenir l'IP. Le serveur n'étant pas dans mon réseau, le poste envoie les paquets à sa **passerelle par défaut** (il trouve sa MAC par ARP) ; les routeurs acheminent ensuite les paquets jusqu'au serveur. Le navigateur ouvre une **connexion TCP** sur le port 443 (SYN, SYN-ACK, ACK), puis une **négociation TLS** (certificat, clés de session) pour chiffrer l'échange. Il envoie ensuite la requête **HTTP GET**, le serveur répond et le navigateur affiche la page. En entreprise, un proxy ou un pare-feu peut s'intercaler. Si ça ne marche pas, je vérifie chaque étape : DNS (`nslookup`), passerelle (`ping`), port 443 (`Test-NetConnection -Port 443`), certificat/heure du poste. »
