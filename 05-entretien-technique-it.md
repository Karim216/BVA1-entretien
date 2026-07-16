# Module 5 - Entretien technique IT (2 h)

## Ce qu'ils testent vraiment
Rassure-toi tout de suite : **ils ne testent pas ton niveau d'expert.** Pour un poste d'IT Helper, ce qui compte c'est :
- ta logique de raisonnement face à un problème,
- ta capacité à poser les bonnes questions,
- ton honnêteté quand tu ne sais pas ("je ne connais pas cette procédure précise, mais voilà comment je m'y prendrais pour trouver la réponse"),
- tes bases, pas ton expertise.

Ce module couvre : Hardware → Windows → Réseau → Diagnostic (le plus important) → Ticketing.

---

## 1. Hardware

| Composant | Définition simple | Réflexe diagnostic |
|---|---|---|
| **RAM** | Mémoire volatile qui stocke temporairement les données/programmes en cours d'utilisation. Se vide à l'extinction. | Bips au démarrage ou écran noir → vérifier que les barrettes sont bien insérées. |
| **SSD** | Stockage sur puces mémoire flash, rapide, sans pièce mécanique, silencieux. | Démarrage lent malgré un SSD → vérifier l'espace disque restant, les processus au démarrage. |
| **HDD** | Stockage sur disque magnétique rotatif, plus lent, plus fragile aux chocs, moins cher au Go. | Bruits inhabituels (cliquetis) → signe d'usure, sauvegarder en priorité. |
| **CPU** | Le "cerveau" de la machine, exécute les instructions. | Ralentissements/redémarrages → suspecter une surchauffe. |
| **BIOS/UEFI** | Micrologiciel qui démarre la machine avant l'OS, gère le matériel de bas niveau et l'ordre de démarrage. | PC qui ne boot pas sur le bon disque → vérifier l'ordre de démarrage dans le BIOS. |
| **Carte mère** | Composant central qui relie CPU, RAM, stockage, alimentation entre eux. | Aucune réaction à l'allumage → suspecter alimentation ou carte mère avant tout le reste. |
| **Ventilateur / refroidissement** | Évite la surchauffe des composants. | Coupures aléatoires ou ralentissement (throttling) → vérifier la poussière et la ventilation. |
| **Écran** | Périphérique d'affichage (connectique HDMI, DisplayPort, VGA...). | Pas d'image → vérifier câble, source d'entrée sélectionnée, luminosité. |
| **Imprimante** | Périphérique d'impression. | Pannes fréquentes : bourrage papier, cartouche/toner vide, pilote obsolète, file d'attente bloquée. |
| **Scanner** | Périphérique de numérisation, souvent intégré à une imprimante multifonction. | Pannes fréquentes : connexion USB/réseau, pilote, logiciel de numérisation. |

---

## 2. Windows

