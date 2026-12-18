# Plan de tests

| Test | Résultat attendu |
|---|---|
| Collecte des trois sources | Titres et URL exploitables |
| Filtrage et normalisation | Publications pertinentes |
| Deux exécutions successives | Aucun doublon ajouté |
| Archivage | PDF valides et classés par source |
| Source, URL ou MaxItems invalide | Exception métier et passage à la transaction suivante |
| Erreur technique | Journalisation et gestion REFramework |
| Rapport Gmail | Message reçu avec pièce jointe |
| Drive | Fichiers présents dans les dossiers attendus |
| Clone Git | Dépendances restaurées et exécution reproductible |
| Orchestrator | Exécution Unattended réussie |
| Déclencheur temporel | Nouvelle tâche créée automatiquement et terminée avec succès |

Conserver les journaux, captures et résultats, sans secrets. Comparer les compteurs avant et après chaque test de non-régression.
