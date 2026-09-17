# 01 - Présentation

## Objectif

UXConnector permet de déclarer une connexion à un système tiers une seule fois puis de lui associer une ou plusieurs interactions de synchronisation. Le moteur reste générique ; les particularités d'un système sont principalement portées par les manifests du catalogue et, lorsque nécessaire, par des post-processors spécialisés.

## Concepts principaux

```text
ConnectorTemplate
        v
Connection / AuthConfig
endpoint + auth + secret protégé
        v
SyncJob / Interaction
polling / webhook / événement GLPI
        v
ObjectLink
équivalence objet externe <-> objet GLPI
        v
SyncExecution
historique et résultat du run
```

Une **Connection** porte le point d'accès et l'authentification. Un **Job** porte le flux : ressource distante, pagination, mappings, cible GLPI et stratégie de réconciliation.

## Ce que fait UXConnector

- appels HTTP authentifiés ;
- mappings déclaratifs source -> cible ;
- transformations simples de valeurs ;
- pagination `offset`, `count_offset`, `cursor`, `next_link` ;
- checkpoints persistants sur les flux incrémentiels ;
- création / mise à jour d'objets GLPI ;
- idempotence avec `ObjectLink` ;
- historique des exécutions ;
- enrichissements spécialisés pour certains connecteurs.

## Ce qu'UXConnector ne doit pas devenir

UXConnector n'a pas vocation à remplacer les mécanismes natifs GLPI lorsqu'ils sont plus pertinents. Par exemple, dans une migration de parc vers un futur GLPI Cloud, UXConnector peut constituer le **socle initial** ; une fois les agents GLPI redirigés, GLPI Inventory reprend la maintenance des données techniques vivantes et des relations matérielles détectables.

> [!IMPORTANT]
> Le moteur de connexion n'est pas une garantie de qualité de données. La qualité d'une migration dépend aussi des identifiants disponibles, de la stratégie de rapprochement, de l'ordre des jobs et des contrôles réalisés dans la cible.
