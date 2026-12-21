## Problème de connexion au Wi-Fi

- **Qualifier** : appareil, zone, depuis quand, message d’erreur ; 
    une personne ou plusieurs ?
- **Vérifier le Wi-Fi** : activé, bon SSID d’entreprise, signal, 
    authentification/certificat. Ne jamais demander le mot de passe.
- **Contrôler l’IP avec ipconfig /all** : adresse, passerelle, DNS. 169.254.x.x = 
    probablement pas de bail DHCP. Renouveler seulement si autorisé.
- **Tester progressivement** : ping 127.0.0.1 → passerelle → cible interne ; 
    vérifier le DNS avec nslookup. Un ping bloqué ne prouve pas à lui seul une panne.
- **Agir et suivre** : résoudre dans mon périmètre ou escalader à l’équipe réseau avec 
    les détails et tests. Confirmer l’accès avec le manager et documenter.
- **À retenir** : rester méthodique, respecter les autorisations et ne pas modifier 
    le point d’accès sans accord.
