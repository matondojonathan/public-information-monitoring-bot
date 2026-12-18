# Process Design

## Architecture
REFramework : Initialisation → Get Transaction Data → Process Transaction → End Process. Chaque transaction représente une source (DataRow), et non un élément de file Orchestrator.

`InitAllSettings` charge Config.xlsx. `GetTransactionData` sélectionne les sources actives. `Process` valide les paramètres et consolide les publications. DGI utilise l’extraction UI ; BCC et ARMP utilisent HTTP. Le traitement final normalise, filtre, déduplique, archive, actualise l’historique et diffuse le rapport. La synchronisation Drive est intégrée au pipeline.

## Exceptions
Les identifiants de source, URL et limites invalides déclenchent des BusinessRuleException. Les erreurs techniques suivent la gestion REFramework. Les journaux et captures permettent le diagnostic. La consolidation remplace les données d’une source retraitée afin de limiter les doublons liés aux reprises.
