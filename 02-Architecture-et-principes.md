# 02 - Architecture et principes

## Architecture logique

```mermaid
flowchart TB
    M[resources/connectors/*/connector.json] --> CT[ConnectorTemplate]
    CT --> JT[JobTemplate]
    JT --> SJ[SyncJob]
    SJ --> HTTP[GenericHttpEngine]
    SJ --> PAGE[PaginationStrategy]
    SJ --> MAP[JsonPath + Transform]
    HTTP --> PROC[InboundRecordProcessor]
    PAGE --> PROC
    MAP --> PROC
    PROC --> WR[GlpiItemWriter]
    WR --> OL[ObjectLink]
    SJ --> EX[SyncExecution]
```

## Principe de sÃ©paration

Le runtime gÃ©nÃ©rique ne doit pas connaÃ®tre en dur Zendesk, Jira ou un tenant particulier. Les Ã©lÃ©ments spÃ©cifiques sont placÃ©s dans :

- `resources/connectors/<connecteur>/connector.json` ;
- transformations dÃ©diÃ©es ;
- post-processors lorsque le mÃ©tier ne peut pas Ãªtre exprimÃ© par un simple mapping.

## Flux inbound

```mermaid
sequenceDiagram
    participant J as SyncJob
    participant H as API source
    participant P as Processor
    participant G as GLPI cible
    participant O as ObjectLink
    J->>H: GET ressource
    H-->>J: page JSON
    J->>P: enregistrements
    P->>O: rechercher lien existant
    P->>G: create / update
    G-->>P: id cible
    P->>O: enregistrer / confirmer le lien
```

## Pagination

Les stratÃ©gies disponibles permettent de traiter de gros volumes sans charger l'ensemble du rÃ©sultat en mÃ©moire. Pour un flux paginÃ©, le traitement doit Ãªtre vu comme une suite de transactions fonctionnelles : **lire une page, traiter, contrÃ´ler, puis passer Ã  la suivante**.

## Ã‰criture GLPI

Les champs inscriptibles sont volontairement limitÃ©s par la politique `TargetFieldPolicy`. Le champ `entities_id`, notamment, ne doit pas Ãªtre utilisÃ© comme un mapping libre ; l'affectation d'entitÃ© doit passer par la stratÃ©gie dÃ©diÃ©e.
