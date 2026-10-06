# 05 - Mode opératoire GLPI -> GLPI

## Objectif

Consolider le parc d'un GLPI 11 source dans un GLPI 11 cible via l'API High-Level.

> [!NOTE]
> Le connecteur GLPI High-Level a été validé fonctionnellement sur les flux
> de consolidation de parc. En UXConnector 2.18.3, il bénéficie également
> des mécanismes de sécurité communs du moteur UXConnector.
> Une recette reste obligatoire sur chaque environnement source et cible.

Le connecteur 2.18.3 fournit six jobs standards :

| Ordre | Job | Ressource |
|---:|---|---|
| 1 | GLPI source -> Ordinateurs | `/api.php/Assets/Computer` |
| 2 | GLPI source -> Moniteurs | `/api.php/Assets/Monitor` |
| 3 | GLPI source -> Téléphones | `/api.php/Assets/Phone` |
| 4 | GLPI source -> Périphériques | `/api.php/Assets/Peripheral` |
| 5 | GLPI source -> Imprimantes | `/api.php/Assets/Printer` |
| 6 | GLPI source -> Équipements réseau | `/api.php/Assets/NetworkEquipment` |

## Préparation du GLPI source

Créer un compte technique dédié avec le strict niveau de lecture requis. Créer ensuite un client OAuth compatible avec l'API High-Level.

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

## Création de la connexion

1. créer une Connection de type **GLPI 11 High-Level API** ;
2. renseigner l'endpoint racine ;
3. configurer OAuth2 Password ;
4. enregistrer ;
5. exécuter le test ;
6. vérifier un HTTP 2xx.

### Capture à ajouter

Placer une capture anonymisée dans :

```text
images/glpi-hl/01-connection-glpi-hl.png
```

Cette capture n'est pas encore disponible dans le package. Une fois ajoutée, utiliser la syntaxe suivante :

```text
![Connexion GLPI High-Level](images/glpi-hl/01-connection-glpi-hl.png)
```

## Création des jobs

Instancier les six jobs depuis le catalogue. En 2.18.3, les chemins attendus commencent par `/api.php/Assets/...`.

Exemple Ordinateurs :

```text
/api.php/Assets/Computer?start=0&limit={{page_size}}
```

Pagination : `count_offset`, paramètre d'offset `start`.

## Identité d'un asset

Le `match_field` virtuel `asset_identity` applique une stratégie métier. Pour les ordinateurs, la logique privilégie les identifiants les plus forts :

```text
UUID
 v
Serial
 v
Numéro d'inventaire
 v
Nom uniquement lorsque le fallback est autorisé
```

> [!CAUTION]
> `ObjectLink` garantit l'idempotence d'une même source. Il ne suffit pas à lui seul pour dédupliquer deux objets identiques venant de deux GLPI sources différents. La consolidation multi-source doit aussi s'appuyer sur les identifiants métier.

## Référentiels

Après écriture de l'asset, le post-processing 2.17.x résout les référentiels :

- entité ;
- statut ;
- fabricant ;
- lieu ;
- type ;
- modèle.

Le principe est toujours :

```text
source.manufacturer.id = 9
source.manufacturer.name = HP
              v
chercher / créer "HP" dans la cible
              v
récupérer l'ID de la cible
              v
affecter manufacturers_id cible
```

> [!WARNING]
> Ne jamais recopier les IDs numériques de la source vers la cible. Les IDs GLPI sont locaux à chaque instance.

## Contrôles après import

Sur un échantillon, vérifier : nom, série, UUID, numéro d'inventaire, entité, statut, fabricant, lieu, type et modèle.

Ensuite rejouer le job. Le nombre d'assets ne doit pas augmenter si la source n'a pas changé.

## Volumétrie

La taille de page standard est de 100. Depuis 2.17.1, les référentiels résolus sont mis en cache pendant le run et les `update()` inutiles sont évités.

Si un import massif rencontre un timeout, voir [Résolution des incidents](11-Resolution-des-incidents).

## Relation avec GLPI Inventory

Dans une migration vers un futur environnement Cloud :

```mermaid
flowchart LR
    A[GLPI sources] -->|UXConnector| B[GLPI consolidation]
    B -->|dump| C[GLPI Cloud]
    C -->|redirection agents| D[GLPI Inventory]
    D --> E[Mise à jour du parc et relations détectables]
```

UXConnector constitue le socle initial. Les relations physiques réellement observables par les agents peuvent être reconstruites plus tard par GLPI Inventory. Il n'est donc pas nécessaire de dupliquer ce mécanisme dans UXConnector avant la bascule si l'inventaire Cloud doit devenir la source technique vivante.
