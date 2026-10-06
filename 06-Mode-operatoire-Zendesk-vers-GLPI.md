# 06 - Mode opératoire Zendesk -> GLPI

## Objectif

Migrer un périmètre Zendesk vers GLPI en conservant les référentiels utiles, les tickets non clos, les commentaires et les pièces jointes, puis poursuivre avec un delta incrémentiel.

## Qualification UXConnector 2.18.3

Zendesk est à ce jour le connecteur ayant bénéficié de la campagne de validation la plus complète sur UXConnector 2.18.3.

Les contrôles réalisés couvrent notamment :

- OAuth2 Client Credentials ;
- stockage protégé du Client Secret ;
- contrôles de sécurité du moteur commun UXConnector ;
- reprise initiale ;
- synchronisation incrémentielle ;
- ObjectLink et idempotence ;
- commentaires et pièces jointes sur les scénarios qualifiés ;
- gestion des réponses HTTP `429` et de `Retry-After` ;
- tests de volumétrie.

Un test synthétique de **20 000 tickets** a notamment été exécuté avec le résultat suivant :

```text
Processed : 20000
Failed    : 0
```

> [!IMPORTANT]
> Cette qualification concerne les scénarios effectivement testés. Elle ne garantit pas automatiquement la compatibilité avec toutes les personnalisations, extensions ou variantes de configuration d'un tenant Zendesk.
## 1. Préparer OAuth côté Zendesk

Créer un client OAuth dans le centre d'administration Zendesk avec le scope minimal nécessaire à la lecture.

![Création du client OAuth Zendesk - secret masqué](images/zendesk/01-zendesk-oauth-secret-redacted.png)

> [!CAUTION]
> Le secret ne doit apparaître dans aucune capture, aucun fichier Git, aucun ticket de support ni aucune page du Wiki. Si un secret a été exposé dans une capture, le révoquer et en générer un nouveau.

## 2. Créer la connexion Zendesk dans UXConnector

Configuration type :

```text
Connection type : Zendesk Support
Endpoint        : https://<subdomain>.zendesk.com
Test path       : /api/v2/users/me.json
Auth method     : OAuth2 - Client Credentials
Token URL       : /oauth/tokens
Scope           : read
```

![Connexion Zendesk dans UXConnector](images/zendesk/02-uxconnector-zendesk-connection.png)

Renseigner ensuite Token URL, Client ID et Client secret dans le bloc OAuth2 prévu à cet effet.

![Champs OAuth2 Client Credentials](images/zendesk/03-uxconnector-oauth2-client-credentials.png)

## 3. Tester la connexion

Le test doit renvoyer un HTTP 2xx sur `/api/v2/users/me.json`.

Ne pas créer les jobs tant que ce test n'est pas validé.

## 4. Ordre des jobs

L'ordre fonctionnel recommandé est :

```text
Organisations -> Entités
        v
Groupes
        v
Utilisateurs
        v
Sujets utilisés -> Catégories ITIL
        v
Reprise initiale des tickets non clos
        v
Delta incrémentiel
```

Le catalogue historique numérote encore certains templates dans un autre ordre. Pour un nouveau projet, privilégier l'ordre fonctionnel ci-dessus afin de construire d'abord les référentiels structurants.

## 5. Catégories ITIL

Le job `Zendesk Sujets utilisés -> GLPI Catégories ITIL` parcourt les tickets non clos et reconstruit la hiérarchie portée par le champ Zendesk **Sujet**.

Exemple :

```text
Logiciel::Microsoft 365::Outlook
```

devient une arborescence GLPI.

> [!WARNING]
> Ne pas utiliser les IDs Zendesk comme IDs de catégories GLPI. La hiérarchie est reconstruite par son libellé / chemin métier.

## 6. Reprise initiale

Le job principal utilise Zendesk Search Export avec :

```text
status<closed
```

Il couvre donc `new`, `open`, `pending`, `hold` et `solved` sans parcourir les tickets déjà fermés.

Pagination recommandée : 100 tickets par page.

Mappings standards :

| Zendesk | GLPI |
|---|---|
| `id` | `externalid` |
| `subject` | `name` |
| `description` | `content` |
| `status` | statut GLPI |
| `priority` | priorité GLPI |
| `type` | type de ticket |
| `created_at` | date |

## 7. Commentaires et pièces jointes

Le post-processing Zendesk prend en charge :

- followups GLPI à partir des commentaires ;
- non-duplication du commentaire initial lorsqu'il correspond à la description ;
- pièces jointes sous forme de Documents GLPI ;
- images inline ;
- idempotence lors des relances.

Sur un ticket test, contrôler manuellement : auteur, ordre des commentaires, visibilité, documents et images.

## 8. Delta incrémentiel

Le delta utilise l'API cursor-based. Un checkpoint est persisté après une page réussie.

> [!IMPORTANT]
> Le delta doit être testé séparément de la reprise initiale. Un ticket importé comme `solved` peut ensuite devenir `closed` et doit être **mis à jour**, pas recréé.

## 9. Rate limiting

En cas de HTTP `429`, le moteur respecte `Retry-After` et retente l'appel dans la limite prévue.

## Contrôles obligatoires avant passage en production

- au moins un ticket avec commentaires ;
- au moins un ticket avec pièce jointe ;
- au moins un ticket avec image inline ;
- un ticket attribué à un groupe ;
- un ticket avec demandeur ;
- une catégorie hiérarchique ;
- une relance du job sans doublon ;
- un delta qui met à jour un ticket existant.
