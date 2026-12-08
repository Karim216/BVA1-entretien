# PARTIE 6 - Fiches mémo

## Sommaire

- [6.1 Commandes Windows et réseau](#61-commandes-windows-et-réseau)
- [6.2 Câblage et physique](#62-câblage-et-physique)
- [6.3 Check-lists de dépannage](#63-check-lists-de-dépannage)
- [6.4 Récapitulatif ITIL](#64-récapitulatif-itil)
- [6.5 Flash-cards (à réviser en boucle)](#65-flash-cards-à-réviser-en-boucle)

## 6.1 Commandes Windows et réseau

| Commande | À quoi ça sert |
|---|---|
| `ipconfig /all` | Configuration IP complète (IP, masque, passerelle, DNS, DHCP, MAC) |
| `ipconfig /release` puis `/renew` | Libérer puis renouveler le bail DHCP |
| `ipconfig /flushdns` · `/displaydns` | Vider · afficher le cache DNS |
| `ping x` · `ping -t x` · `ping -n 10 x` | Test ICMP · en continu · 10 essais |
| `tracert x` · `pathping x` | Chemin saut par saut · chemin avec statistiques de perte |
| `nslookup nom` | Résolution DNS (on peut préciser le serveur DNS à interroger) |
| `arp -a` | Table ARP (IP ↔ MAC) |
| `netstat -ano` | Connexions et ports en écoute, avec l'identifiant du processus |
| `route print` | Table de routage |
| `getmac` | Adresse MAC |
| `net use` | Lecteurs / partages réseau connectés |
| `whoami /groups` | Groupes de l'utilisateur courant |
| `gpupdate /force` | Forcer l'application des GPO |
| `gpresult /r` | GPO appliquées à l'utilisateur / l'ordinateur |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Réparer l'image Windows (**avant** SFC) |
| `sfc /scannow` | Vérifier et réparer les fichiers système |
| `chkdsk C: /f` | Vérifier le disque (demande un redémarrage) |
| `systeminfo` | Version de Windows, correctifs, dernier démarrage |
| `tasklist` · `taskkill /PID x /F` | Lister · arrêter un processus |
| `shutdown /r /t 0` | Redémarrer immédiatement |
| `nltest /dsgetdc:domaine` | Vérifier qu'un contrôleur de domaine est joignable |
| `w32tm /query /status` | État de la synchronisation horaire (important pour Kerberos) |
| `Test-NetConnection x -Port 443` | Tester un port TCP (PowerShell) |

**Consoles utiles** : `eventvwr.msc` (événements) · `services.msc` · `devmgmt.msc` (périphériques) · `diskmgmt.msc` (disques) · `compmgmt.msc` · `taskschd.msc` (tâches planifiées) · `lusrmgr.msc` (comptes locaux) · `perfmon` · `resmon` · `msinfo32` · `mstsc` (bureau à distance) · `Win + R` (Exécuter).

## 6.2 Câblage et physique

| Sujet | À retenir |
|---|---|
| **Longueur maximale (cuivre Ethernet)** | **100 m** (en câblage structuré : 90 m de câble fixe + 10 m de cordons de brassage) |
| **Catégories** | Cat5e : 1 Gbit/s · Cat6 : 1 Gbit/s (10 Gbit/s sur ≈ 55 m) · Cat6a : 10 Gbit/s sur 100 m |
| **Connecteur** | RJ45, 8 fils en 4 paires ; normes de câblage **T568A / T568B** (une seule norme des deux côtés) |
| **Câble droit / croisé** | Droit : équipement ↔ switch ; croisé : surtout historique, la plupart des équipements récents s'adaptent seuls (Auto-MDIX) |
| **Fibre multimode** | Courtes distances (bâtiment, campus), gaine souvent orange ou turquoise |
| **Fibre monomode** | Longues distances, gaine souvent jaune |
| **PoE** | 802.3af ≈ 15,4 W · 802.3at ≈ 30 W · 802.3bt jusqu'à ≈ 60–90 W |
| **Causes de panne de câble** | Connecteur abîmé, câble écrasé ou plié, paire coupée, longueur excessive, mauvaise sertissure, interférences |

**Ordre des fils T568B (broches 1 à 8)** : blanc-orange · orange · blanc-vert · bleu · blanc-bleu · vert · blanc-marron · marron.

## 6.3 Check-lists de dépannage

**Poste sans réseau**
1. Voyants de lien et d'activité · 2. Autre câble, autre port · 3. `ipconfig /all` (IP valide ? 169.254 ?) · 4. Ping de la **passerelle** · 5. Ping d'une adresse **au-delà** de la passerelle (selon ce qui est autorisé) · 6. Ping par **nom** (DNS) · 7. Test du **port de l'application** · 8. Autre poste sur le même port ? · 9. **Escalade** avec les résultats.

**Imprimante d'étiquettes**
1. Alimentation et voyants · 2. Capot fermé, **étiquettes / ruban** en place · 3. **Calibrage** · 4. Connexion (USB ou réseau : IP, ping, port 9100) · 5. **File d'attente / spooler** · 6. Pilote et port · 7. Impression de l'**étiquette de configuration** (selon le modèle) · 8. Qualité : tête propre, densité, vitesse.

**Scanner**
1. Voyant / faisceau · 2. **Câble et connecteur** · 3. Test sur **une autre station** · 4. **Fenêtre** propre, code lisible · 5. **Configuration** (profil, préfixe / suffixe) · 6. Version de **firmware** · 7. Remplacement par un scanner testé.

**PC lent** : Gestionnaire des tâches → espace disque → démarrage → mises à jour / antivirus → disque (SMART) → température → `DISM` + `sfc` → matériel → réinstallation (après sauvegarde). *(Q2.27)*

**Connexion impossible** : identifiant et verrouillage → mot de passe / MFA → réseau et DNS → heure (Kerberos) → compte AD (désactivé, expiré, verrouillé) → GPO / droits → journaux (4625, 4740). *(Q1.10)*

## 6.4 Récapitulatif ITIL

| Notion | En une phrase |
|---|---|
| **Service Desk** | Point de contact unique des utilisateurs |
| **Gestion des incidents** | Rétablir le service au plus vite |
| **Gestion des problèmes** | Trouver et traiter la cause racine |
| **Gestion des changements** | Modifier l'infrastructure de façon contrôlée et réversible |
| **Gestion des demandes** | Traiter les demandes standard |
| **Gestion des actifs et des configurations** | Savoir ce qu'on possède et comment c'est relié (CMDB = base de données des éléments de configuration) |
| **Base de connaissances** | Solutions documentées et réutilisables |
| **SLA** | Engagement de niveau de service envers l'utilisateur |
| **Priorité** | Impact × urgence |

## 6.5 Flash-cards (à réviser en boucle)

| Question | Réponse |
|---|---|
| Port HTTP / HTTPS | 80 / 443 |
| Port SSH / Telnet | 22 / 23 (Telnet non chiffré) |
| Port DNS | 53 (UDP **et** TCP) |
| Ports DHCP | UDP 67 (serveur) / 68 (client) |
| Port RDP | 3389 |
| Port SMB | 445 |
| Port LDAP / LDAPS | 389 / 636 |
| Port Kerberos | 88 |
| Port NTP | UDP 123 |
| Port SNMP | UDP 161 (agent) / 162 (alertes) |
| Port SMTP / IMAP / POP3 | 25 / 143 / 110 |
| Port FTP (commande) | 21 |
| Port TFTP | UDP 69 |
| Port impression Zebra (RAW) | TCP 9100 |
| Couche du switch / du routeur / du hub | 2 / 3 / 1 |
| Étapes DHCP | **D**iscover, **O**ffer, **R**equest, **A**cknowledge |
| Adresse APIPA | 169.254.0.0/16 |
| Plages privées (RFC 1918) | 10.0.0.0/8 · 172.16.0.0/12 · 192.168.0.0/16 |
| /24 · /25 · /26 | 254 · 126 · 62 hôtes |
| /27 · /28 · /29 · /30 | 30 · 14 · 6 · 2 hôtes |
| Taille d'une adresse MAC / IPv4 / IPv6 | 48 / 32 / 128 bits |
| ARP sert à… | Retrouver la **MAC** d'une **IP** sur le réseau local |
| NAT sert à… | Traduire des adresses privées vers des adresses publiques |
| Plage des identifiants VLAN | 1 à 4094 (802.1Q) |
| 802.1X | Authentification d'accès au port réseau |
| STP / RSTP | 802.1D / 802.1w : évite les boucles de niveau 2 |
| Ordre d'application des GPO | **LSDOU** : Local, Site, Domaine, Unité d'organisation |
| Tolérance d'horloge Kerberos | ≈ 5 minutes |
| Événements Windows | 4624 connexion réussie · 4625 échec · 4740 verrouillage |
| Réparer Windows | **DISM** d'abord, puis **sfc /scannow** |
| RAID 1 / RAID 5 / RAID 0 | Miroir / parité (1 disque de tolérance, 3 disques minimum) / aucune tolérance |
| Règle de sauvegarde 3-2-1 | 3 copies · 2 supports · 1 hors site |
| Wi-Fi 2,4 GHz / 5 GHz | Plus de portée, plus d'interférences / plus rapide, moins de portée |
| MTTR / FCR / MTBF | Temps de résolution / résolu au 1er contact / temps entre pannes |
| Incident / problème / changement | Panne à rétablir / cause à traiter / modification planifiée |
| Longueur max d'un câble cuivre | 100 m |
| PoE af / at / bt | ≈ 15 W / 30 W / 60–90 W |
| Ctrl + Maj + Échap | Gestionnaire des tâches |
