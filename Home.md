# UXConnector - Wiki d'utilisation et d'exploitation

**Version de référence des pages historiques : [2.18.38 RC2](https://github.com/UXLINE/uxconnector/releases/tag/v2.18.38-rc.2), préversion pour revue TECLIB**\
**Auteur : Alexandre THEBAUD - HELPLINE by EVERIENCE**  
**Compatibilité : GLPI >= 11.0.0 et < 12.0.0 - PHP >= 8.2**

UXConnector est un plugin GLPI 11 fournissant un moteur générique de **connexion, synchronisation, migration et consolidation** entre GLPI et des systèmes tiers.

Ce Wiki est volontairement orienté **exploitation** : il explique non seulement comment configurer le plugin, mais aussi dans quel ordre opérer, quels contrôles effectuer avant une exécution et quels garde-fous respecter pour éviter les doublons, les erreurs de réconciliation ou la création de données incohérentes.

> [!IMPORTANT]
> UXConnector peut créer ou mettre à jour un grand nombre d'objets GLPI. Une connexion fonctionnelle ne signifie pas qu'un job est sûr à exécuter en masse. Toujours valider le périmètre, les mappings, la stratégie d'identité et un test limité avant un import complet.

L’écran **Connections** permet de créer une connexion, d’ouvrir le catalogue et d’accéder aux interactions.

![Écran Connections avec les statuts et les actions disponibles](images/connections/04-liste-connexions.png)

Pour obtenir l’archive, vérifier son empreinte ou préparer la soumission à TECLIB, voir le [processus de release](13-Processus-de-release).

## Guides pratiques pour UXConnector 2.18.39

- [Créer une connexion et sa première interaction](04-Prise-en-main) pour configurer et tester une connexion, construire un flux et contrôler son premier passage dans GLPI.
- [Piloter une exécution et rejouer les erreurs](10-Exploitation-et-supervision) pour lire l’historique, suspendre un job, arrêter et reprendre un passage, corriger les erreurs et choisir le bon rejeu.

## Parcours recommandé

```mermaid
flowchart LR
    A[Installer UXConnector] --> B[Créer une connexion]
    B --> C[Configurer l'authentification]
    C --> D[Tester la connexion]
    D --> E[Créer ou instancier un job]
    E --> F[Contrôler mapping et identité]
    F --> G[Test limité]
    G --> H[Contrôle dans GLPI]
    H --> I[Exécution complète]
    I --> J[Contrôle historique / ObjectLink]
```

## Cas d'usage documentés

- **GLPI 11 → GLPI 11** : consolidation de parc via l'API High-Level ;
- **Zendesk → GLPI** : référentiels, catégories ITIL, tickets non clos, commentaires, pièces jointes et delta ;
- moteur générique de synchronisation entrant/sortant ;
- webhooks et événements GLPI ;
- fonctions Copilot / API Gateway en lecture lorsque configurées.

## À lire avant la première utilisation

1. [Présentation](01-Presentation)
2. [Prise en main](04-Prise-en-main)
3. [Garde-fous et règles d'utilisation](07-Garde-fous-et-regles-d-utilisation)
4. [ObjectLink et idempotence](08-ObjectLink-et-idempotence)
5. [Sécurité](09-Securite)
6. Puis le mode opératoire correspondant : [GLPI → GLPI](05-Mode-operatoire-GLPI-vers-GLPI) ou [Zendesk → GLPI](06-Mode-operatoire-Zendesk-vers-GLPI)

## Niveaux d'alerte utilisés dans ce Wiki

> [!NOTE]
> Information ou bonne pratique sans risque particulier.

> [!WARNING]
> Une mauvaise configuration peut modifier plusieurs objets GLPI ou rendre un job incohérent.

> [!CAUTION]
> Une erreur peut provoquer des doublons, une mauvaise réconciliation ou des écritures massives. Toujours tester sur un périmètre réduit avant exécution.
