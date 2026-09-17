# 12 - DÃ©veloppement

## Structure

```text
src/
â”œâ”€â”€ Application/
â”œâ”€â”€ Domain/
â”œâ”€â”€ Infrastructure/
â””â”€â”€ Presentation/
```

Le plugin suit une approche Clean Architecture / DDD : le domaine ne doit pas dÃ©pendre des dÃ©tails d'infrastructure ou d'un Ã©diteur externe.

## Ajouter un connecteur

PrioritÃ© Ã  un manifest dÃ©claratif dans :

```text
resources/connectors/<id>/connector.json
```

Un connecteur dÃ©crit notamment : endpoint suggÃ©rÃ©, test path, mÃ©thodes d'authentification et jobs disponibles.

N'ajouter un post-processor spÃ©cifique que lorsque le comportement mÃ©tier ne peut pas Ãªtre exprimÃ© proprement par les primitives gÃ©nÃ©riques.

## Ajouter un job

DÃ©finir :

- ID stable ;
- nom ;
- direction ;
- resource path ;
- type cible ;
- pagination ;
- match field ;
- mappings ;
- paramÃ¨tres utilisateurs.

## ContrÃ´les locaux

Selon l'environnement :

```bash
composer test
composer analyse
composer fix
composer lint:glpi
```

## Tests indispensables pour une modification de synchronisation

- test du parsing ;
- test de pagination ;
- test de rÃ©conciliation ;
- test de second run ;
- test de collision ;
- test d'erreur HTTP ;
- test d'autorisation GLPI si Ã©criture.

## RÃ¨gle de conception

Ne jamais coder en dur un tenant, un domaine client, un ID de rÃ©fÃ©rentiel ou un secret dans le runtime.