| Notion | Définition simple | Usage typique |
|---|---|---|
| **Drivers (pilotes)** | Logiciels qui permettent à l'OS de communiquer avec un composant matériel. | Un pilote absent ou obsolète = périphérique qui ne fonctionne pas correctement. |
| **Gestionnaire de périphériques** | Liste tout le matériel détecté par Windows. | Un triangle jaune sur un élément = problème de pilote à investiguer. |
| **CMD (invite de commandes)** | Interface en ligne de commande classique de Windows. | Commandes utiles : `ipconfig`, `ping`, `tracert`. |
| **PowerShell** | Interface en ligne de commande plus puissante, orientée scripts et automatisation. | Remplace progressivement CMD pour les tâches d'administration. |
| **Services** | Programmes qui tournent en arrière-plan (ex : le spouleur d'impression). | Un service arrêté peut expliquer une panne (ex : imprimante invisible car le service Spouleur est arrêté). |
| **Event Viewer (Observateur d'événements)** | Journal des événements et erreurs système. | Utile pour comprendre pourquoi un PC a planté ou redémarré de façon inattendue. |

---

## 3. Réseau

| Notion | Définition simple |
|---|---|
| **IP** | Adresse qui identifie un appareil sur un réseau. |
| **DHCP** | Service qui attribue automatiquement une adresse IP aux appareils du réseau. |
| **DNS** | Service qui traduit un nom de domaine (ex : google.com) en adresse IP. |
| **Gateway (passerelle)** | L'appareil (souvent le routeur) qui permet de sortir du réseau local vers l'extérieur. |
| **Switch** | Équipement qui relie plusieurs appareils sur un même réseau local et fait transiter les données entre eux. |
| **Ping** | Commande qui teste si un appareil répond sur le réseau et mesure le temps de réponse. |
| **Tracert (traceroute)** | Commande qui montre le chemin (les étapes/routeurs) emprunté par les données jusqu'à une destination - utile pour localiser où ça bloque. |

---

## 4. Diagnostic - le plus important

### La méthode générale (à réciter dans ta tête à chaque cas pratique)
1. **Écouter / observer** : que se passe-t-il exactement, depuis quand, y a-t-il un message d'erreur précis ?
2. **Reproduire** le problème si possible.
3. **Isoler** : matériel ou logiciel ? Local ou réseau ? Un seul poste concerné ou plusieurs ?
4. **Vérifier le plus simple d'abord** (câble branché, redémarrage) avant de partir sur des hypothèses complexes.
5. **Corriger, tester, documenter** le ticket.

> En entretien, si on te pose un cas pratique, **verbalise ce raisonnement à voix haute**, étape par étape. C'est exactement ce qu'ils veulent entendre - plus que la bonne réponse instantanée.

### Cas pratiques types

**Le PC ne démarre plus.**
Distingue trois cas : aucune réaction (alimentation/carte mère), démarre mais pas d'affichage (écran/carte graphique), bips au démarrage (souvent la RAM).
→ Étapes : vérifier l'alimentation et les câbles, écouter les bips éventuels, tester sur un autre écran, réenclencher la barrette de RAM.

**Une imprimante ne fonctionne plus.**
→ Étapes : vérifier qu'elle est allumée et connectée, vérifier le service Spouleur d'impression, vérifier la file d'attente, vérifier le pilote, lancer une impression de test.

**Le scanner ne lit plus.**
→ Étapes : vérifier la connexion (USB/réseau), le pilote, le logiciel de numérisation, tester avec un autre document ou format.

**Le badge ne passe plus.**
→ Distinguer un problème de badge (démagnétisé, données) d'un problème de lecteur, ou encore un droit d'accès pas synchronisé côté logiciel. Si c'est hors de ton périmètre, tu orientes vers l'équipe/service compétent - ce n'est pas grave de ne pas tout gérer toi-même, l'important est de savoir vers qui rediriger.

**Le réseau est lent.**
→ Distinguer un poste isolé (câble, carte réseau, wifi) de plusieurs postes concernés (switch, DHCP, bande passante saturée). Utiliser `ping` pour vérifier la connexion et `tracert` pour localiser où ça bloque.

---

## 5. Ticketing

| Notion | Définition simple |
|---|---|
| **Incident** | Un événement non planifié qui interrompt ou dégrade un service. |
| **Priorité** | Souvent calculée à partir de l'impact (combien de personnes affectées) et de l'urgence (à quel point ça bloque le travail). |
| **Escalade** | Transmettre un ticket à un niveau supérieur ou à une équipe spécialisée quand on ne peut pas le résoudre soi-même. |
| **Documentation** | Noter précisément ce qui a été fait - pour soi-même et pour l'équipe (traçabilité, réutilisation). |
| **SLA (Service Level Agreement)** | Engagement de délai de réponse/résolution selon la priorité de l'incident. |

---

## Le mot d'ordre pour cette partie
Si tu ne sais pas répondre précisément à une question technique, ne bloque jamais dessus. Dis clairement ce que tu sais, ce que tu ne sais pas encore, et **comment tu trouverais la réponse** (documentation interne, collègue, recherche). C'est exactement le comportement qu'ils cherchent chez quelqu'un qui doit apprendre vite.
