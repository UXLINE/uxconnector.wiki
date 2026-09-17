# 08 - ObjectLink et idempotence

## Pourquoi ObjectLink existe

Un systÃ¨me source possÃ¨de ses propres IDs. GLPI possÃ¨de les siens. `ObjectLink` conserve l'Ã©quivalence durable entre les deux.

```text
Connection : GLPI PARC 1
Source type : Computer
Source ID : 1234
            â†“
ObjectLink
            â†“
GLPI cible : Computer ID 987
```

Lors d'un second run, UXConnector retrouve `987` au lieu de crÃ©er un nouvel ordinateur.

## Idempotence

Un flux est idempotent si le rejouer avec les mÃªmes donnÃ©es ne crÃ©e pas de nouvel effet mÃ©tier indÃ©sirable.

Test minimal :

```text
Run 1 : 2 000 assets crÃ©Ã©s / mis Ã  jour
Run 2 : mÃªmes 2 000 assets retrouvÃ©s
Nombre total : inchangÃ©
```

## Multi-source

Cas diffÃ©rent :

```text
GLPI source A : Computer ID 12, Serial ABC123
GLPI source B : Computer ID 880, Serial ABC123
```

Les IDs source sont diffÃ©rents. Deux ObjectLinks peuvent donc pointer vers un mÃªme objet cible **si la stratÃ©gie mÃ©tier de rÃ©conciliation l'autorise**.

> [!CAUTION]
> Ne jamais utiliser l'ID source comme clÃ© de dÃ©doublonnage inter-sources.

## Collision d'identitÃ©

Si plusieurs objets cibles correspondent Ã  une clÃ© considÃ©rÃ©e comme unique, le systÃ¨me doit prÃ©fÃ©rer l'Ã©chec contrÃ´lÃ© Ã  une sÃ©lection arbitraire.

## RÃ©paration

En cas de suspicion :

1. arrÃªter le job concernÃ© ;
2. identifier l'objet source ;
3. identifier les candidats GLPI ;
4. inspecter ObjectLink ;
5. corriger la donnÃ©e mÃ©tier ou le lien ;
6. rejouer sur un pÃ©rimÃ¨tre limitÃ©.

Ne pas supprimer des liens en masse sans scÃ©nario de reprise documentÃ©.
