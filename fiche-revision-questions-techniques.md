# 📝 Fiche de révision — Questions techniques (Amazon IT Support)

> Condensé de *01-questions-techniques.md* (Q1.1 → Q1.15). Priorité : ⭐⭐⭐ incontournable · ⭐⭐ à connaître · ⭐ notions.

**Méthode** : définition en 1 phrase → fonctionnement → **exemple concret / vécu** → lien avec le **dépannage**. Ne pas réciter, expliquer. Rester honnête sur son niveau : « j'ai **participé** / exécuté sous la responsabilité de… », jamais « j'ai tout fait ». 🧩 N'affirmer que ce qui est vrai (AD, Linux, Excel, SQL).

---

## Q1.1 · Modèle OSI ⭐⭐⭐

💬 7 couches = trajet des données d'une appli à l'autre ; chaque couche **encapsule** celle du dessus. Utilité : **dépanner du bas vers le haut**.

| N° | Couche | Unité | Exemples · équipements | Test de dépannage |
|---|---|---|---|---|
| 7 | Application | Données | HTTP(S), DNS, DHCP, SMTP, SSH, RDP · proxy | Erreur exacte, journaux, autre compte |
| 6-5 | Présentation / Session | Données | Format, chiffrement (TLS selon les auteurs) / NetBIOS, RPC | — |
| 4 | Transport | Segment (TCP) · datagramme (UDP) | TCP, UDP, ports · pare-feu | `Test-NetConnection -Port`, `netstat -ano` |
| 3 | Réseau | Paquet | IP, ICMP, OSPF · routeur, switch L3 | `ipconfig /all`, `ping` |
| 2 | Liaison | Trame | MAC, Ethernet, 802.1Q, STP · switch, point d'accès | Port actif ? bon VLAN ? `arp -a` |
| 1 | Physique | Bit | RJ45, fibre, radio · câbles, hub | Voyants, autre câble / port |

