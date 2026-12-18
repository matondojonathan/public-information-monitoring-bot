# Résultats de tests — 18 décembre 2026

- Audit local : 52 publications historiques, 50 PDF (DGI 7, BCC 15, ARMP 28), signatures PDF contrôlées, aucun doublon exact d’URL ni de contenu PDF constaté lors du dernier audit.
- Exceptions métier : trois configurations invalides testées (source, URL, MaxItems), passage aux transactions suivantes.
- Exception technique : colonne DocumentUrl absente lors d’une ancienne extraction BCC ; collecte HTTP introduite pour corriger cette difficulté.
- Gmail : rapport du 18 décembre reçu avec pièce jointe.
- Drive : archives des trois sources, historique et rapports visibles dans l’interface web. La présence des fichiers ne suffit pas à prouver chaque synchronisation automatique.
- Orchestrator : premier lancement en échec (authentification Windows), lancement Unattended ultérieur réussi en 8 min 35 s.
- Déclencheur quotidien : activé et testé le 18 décembre 2026 à 10:30 (UTC+01). Exécution Unattended réussie en 9 min 18 s et rapport reçu par Gmail à 10:40. Prochaine exécution prévue le 19 décembre à 10:30. Source exacte du job à confirmer dans ses détails.
- Clone indépendant : clonage réussi ; résultat d’exécution à confirmer par preuve.

Les 52 publications historiques ne constituent pas une preuve de 100 publications collectées sur un cycle. Les signatures PDF ne remplacent pas une validation structurelle complète.
