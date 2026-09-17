# UXConnector - Wiki d'utilisation et d'exploitation

**Version de rÃ©fÃ©rence : 2.17.1**  
**Auteur : Alexandre THEBAUD - HELPLINE by EVERIENCE**  
**CompatibilitÃ© : GLPI >= 11.0.0 et < 12.0.0 - PHP >= 8.2**

UXConnector est un plugin GLPI 11 fournissant un moteur gÃ©nÃ©rique de **connexion, synchronisation, migration et consolidation** entre GLPI et des systÃ¨mes tiers.

Ce Wiki est volontairement orientÃ© **exploitation** : il explique non seulement comment configurer le plugin, mais aussi dans quel ordre opÃ©rer, quels contrÃ´les effectuer avant une exÃ©cution et quels garde-fous respecter pour Ã©viter les doublons, les erreurs de rÃ©conciliation ou la crÃ©ation de donnÃ©es incohÃ©rentes.

> [!IMPORTANT]
> UXConnector peut crÃ©er ou mettre Ã  jour un grand nombre d'objets GLPI. Une connexion fonctionnelle ne signifie pas qu'un job est sÃ»r Ã  exÃ©cuter en masse. Toujours valider le pÃ©rimÃ¨tre, les mappings, la stratÃ©gie d'identitÃ© et un test limitÃ© avant un import complet.

## Parcours recommandÃ©

```mermaid
flowchart LR
    A[Installer UXConnector] --> B[CrÃ©er une connexion]
    B --> C[Configurer l'authentification]
    C --> D[Tester la connexion]
    D --> E[CrÃ©er ou instancier un job]
    E --> F[ContrÃ´ler mapping et identitÃ©]
    F --> G[Test limitÃ©]
    G --> H[ContrÃ´le dans GLPI]
    H --> I[ExÃ©cution complÃ¨te]
    I --> J[ContrÃ´le historique / ObjectLink]
```

## Cas d'usage documentÃ©s

- **GLPI 11 â†’ GLPI 11** : consolidation de parc via l'API High-Level ;
- **Zendesk â†’ GLPI** : rÃ©fÃ©rentiels, catÃ©gories ITIL, tickets non clos, commentaires, piÃ¨ces jointes et delta ;
- moteur gÃ©nÃ©rique de synchronisation entrant/sortant ;
- webhooks et Ã©vÃ©nements GLPI ;
- fonctions Copilot / API Gateway en lecture lorsque configurÃ©es.

## Ã€ lire avant la premiÃ¨re utilisation

1. [PrÃ©sentation](01-Presentation)
2. [Prise en main](04-Prise-en-main)
3. [Garde-fous et rÃ¨gles d'utilisation](07-Garde-fous-et-regles-d-utilisation)
4. [ObjectLink et idempotence](08-ObjectLink-et-idempotence)
5. [SÃ©curitÃ©](09-Securite)
6. Puis le mode opÃ©ratoire correspondant : [GLPI â†’ GLPI](05-Mode-operatoire-GLPI-vers-GLPI) ou [Zendesk â†’ GLPI](06-Mode-operatoire-Zendesk-vers-GLPI)

## Niveaux d'alerte utilisÃ©s dans ce Wiki

> [!NOTE]
> Information ou bonne pratique sans risque particulier.

> [!WARNING]
> Une mauvaise configuration peut modifier plusieurs objets GLPI ou rendre un job incohÃ©rent.

> [!CAUTION]
> Une erreur peut provoquer des doublons, une mauvaise rÃ©conciliation ou des Ã©critures massives. Toujours tester sur un pÃ©rimÃ¨tre rÃ©duit avant exÃ©cution.