- **Mnémo (7→1)** : « **A**lors **P**ierre, **S**ais-**T**u **R**éparer **L**es **P**annes ? » (EN, 1→7 : *Please Do Not Throw Sausage Pizza Away*).
- **Relances** : switch **L2** (L3 s'il route) · routeur **L3** · pare-feu **L3/L4** (L7 si nouvelle génération) · **ARP** entre L2 et L3 (IP → MAC) · **ping = ICMP** (L3).
- **Vécu** : recâbler 72 stations = L1 · ports VLAN Access (SoC Phase 2) = L2 · vérifier IP/DHCP d'un équipement = L3.

## Q1.2 · TCP/IP — TCP vs UDP ⭐⭐⭐

💬 TCP/IP = version pratique d'OSI en **4 couches** : Accès réseau (OSI 1-2) · Internet/IP (3) · Transport (4) · Application (5-7). Fiabilité → **TCP** ; rapidité / faible latence → **UDP**.

| | TCP | UDP |
|---|---|---|
| Connexion | Oui : **SYN → SYN-ACK → ACK** | Non |
| Fiabilité / ordre | Garantis (accusés, retransmission) | Non garantis |
| Poids | Plus lourd, plus lent | Léger, rapide |
| Usages | HTTP(S), SSH, SMTP, RDP, FTP | DNS (requêtes), DHCP, NTP, SNMP, voix/vidéo |

- Fin de connexion : **FIN/ACK** (RST = coupure brutale).

## Q1.3 · DHCP — DORA ⭐⭐⭐

💬 Attribue automatiquement **IP, masque, passerelle, DNS, durée de bail** — UDP **67** (serveur) / **68** (client).

**D**iscover (client → broadcast) → **O**ffer (serveur propose) → **R**equest (client accepte, en broadcast) → **A**cknowledge (serveur confirme le bail).

- **Renouvellement** : **50 %** du bail (T1, unicast, même serveur) · **87,5 %** (T2, broadcast, n'importe quel serveur).
- **Relais DHCP** (`ip helper-address`) : le broadcast **ne traverse pas** les routeurs.
- **Scope** = plage distribuée · **exclusion** · **réservation** = IP fixe liée à une MAC · **bail** = durée de validité.
- **APIPA 169.254.x.x** = **bail non obtenu** → câble / port / VLAN, serveur DHCP, relais, étendue pleine.
- **Rogue DHCP** = faux serveur → adresses incohérentes. Deux serveurs répondent → 1ʳᵉ offre retenue.
- Cmd : `ipconfig /all` · `ipconfig /release` · `ipconfig /renew`.

## Q1.4 · DNS ⭐⭐⭐

💬 Annuaire du réseau : **nom → IP**. Cache + `hosts` → serveur DNS (donné par le DHCP) → **racine → TLD → serveur faisant autorité** → réponse en cache (**TTL**). Port **53** : **UDP et TCP** (grosses réponses, transferts de zone) ⚠️. Indispensable à **Active Directory**.

- **Enregistrements** : **A/AAAA** nom → IPv4/IPv6 · **CNAME** alias · **MX** messagerie · **NS** serveurs faisant autorité · **PTR** IP → nom · **TXT** SPF… · **SRV** services (AD) · **SOA** autorité de zone.
- **Récursif** (le serveur fait tout) vs **itératif** (renvoie vers le suivant) · forwarder · zone directe / inverse.
- Cmd : `nslookup nom` · `nslookup -type=MX domaine` · `ipconfig /displaydns` · `ipconfig /flushdns` · `Resolve-DnsName` · `dig` / `host` (Linux) · fichier `hosts` (`C:\Windows\System32\drivers\etc\`).
- Réflexe : **IP joignable mais pas le nom → DNS**. DHCP = paramètres IP (dont *quel* DNS) ; DNS = noms.

## Q1.5 · Ports courants ⭐⭐⭐

Plages : **0-1023** well-known · **1024-49151** enregistrés · **49152+** dynamiques. Socket = IP + port (+ protocole), ex. `10.0.0.5:443`.

| Famille | Ports |
|---|---|
| Web | **80** HTTP · **443** HTTPS (TCP) |
| Accès distant (TCP) | **22** SSH/SFTP · 23 Telnet (non chiffré ⚠️) · **3389** RDP · 5985/5986 WinRM |
| Mail (TCP) | **25** SMTP · 587 SMTP soumission · 110 POP3 · 143 IMAP |
| Infra réseau | **53** DNS (UDP+TCP) · **67/68** DHCP (UDP) · 69 TFTP/PXE (UDP) · **123** NTP (UDP) · **161/162** SNMP (UDP) · 514 Syslog (UDP) |
| Windows / AD | **88** Kerberos (TCP/UDP) · 135 RPC (TCP) · 137-139 NetBIOS · **389** LDAP (TCP+UDP) / **636** LDAPS (TCP) · **445** SMB (TCP) |
| Autres (TCP) | 20/21 FTP · **9100** impression RAW/JetDirect (ex. Zebra) |

Tester : `Test-NetConnection srv -Port 443` · `telnet srv 443` · `nc -zv srv 443` (Linux) · `netstat -ano | findstr :443` (qui écoute localement + PID).

## Q1.6 · IP, masque, passerelle, sous-réseaux ⭐⭐⭐

💬 IPv4 = **32 bits**. Le **masque** sépare réseau / hôte : même réseau → envoi direct (**ARP** pour la MAC) ; sinon → **passerelle par défaut**. **Privées (RFC 1918)** : 10.0.0.0/8 · 172.16.0.0/12 · 192.168.0.0/16 → **NAT** pour Internet.

| CIDR | /30 | /29 | /28 | /27 | /26 | /25 | /24 |
|---|---|---|---|---|---|---|---|
| Masque `255.255.255.x` | 252 | 248 | 240 | 224 | 192 | 128 | 0 |
| Taille de bloc | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
| Hôtes utilisables | 2 | 6 | 14 | 30 | 62 | 126 | 254 |

**Hôtes = 2ⁿ − 2** (on retire l'adresse **réseau** et le **broadcast**) · /16 = 65 534 hôtes · bloc = 256 − dernier octet du masque.

- `192.168.10.77/27` → bloc 32 → 0, 32, **64**, 96 → **réseau .64 · broadcast .95 · hôtes .65-.94**.
- `192.168.1.130/26` → bloc 64 → **réseau .128 · broadcast .191 · hôtes .129-.190**.
- **Spéciales** : `127.0.0.1` loopback · `169.254.0.0/16` APIPA · `255.255.255.255` broadcast limité · `0.0.0.0` inconnue / route par défaut.
- **Notions** : **IPv6** 128 bits, link-local `fe80::/10` · **MTU** 1500 · unicast / multicast / broadcast · sous-réseaux différents = domaines de broadcast distincts → il faut un routeur / switch L3.

## Q1.7 · VLAN ⭐⭐⭐

💬 Découpe **logiquement** un réseau physique en plusieurs réseaux **L2** indépendants, chacun avec son **domaine de broadcast**. Bonne pratique : **1 VLAN = 1 sous-réseau IP = 1 étendue DHCP**.

- **Avantages** : **sécurité** (isoler production / imprimantes / Wi-Fi invité) · **performance** (moins de broadcast) · **flexibilité** (par fonction, pas par lieu) · **administration**.

| | Port **access** | Port **trunk** |
|---|---|---|
| Rôle | 1 équipement final, **1** VLAN | **Plusieurs** VLAN |
| Trames | Non taguées | Taguées **802.1Q** (sauf VLAN natif) |
| Branché sur | Poste, imprimante, scanner | Autre switch, routeur, point d'accès |

- VLAN ID **1-4094** · entre VLAN → **routage inter-VLAN** (routeur / switch L3).
- **Équipement sans IP ?** → port actif (pas `shutdown`) · **bon VLAN** · DHCP / relais pour ce VLAN · câble / lien.
- ⚠️ SoC : « j'ai **participé** / exécuté **sous la responsabilité de [nom/rôle]** », pas « j'ai fait la migration ».

## Q1.8 · Spanning Tree (STP) ⭐⭐

- Évite les **boucles L2** : une trame n'a **pas de TTL** → sans STP, **tempête de broadcast** qui paralyse le réseau.
- Les switchs échangent des **BPDU**, élisent le **root bridge** (plus petit **Bridge ID** = priorité + MAC) et **bloquent** les liens redondants (réactivés si un lien tombe).
- États : blocking → listening → learning → forwarding (30-50 s) ; **RSTP (802.1w)** bien plus rapide. STP = **802.1D**.
- **PortFast** (ports d'accès) · **BPDU Guard** (coupe le port si switch non autorisé). Cas typique : deux prises reliées par un câble → boucle → zone sans réseau.

## Q1.9 · Routage ⭐

**Table de routage** ; **statique** (manuel, petits réseaux) ou **dynamique** : **RIP** (vecteur de distance, max 15 sauts, UDP 520) · **OSPF** (état de liens, coût, zone 0 = backbone, standard en entreprise) · **BGP** (entre systèmes autonomes = Internet, TCP 179). Cmd : `route print`, `tracert`. ⚠️ Rester honnête : comprendre les principes suffit.

## Q1.10 · « Un utilisateur ne peut pas se connecter » ⭐⭐⭐

1. **Préciser** : session Windows, appli, Wi-Fi / VPN ? + **message d'erreur exact**.
2. **Cadrer** : un ou plusieurs utilisateurs / postes ? ça marchait avant — qu'est-ce qui a changé ?
3. **Tester** les causes fréquentes (tableau) puis **isoler** : autre poste / autre compte, journaux.
4. **Vérifier l'identité** avant tout reset de mot de passe.
5. **Escalader** si bloqué : compte, poste, message exact, heure, tests faits.
6. **Faire confirmer** par l'utilisateur + **documenter** dans le ticket.

| Symptôme | Cause → action |
|---|---|
| Identifiant / mot de passe incorrect | Saisie, Verr. Maj., AZERTY/QWERTY → reset **après vérif d'identité** |
| Compte verrouillé | Trop de tentatives → déverrouiller **et** chercher la source (ancien mdp sur mobile…) |
| Mot de passe expiré | Politique d'expiration → faire changer |
| Contrôleur de domaine injoignable | Réseau / DNS / VPN → `ipconfig /all`, `ping`, `nslookup`, `nltest /sc_query:domaine` |
| « Relation d'approbation… a échoué » | Mdp machine désynchronisé → `Test-ComputerSecureChannel -Repair` ou rejoindre le domaine |
| Erreurs Kerberos aléatoires | **Heure décalée** (tolérance ≈ **5 min**) → `w32tm /resync` |
| Connexion OK mais « Accès refusé » | **Autorisation** (groupes / permissions) → `whoami /groups`, demande d'accès via la procédure |

- Autres causes : compte **désactivé**, poste hors réseau, profil corrompu.
- **Événements Windows** : **4624** connexion réussie · **4625** échec · **4740** compte verrouillé · **4768 / 4771** Kerberos.

## Q1.11 · Active Directory & GPO ⭐⭐

- **AD** = annuaire Microsoft : objets (utilisateurs, ordinateurs, groupes, imprimantes), **authentification** (Kerberos / NTLM) + **autorisation**. **Forêt > domaines > OU**, **contrôleurs de domaine** répliqués, repose sur le **DNS**.
- **GPO** : paramètres appliqués de façon centralisée. Ordre **LSDOU** (Local → Site → Domaine → OU), la dernière l'emporte sauf **Enforced**. `gpupdate /force` · `gpresult /r` (ou `/h rapport.html`).
- **Authentification** = prouver qui on est ≠ **Autorisation** = ce qu'on a le droit de faire. Ports : LDAP **389** / LDAPS **636** · Kerberos **88**.
- Outils : `dsa.msc` · `gpmc.msc` · `Get-ADUser -Identity jdupont -Properties LockedOut` · `Unlock-ADAccount -Identity jdupont` · `Get-ADGroupMember "Groupe"`.
- Bonus **FSMO** (5 rôles) : *forêt* → Schema Master, Domain Naming Master · *domaine* → RID Master, PDC Emulator, Infrastructure Master.
- 🧩 Dire ce qu'on fait **réellement** dans AD (droits délégués).

## Q1.12 · Linux ⭐⭐

- **Fichiers / logs** : `pwd`, `ls -la`, `cat`, `less`, `tail -f /var/log/syslog`, `grep -i`, `find` · **Droits** : `chmod 755`, `chown user:groupe`, `sudo`, `whoami`.
- **Système** : `ps aux`, `top` / `htop`, `kill PID`, `df -h`, `du -sh *`, `free -h` · **Réseau** : `ip a`, `ip route`, `ping`, `ss -tulpn`, `curl`, `dig`, `ssh user@hôte`.
- **Services** : `systemctl status / start / stop / restart svc` · `journalctl -u svc`.
- `chmod 755` = **rwx** (4+2+1) propriétaire, **r-x** (4+1) groupe et autres.
- **`sudo`** = 1 commande avec les droits d'un autre utilisateur (souvent root), avec **son propre** mot de passe + traçabilité · **`su`** = change d'utilisateur (mot de passe de la **cible**).
- **Load average** (`uptime`) : charge sur 1 / 5 / 15 min, à comparer au nombre de cœurs. **Démarrage** : BIOS/UEFI → GRUB → noyau → `systemd` → services.
- **Service qui ne démarre pas** : `systemctl status`, `journalctl -u svc -xe`, config, port déjà utilisé, droits, espace disque.

## Q1.13 · Excel ⭐⭐

- `SI` (IF) · `NB.SI` (COUNTIF) · `SOMME.SI` (SUMIF) · `RECHERCHEV` / `RECHERCHEX` (VLOOKUP / XLOOKUP) · `INDEX`+`EQUIV` · `SIERREUR` (IFERROR) · **TCD** (tableau croisé dynamique) · mise en forme conditionnelle · suppression des doublons.
- Mini-exos : doublons de n° de série → MFC « valeurs en double » ou `=NB.SI(A:A;A2)>1` · tickets « Résolu » → `=NB.SI(C:C;"Résolu")` · retrouver un n° de série → `=RECHERCHEV(A2;Inventaire!A:D;3;FAUX)` · pannes par mois / type → **TCD**.
- 🧩 Exemple **réel** (inventaire, scanners remplacés, tickets) ; ne pas se surestimer.

## Q1.14 · SQL ⭐⭐

- **DML** `SELECT` / `INSERT` / `UPDATE` / `DELETE` · **DDL** `CREATE` / `ALTER` / `DROP` · **DCL** `GRANT` / `REVOKE`.
- `WHERE` filtre · `ORDER BY` trie · `GROUP BY` + `COUNT/SUM/AVG` agrège · **`HAVING`** filtre **après** `GROUP BY` · `JOIN` : **INNER** = lignes présentes des deux côtés, **LEFT** = toutes celles de gauche (NULL sinon).
- **Clé primaire** = identifiant unique · **clé étrangère** = lien vers une autre table · **index** = lectures plus rapides.
- ⚠️ `UPDATE` / `DELETE` **sans `WHERE`** = toutes les lignes → `SELECT` de contrôle d'abord.
- Atout : optimisation de requêtes (Doctrine ORM) → 🧩 dire ce qui a réellement été fait.

## Q1.15 · « Que se passe-t-il quand je tape amazon.fr ? » ⭐⭐

Caches + `hosts` → **requête DNS** (UDP 53) → IP → hors réseau local : **passerelle** (MAC via **ARP**) puis routeurs → **TCP 443** (SYN, SYN-ACK, ACK) → **négociation TLS** (certificat, clés de session) → **HTTP GET** → réponse → affichage (proxy / pare-feu possibles).

Si échec, tester chaque étape : `nslookup` → `ping` passerelle → `Test-NetConnection -Port 443` → certificat / **heure du poste**.

---

## ⚡ Pièges à ne pas rater

- **DNS = UDP et TCP** · **169.254.x.x** = pas de bail DHCP (≠ problème DNS).
- Le **broadcast ne traverse pas les routeurs** → relais DHCP · **1 VLAN = 1 sous-réseau**.
- **Kerberos** : 5 min d'écart d'heure maximum.
- **Vérifier l'identité** avant un reset · authentification ≠ autorisation.
- `UPDATE` / `DELETE` sans `WHERE` = toutes les lignes touchées.
- Dépanner **de la couche 1 vers la 7**, puis **documenter** dans le ticket.

## 🎯 Auto-test (sans regarder)

7 couches (7→1) + équipements · DORA + T1/T2 · `/27` : combien d'hôtes ? réseau / broadcast de `192.168.10.77/27` ? · ports 22, 53, 67/68, 88, 389, 443, 445, 3389 · access vs trunk · LSDOU · FSMO · événements 4624 / 4625 / 4740 · étapes de « amazon.fr ».
