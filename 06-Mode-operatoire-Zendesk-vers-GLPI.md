# 06 - Mode opÃ©ratoire Zendesk â†’ GLPI

## Objectif

Migrer un pÃ©rimÃ¨tre Zendesk vers GLPI en conservant les rÃ©fÃ©rentiels utiles, les tickets non clos, les commentaires et les piÃ¨ces jointes, puis poursuivre avec un delta incrÃ©mentiel.

## 1. PrÃ©parer OAuth cÃ´tÃ© Zendesk

CrÃ©er un client OAuth dans le centre d'administration Zendesk avec le scope minimal nÃ©cessaire Ã  la lecture.

![CrÃ©ation du client OAuth Zendesk - secret masquÃ©](images/zendesk/01-zendesk-oauth-secret-redacted.png)

> [!CAUTION]
> Le secret ne doit apparaÃ®tre dans aucune capture, aucun fichier Git, aucun ticket de support ni aucune page du Wiki. Si un secret a Ã©tÃ© exposÃ© dans une capture, le rÃ©voquer et en gÃ©nÃ©rer un nouveau.

## 2. CrÃ©er la connexion Zendesk dans UXConnector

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

Renseigner ensuite Token URL, Client ID et Client secret dans le bloc OAuth2 prÃ©vu Ã  cet effet.

![Champs OAuth2 Client Credentials](images/zendesk/03-uxconnector-oauth2-client-credentials.png)

## 3. Tester la connexion

Le test doit renvoyer un HTTP 2xx sur `/api/v2/users/me.json`.

Ne pas crÃ©er les jobs tant que ce test n'est pas validÃ©.

## 4. Ordre des jobs

L'ordre fonctionnel recommandÃ© est :

```text
Organisations â†’ EntitÃ©s
        â†“
Groupes
        â†“
Utilisateurs
        â†“
Sujets utilisÃ©s â†’ CatÃ©gories ITIL
        â†“
Reprise initiale des tickets non clos
        â†“
Delta incrÃ©mentiel
```

Le catalogue historique numÃ©rote encore certains templates dans un autre ordre. Pour un nouveau projet, privilÃ©gier l'ordre fonctionnel ci-dessus afin de construire d'abord les rÃ©fÃ©rentiels structurants.

## 5. CatÃ©gories ITIL

Le job `Zendesk Sujets utilisÃ©s â†’ GLPI CatÃ©gories ITIL` parcourt les tickets non clos et reconstruit la hiÃ©rarchie portÃ©e par le champ Zendesk **Sujet**.

Exemple :

```text
Logiciel::Microsoft 365::Outlook
```

devient une arborescence GLPI.

> [!WARNING]
> Ne pas utiliser les IDs Zendesk comme IDs de catÃ©gories GLPI. La hiÃ©rarchie est reconstruite par son libellÃ© / chemin mÃ©tier.

## 6. Reprise initiale

Le job principal utilise Zendesk Search Export avec :

```text
status<closed
```

Il couvre donc `new`, `open`, `pending`, `hold` et `solved` sans parcourir les tickets dÃ©jÃ  fermÃ©s.

Pagination recommandÃ©e : 100 tickets par page.

Mappings standards :

| Zendesk | GLPI |
|---|---|
| `id` | `externalid` |
| `subject` | `name` |
| `description` | `content` |
| `status` | statut GLPI |
| `priority` | prioritÃ© GLPI |
| `type` | type de ticket |
| `created_at` | date |

## 7. Commentaires et piÃ¨ces jointes

Le post-processing Zendesk prend en charge :

- followups GLPI Ã  partir des commentaires ;
- non-duplication du commentaire initial lorsqu'il correspond Ã  la description ;
- piÃ¨ces jointes sous forme de Documents GLPI ;
- images inline ;
- idempotence lors des relances.

Sur un ticket test, contrÃ´ler manuellement : auteur, ordre des commentaires, visibilitÃ©, documents et images.

## 8. Delta incrÃ©mentiel

Le delta utilise l'API cursor-based. Un checkpoint est persistÃ© aprÃ¨s une page rÃ©ussie.

> [!IMPORTANT]
> Le delta doit Ãªtre testÃ© sÃ©parÃ©ment de la reprise initiale. Un ticket importÃ© comme `solved` peut ensuite devenir `closed` et doit Ãªtre **mis Ã  jour**, pas recrÃ©Ã©.

## 9. Rate limiting

En cas de HTTP `429`, le moteur respecte `Retry-After` et retente l'appel dans la limite prÃ©vue.

## ContrÃ´les obligatoires avant passage en production

- au moins un ticket avec commentaires ;
- au moins un ticket avec piÃ¨ce jointe ;
- au moins un ticket avec image inline ;
- un ticket attribuÃ© Ã  un groupe ;
- un ticket avec demandeur ;
- une catÃ©gorie hiÃ©rarchique ;
- une relance du job sans doublon ;
- un delta qui met Ã  jour un ticket existant.
