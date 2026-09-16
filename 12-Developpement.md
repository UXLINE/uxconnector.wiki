# 12 — Développement

## Structure

```text
src/
├── Application/
├── Domain/
├── Infrastructure/
└── Presentation/
```

Le plugin suit une approche Clean Architecture / DDD : le domaine ne doit pas dépendre des détails d'infrastructure ou d'un éditeur externe.

## Ajouter un connecteur

Priorité à un manifest déclaratif dans :

```text
resources/connectors/<id>/connector.json
```

Un connecteur décrit notamment : endpoint suggéré, test path, méthodes d'authentification et jobs disponibles.

N'ajouter un post-processor spécifique que lorsque le comportement métier ne peut pas être exprimé proprement par les primitives génériques.

## Ajouter un job

Définir :

- ID stable ;
- nom ;
- direction ;
- resource path ;
- type cible ;
- pagination ;
- match field ;
- mappings ;
- paramètres utilisateurs.

## Contrôles locaux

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
- test de réconciliation ;
- test de second run ;
- test de collision ;
- test d'erreur HTTP ;
- test d'autorisation GLPI si écriture.

## Règle de conception

Ne jamais coder en dur un tenant, un domaine client, un ID de référentiel ou un secret dans le runtime.
