# 01 - PrÃ©sentation

## Objectif

UXConnector permet de dÃ©clarer une connexion Ã  un systÃ¨me tiers une seule fois puis de lui associer une ou plusieurs interactions de synchronisation. Le moteur reste gÃ©nÃ©rique ; les particularitÃ©s d'un systÃ¨me sont principalement portÃ©es par les manifests du catalogue et, lorsque nÃ©cessaire, par des post-processors spÃ©cialisÃ©s.

## Concepts principaux

```text
ConnectorTemplate
        â†“
Connection / AuthConfig
endpoint + auth + secret protÃ©gÃ©
        â†“
SyncJob / Interaction
polling / webhook / Ã©vÃ©nement GLPI
        â†“
ObjectLink
Ã©quivalence objet externe â†” objet GLPI
        â†“
SyncExecution
historique et rÃ©sultat du run
```

Une **Connection** porte le point d'accÃ¨s et l'authentification. Un **Job** porte le flux : ressource distante, pagination, mappings, cible GLPI et stratÃ©gie de rÃ©conciliation.

## Ce que fait UXConnector

- appels HTTP authentifiÃ©s ;
- mappings dÃ©claratifs source â†’ cible ;
- transformations simples de valeurs ;
- pagination `offset`, `count_offset`, `cursor`, `next_link` ;
- checkpoints persistants sur les flux incrÃ©mentiels ;
- crÃ©ation / mise Ã  jour d'objets GLPI ;
- idempotence avec `ObjectLink` ;
- historique des exÃ©cutions ;
- enrichissements spÃ©cialisÃ©s pour certains connecteurs.

## Ce qu'UXConnector ne doit pas devenir

UXConnector n'a pas vocation Ã  remplacer les mÃ©canismes natifs GLPI lorsqu'ils sont plus pertinents. Par exemple, dans une migration de parc vers un futur GLPI Cloud, UXConnector peut constituer le **socle initial** ; une fois les agents GLPI redirigÃ©s, GLPI Inventory reprend la maintenance des donnÃ©es techniques vivantes et des relations matÃ©rielles dÃ©tectables.

> [!IMPORTANT]
> Le moteur de connexion n'est pas une garantie de qualitÃ© de donnÃ©es. La qualitÃ© d'une migration dÃ©pend aussi des identifiants disponibles, de la stratÃ©gie de rapprochement, de l'ordre des jobs et des contrÃ´les rÃ©alisÃ©s dans la cible.
