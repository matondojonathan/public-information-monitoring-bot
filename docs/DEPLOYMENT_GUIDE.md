# Guide de déploiement

1. Cloner le dépôt et ouvrir le projet dans UiPath Studio sous Windows.
2. Restaurer les dépendances et vérifier Config.xlsx, les chemins de stockage persistants et les connexions Gmail/Drive.
3. Valider le projet et publier le package dans Orchestrator.
4. Créer le processus PublicInformationMonitoringBot dans Shared, point d’entrée Main.xaml.
5. Affecter un compte robot et une machine disposant d’un runtime Production (Unattended). Configurer les identifiants Windows dans le magasin sécurisé, sans les inscrire dans Git.
6. Lancer une tâche de validation et contrôler les journaux, le rapport reçu et les fichiers distants.
7. Créer le déclencheur PIMB-Daily-Monitoring, quotidien à 10:30, fuseau UTC+01:00 (Kinshasa). Le test du 18 décembre 2026 a abouti à une exécution Unattended réussie et à la réception du rapport.

Les arguments de file Orchestrator restent vides pour ce processus basé sur des DataRow. La machine doit rester disponible, connectée et hors veille. En cas de UserLogonFailed, vérifier les identifiants Windows sans modifier les workflows.
