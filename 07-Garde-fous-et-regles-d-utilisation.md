# 07 - Garde-fous et règles d'utilisation

Cette page doit être lue avant toute exécution massive.

## Règle 1 - Toujours tester la connexion avant un job

```text
Connection -> Authentication -> Test -> Job -> Test limité -> Import complet
```

## Règle 2 - Toujours démarrer petit

Tester d'abord un objet ou une page réduite. Un import de plusieurs milliers d'objets ne doit jamais être le premier essai.

## Règle 3 - Ne jamais recopier les IDs d'une instance dans une autre

Un ID GLPI ou Zendesk est local à son système. Résoudre les références par une clé métier puis utiliser l'ID **de la cible**.

## Règle 4 - Privilégier les identifiants forts

Pour les ordinateurs : UUID, série, numéro d'inventaire, puis nom seulement si la politique le permet.

Pour un type d'asset présentant un fort risque d'homonymie, éviter le rapprochement par nom seul.

## Règle 5 - Comprendre la portée d'ObjectLink

`ObjectLink` protège les relances d'une même source. Il ne garantit pas qu'un objet provenant de deux sources différentes sera fusionné automatiquement.

## Règle 6 - Ne pas supprimer un ObjectLink manuellement

> [!CAUTION]
> La suppression d'un ObjectLink peut faire perdre à UXConnector la mémoire de l'équivalence source/cible. Un run ultérieur peut alors tenter une nouvelle création ou une autre réconciliation.

Avant toute suppression : identifier le job, l'external ID, l'objet GLPI cible et documenter le motif.

## Règle 7 - Ne pas modifier un Match Field en production sans analyse

Changer le `match_field` change le sens même de la réconciliation. Un job déjà exploité doit être considéré comme versionné.

## Règle 8 - Contrôler les mappings avant chaque nouveau périmètre

Ne pas supposer qu'un mapping valide sur une source est valide sur une autre. Contrôler types, valeurs possibles, champs obligatoires et transformations.

## Règle 9 - Anticiper la future source d'identité

Si Entra ID / SCIM doit être la source autoritative dans la cible finale, éviter de créer automatiquement des comptes actifs locaux qui entreraient ensuite en doublon.

Pour les utilisateurs : définir à l'avance la clé de rapprochement `email / UPN`, le traitement des comptes historiques et la règle de désactivation.

## Règle 10 - Les secrets restent dans le coffre

Jamais de secret dans :

- un `connector.json` ;
- un job ;
- un README ;
- le Wiki ;
- un screenshot non masqué ;
- Git ;
- une URL.

## Règle 11 - Séparer reprise initiale et delta

Un import de stock et une synchronisation incrémentielle n'ont pas les mêmes hypothèses ni les mêmes contrôles.

## Règle 12 - Vérifier le résultat métier, pas seulement le statut du job

`Succès` signifie que le moteur a terminé. Il faut encore vérifier les données dans GLPI.

## Règle 13 - Préserver l'historique des exécutions

L'historique sert au diagnostic et à l'audit. Éviter les purges manuelles pendant une phase de migration.

## Règle 14 - Ne pas doubler un mécanisme natif GLPI sans nécessité

Si GLPI Inventory doit devenir la source technique vivante après la migration, ne reconstruire dans UXConnector que ce qui est réellement nécessaire au socle initial.

## Règle 15 - Toujours prévoir un rollback

Avant un import massif : sauvegarde DB, périmètre identifié, horodatage, liste des jobs exécutés, règle de retour arrière.
