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

## Composants transverses de sécurité

Le moteur commun applique plusieurs contrôles indépendamment du connecteur utilisé :

- stockage protégé des credentials ;
- validation TLS via le moteur HTTP ;
- contrôle des destinations distantes ;
- protections contre les usages de type SSRF ;
- limitation des champs GLPI inscriptibles via `TargetFieldPolicy` ;
- contrôle des droits GLPI avant écriture.

Ces mécanismes bénéficient notamment aux connecteurs GLPI, Jira et Zendesk.
## Principe de séparation

Le runtime générique ne doit pas connaître en dur Zendesk, Jira ou un tenant particulier. Les éléments spécifiques sont placés dans :

- `resources/connectors/<connecteur>/connector.json` ;
- transformations dédiées ;
- post-processors lorsque le métier ne peut pas être exprimé par un simple mapping.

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

Les stratégies disponibles permettent de traiter de gros volumes sans charger l'ensemble du résultat en mémoire. Pour un flux paginé, le traitement doit être vu comme une suite de transactions fonctionnelles : **lire une page, traiter, contrôler, puis passer à la suivante**.

## Écriture GLPI

Les champs inscriptibles sont volontairement limités par la politique `TargetFieldPolicy`. Le champ `entities_id`, notamment, ne doit pas être utilisé comme un mapping libre ; l'affectation d'entité doit passer par la stratégie dédiée.
