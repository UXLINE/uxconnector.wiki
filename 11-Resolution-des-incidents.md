# 11 - RÃ©solution des incidents

## HTTP 404 sur un job GLPI High-Level

### SymptÃ´me

Le test de connexion fonctionne mais le job renvoie 404.

### ContrÃ´le

VÃ©rifier la composition `endpoint + resource_path`.

Configuration cohÃ©rente :

```text
Endpoint      : https://glpi-source.example.tld
Resource path : /api.php/Assets/Computer?start=0&limit=100
```

Ã‰viter d'avoir `/api.php` dans l'endpoint **et** dans le resource path, ou au contraire dans aucun des deux.

## HTTP 206 sur Computer

`206 Partial Content` est un code 2xx. Pour une API paginÃ©e, il peut constituer une rÃ©ponse valide et ne doit pas Ãªtre interprÃ©tÃ© automatiquement comme un Ã©chec.

## `Maximum execution time of 30 seconds exceeded`

### Cause probable

Traitement volumÃ©trique trop long dans une requÃªte PHP, notamment en prÃ©sence de nombreux lookups de rÃ©fÃ©rentiels.

### En 2.17.1

- cache des rÃ©fÃ©rentiels rÃ©solus pendant le run ;
- absence d'`update()` inutile ;
- rafraÃ®chissement du budget d'exÃ©cution aux frontiÃ¨res de page lorsque possible.

### ContrÃ´les

- taille de page ;
- nombre d'assets ;
- temps moyen par page ;
- requÃªtes rÃ©pÃ©titives ;
- configuration `max_execution_time` de l'environnement.

## `asset_identity` ne correspond Ã  aucun targetField

Ce message concernait une validation antÃ©rieure qui traitait `asset_identity` comme un champ physique. En 2.16.1+, il doit Ãªtre reconnu comme une stratÃ©gie d'identitÃ© virtuelle.

## Job : `0 processed, N failed`

ContrÃ´ler d'abord :

1. ressource distante ;
2. authentification ;
3. forme JSON retournÃ©e ;
4. chemin de collection ;
5. mappings ;
6. type cible ;
7. droits du profil GLPI.

## Doublons aprÃ¨s import

ArrÃªter le job puis vÃ©rifier :

- clÃ© d'identitÃ© ;
- serial / UUID / inventory number ;
- ObjectLinks ;
- origine multi-source ;
- modification rÃ©cente du `match_field` ;
- normalisation des valeurs.

## HTTP 429 Zendesk

Le moteur respecte `Retry-After`. Si les 429 deviennent permanents, rÃ©duire la frÃ©quence / concurrence et vÃ©rifier les limites du tenant.

## TLS / certificat

Si l'appel Ã©choue avec un certificat auto-signÃ© ou une inspection TLS d'entreprise, corriger la chaÃ®ne de confiance du systÃ¨me. Ne pas dÃ©sactiver globalement la vÃ©rification TLS comme solution permanente.
