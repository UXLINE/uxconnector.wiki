# 07 - Garde-fous et rÃ¨gles d'utilisation

Cette page doit Ãªtre lue avant toute exÃ©cution massive.

## RÃ¨gle 1 - Toujours tester la connexion avant un job

```text
Connection â†’ Authentication â†’ Test â†’ Job â†’ Test limitÃ© â†’ Import complet
```

## RÃ¨gle 2 - Toujours dÃ©marrer petit

Tester d'abord un objet ou une page rÃ©duite. Un import de plusieurs milliers d'objets ne doit jamais Ãªtre le premier essai.

## RÃ¨gle 3 - Ne jamais recopier les IDs d'une instance dans une autre

Un ID GLPI ou Zendesk est local Ã  son systÃ¨me. RÃ©soudre les rÃ©fÃ©rences par une clÃ© mÃ©tier puis utiliser l'ID **de la cible**.

## RÃ¨gle 4 - PrivilÃ©gier les identifiants forts

Pour les ordinateurs : UUID, sÃ©rie, numÃ©ro d'inventaire, puis nom seulement si la politique le permet.

Pour un type d'asset prÃ©sentant un fort risque d'homonymie, Ã©viter le rapprochement par nom seul.

## RÃ¨gle 5 - Comprendre la portÃ©e d'ObjectLink

`ObjectLink` protÃ¨ge les relances d'une mÃªme source. Il ne garantit pas qu'un objet provenant de deux sources diffÃ©rentes sera fusionnÃ© automatiquement.

## RÃ¨gle 6 - Ne pas supprimer un ObjectLink manuellement

> [!CAUTION]
> La suppression d'un ObjectLink peut faire perdre Ã  UXConnector la mÃ©moire de l'Ã©quivalence source/cible. Un run ultÃ©rieur peut alors tenter une nouvelle crÃ©ation ou une autre rÃ©conciliation.

Avant toute suppression : identifier le job, l'external ID, l'objet GLPI cible et documenter le motif.

## RÃ¨gle 7 - Ne pas modifier un Match Field en production sans analyse

Changer le `match_field` change le sens mÃªme de la rÃ©conciliation. Un job dÃ©jÃ  exploitÃ© doit Ãªtre considÃ©rÃ© comme versionnÃ©.

## RÃ¨gle 8 - ContrÃ´ler les mappings avant chaque nouveau pÃ©rimÃ¨tre

Ne pas supposer qu'un mapping valide sur une source est valide sur une autre. ContrÃ´ler types, valeurs possibles, champs obligatoires et transformations.

## RÃ¨gle 9 - Anticiper la future source d'identitÃ©

Si Entra ID / SCIM doit Ãªtre la source autoritative dans la cible finale, Ã©viter de crÃ©er automatiquement des comptes actifs locaux qui entreraient ensuite en doublon.

Pour les utilisateurs : dÃ©finir Ã  l'avance la clÃ© de rapprochement `email / UPN`, le traitement des comptes historiques et la rÃ¨gle de dÃ©sactivation.

## RÃ¨gle 10 - Les secrets restent dans le coffre

Jamais de secret dans :

- un `connector.json` ;
- un job ;
- un README ;
- le Wiki ;
- un screenshot non masquÃ© ;
- Git ;
- une URL.

## RÃ¨gle 11 - SÃ©parer reprise initiale et delta

Un import de stock et une synchronisation incrÃ©mentielle n'ont pas les mÃªmes hypothÃ¨ses ni les mÃªmes contrÃ´les.

## RÃ¨gle 12 - VÃ©rifier le rÃ©sultat mÃ©tier, pas seulement le statut du job

`SuccÃ¨s` signifie que le moteur a terminÃ©. Il faut encore vÃ©rifier les donnÃ©es dans GLPI.

## RÃ¨gle 13 - PrÃ©server l'historique des exÃ©cutions

L'historique sert au diagnostic et Ã  l'audit. Ã‰viter les purges manuelles pendant une phase de migration.

## RÃ¨gle 14 - Ne pas doubler un mÃ©canisme natif GLPI sans nÃ©cessitÃ©

Si GLPI Inventory doit devenir la source technique vivante aprÃ¨s la migration, ne reconstruire dans UXConnector que ce qui est rÃ©ellement nÃ©cessaire au socle initial.

## RÃ¨gle 15 - Toujours prÃ©voir un rollback

Avant un import massif : sauvegarde DB, pÃ©rimÃ¨tre identifiÃ©, horodatage, liste des jobs exÃ©cutÃ©s, rÃ¨gle de retour arriÃ¨re.
