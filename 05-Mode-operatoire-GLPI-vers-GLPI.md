# 05 - Mode opÃ©ratoire GLPI â†’ GLPI

## Objectif

Consolider le parc d'un GLPI 11 source dans un GLPI 11 cible via l'API High-Level.

Le connecteur 2.17.1 fournit six jobs standards :

| Ordre | Job | Ressource |
|---:|---|---|
| 1 | GLPI source â†’ Ordinateurs | `/api.php/Assets/Computer` |
| 2 | GLPI source â†’ Moniteurs | `/api.php/Assets/Monitor` |
| 3 | GLPI source â†’ TÃ©lÃ©phones | `/api.php/Assets/Phone` |
| 4 | GLPI source â†’ PÃ©riphÃ©riques | `/api.php/Assets/Peripheral` |
| 5 | GLPI source â†’ Imprimantes | `/api.php/Assets/Printer` |
| 6 | GLPI source â†’ Ã‰quipements rÃ©seau | `/api.php/Assets/NetworkEquipment` |

## PrÃ©paration du GLPI source

CrÃ©er un compte technique dÃ©diÃ© avec le strict niveau de lecture requis. CrÃ©er ensuite un client OAuth compatible avec l'API High-Level.

Configuration type :

```text
Endpoint       : https://glpi-source.example.tld
Test path      : /api.php/Assets/Computer?start=0&limit=1
Auth method    : OAuth2 Password
Token URL      : /api.php/token
Grant type     : password
Scope          : api
```

> [!CAUTION]
> Ne recopier aucun secret dans le Wiki. Les captures doivent masquer les secrets, tokens, mots de passe et identifiants confidentiels.

## CrÃ©ation de la connexion

1. crÃ©er une Connection de type **GLPI 11 High-Level API** ;
2. renseigner l'endpoint racine ;
3. configurer OAuth2 Password ;
4. enregistrer ;
5. exÃ©cuter le test ;
6. vÃ©rifier un HTTP 2xx.

### Capture Ã  ajouter

Placer une capture anonymisÃ©e dans :

```text
images/glpi-hl/01-connection-glpi-hl.png
```

Cette capture n'est pas encore disponible dans le package. Une fois ajoutÃ©e, utiliser la syntaxe suivante :

```text
![Connexion GLPI High-Level](images/glpi-hl/01-connection-glpi-hl.png)
```

## CrÃ©ation des jobs

Instancier les six jobs depuis le catalogue. En 2.17.1, les chemins attendus commencent par `/api.php/Assets/...`.

Exemple Ordinateurs :

```text
/api.php/Assets/Computer?start=0&limit={{page_size}}
```

Pagination : `count_offset`, paramÃ¨tre d'offset `start`.

## IdentitÃ© d'un asset

Le `match_field` virtuel `asset_identity` applique une stratÃ©gie mÃ©tier. Pour les ordinateurs, la logique privilÃ©gie les identifiants les plus forts :

```text
UUID
 â†“
Serial
 â†“
NumÃ©ro d'inventaire
 â†“
Nom uniquement lorsque le fallback est autorisÃ©
```

> [!CAUTION]
> `ObjectLink` garantit l'idempotence d'une mÃªme source. Il ne suffit pas Ã  lui seul pour dÃ©dupliquer deux objets identiques venant de deux GLPI sources diffÃ©rents. La consolidation multi-source doit aussi s'appuyer sur les identifiants mÃ©tier.

## RÃ©fÃ©rentiels

AprÃ¨s Ã©criture de l'asset, le post-processing 2.17.x rÃ©sout les rÃ©fÃ©rentiels :

- entitÃ© ;
- statut ;
- fabricant ;
- lieu ;
- type ;
- modÃ¨le.

Le principe est toujours :

```text
source.manufacturer.id = 9
source.manufacturer.name = HP
              â†“
chercher / crÃ©er "HP" dans la cible
              â†“
rÃ©cupÃ©rer l'ID de la cible
              â†“
affecter manufacturers_id cible
```

> [!WARNING]
> Ne jamais recopier les IDs numÃ©riques de la source vers la cible. Les IDs GLPI sont locaux Ã  chaque instance.

## ContrÃ´les aprÃ¨s import

Sur un Ã©chantillon, vÃ©rifier : nom, sÃ©rie, UUID, numÃ©ro d'inventaire, entitÃ©, statut, fabricant, lieu, type et modÃ¨le.

Ensuite rejouer le job. Le nombre d'assets ne doit pas augmenter si la source n'a pas changÃ©.

## VolumÃ©trie

La taille de page standard est de 100. En 2.17.1, les rÃ©fÃ©rentiels rÃ©solus sont mis en cache pendant le run et les `update()` inutiles sont Ã©vitÃ©s.

Si un import massif rencontre un timeout, voir [RÃ©solution des incidents](11-Resolution-des-incidents).

## Relation avec GLPI Inventory

Dans une migration vers un futur environnement Cloud :

```mermaid
flowchart LR
    A[GLPI sources] -->|UXConnector| B[GLPI consolidation]
    B -->|dump| C[GLPI Cloud]
    C -->|redirection agents| D[GLPI Inventory]
    D --> E[Mise Ã  jour du parc et relations dÃ©tectables]
```

UXConnector constitue le socle initial. Les relations physiques rÃ©ellement observables par les agents peuvent Ãªtre reconstruites plus tard par GLPI Inventory. Il n'est donc pas nÃ©cessaire de dupliquer ce mÃ©canisme dans UXConnector avant la bascule si l'inventaire Cloud doit devenir la source technique vivante.
