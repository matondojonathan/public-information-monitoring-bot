# Public Information Monitoring Bot

Projet RPA de veille institutionnelle en RDC, réalisé par Jonathan Matondo dans le cadre du parcours Citizen Developer.

Le robot collecte les publications de la DGI, de la BCC et de l’ARMP, normalise les données, filtre par mots-clés, élimine les doublons, archive les PDF, maintient un historique CSV et produit un rapport HTML transmis par Gmail. Une intégration Google Drive complète le pipeline.

## Installation
Cloner le dépôt, ouvrir `automation/PublicInformationMonitoringBot/project.json` dans UiPath Studio, restaurer les dépendances et vérifier `Data/Config.xlsx`. Configurer les connexions Gmail et Drive autorisées pour le compte d’exécution. Voir `docs/DEPLOYMENT_GUIDE.md`.

## Documentation
Consulter le dossier `docs` pour le processus, les tests, les risques et le déploiement. Les fichiers générés et les identifiants ne doivent pas être publiés dans Git.
