# 08 - ObjectLink et idempotence

## Pourquoi ObjectLink existe

Un système source possède ses propres IDs. GLPI possède les siens. `ObjectLink` conserve l'équivalence durable entre les deux.

```text
Connection : GLPI PARC 1
Source type : Computer
Source ID : 1234
            v
ObjectLink
            v
GLPI cible : Computer ID 987
```

Lors d'un second run, UXConnector retrouve `987` au lieu de créer un nouvel ordinateur.

## Idempotence

Un flux est idempotent si le rejouer avec les mêmes données ne crée pas de nouvel effet métier indésirable.

Test minimal :

```text
Run 1 : 2 000 assets créés / mis à jour
Run 2 : mêmes 2 000 assets retrouvés
Nombre total : inchangé
```

## Multi-source

Cas différent :

```text
GLPI source A : Computer ID 12, Serial ABC123
GLPI source B : Computer ID 880, Serial ABC123
```

Les IDs source sont différents. Deux ObjectLinks peuvent donc pointer vers un même objet cible **si la stratégie métier de réconciliation l'autorise**.

> [!CAUTION]
> Ne jamais utiliser l'ID source comme clé de dédoublonnage inter-sources.

## Collision d'identité

Si plusieurs objets cibles correspondent à une clé considérée comme unique, le système doit préférer l'échec contrôlé à une sélection arbitraire.

## Réparation

En cas de suspicion :

1. arrêter le job concerné ;
2. identifier l'objet source ;
3. identifier les candidats GLPI ;
4. inspecter ObjectLink ;
5. corriger la donnée métier ou le lien ;
6. rejouer sur un périmètre limité.

Ne pas supprimer des liens en masse sans scénario de reprise documenté.
