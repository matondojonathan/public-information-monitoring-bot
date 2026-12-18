# Configuration

Le fichier opérationnel est `automation/PublicInformationMonitoringBot/Data/Config.xlsx`. La feuille Sources contient SourceId, SourceName, BaseUrl, Enabled, Keywords, MaxItems et Description. Les sources DGI, BCC et ARMP sont configurables ; les mots-clés sont séparés par des points-virgules. MaxItems doit être un entier positif. Vérifier les paramètres de stockage et de diffusion avant déploiement. Ne pas stocker de secrets dans ce fichier.
