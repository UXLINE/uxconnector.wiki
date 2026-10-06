# 11 - Résolution des incidents

## HTTP 404 sur un job GLPI High-Level

### Symptôme

Le test de connexion fonctionne mais le job renvoie 404.

### Contrôle

Vérifier la composition `endpoint + resource_path`.

Configuration cohérente :

```text
Endpoint      : https://glpi-source.example.tld
Resource path : /api.php/Assets/Computer?start=0&limit=100
```

Éviter d'avoir `/api.php` dans l'endpoint **et** dans le resource path, ou au contraire dans aucun des deux.

## HTTP 206 sur Computer

`206 Partial Content` est un code 2xx. Pour une API paginée, il peut constituer une réponse valide et ne doit pas être interprété automatiquement comme un échec.

## `Maximum execution time of 30 seconds exceeded`

### Cause probable

Traitement volumétrique trop long dans une requête PHP, notamment en présence de nombreux lookups de référentiels.

### Depuis 2.17.1

- cache des référentiels résolus pendant le run ;
- absence d'`update()` inutile ;
- rafraîchissement du budget d'exécution aux frontières de page lorsque possible.

### Contrôles

- taille de page ;
- nombre d'assets ;
- temps moyen par page ;
- requêtes répétitives ;
- configuration `max_execution_time` de l'environnement.

## `asset_identity` ne correspond à aucun targetField

Ce message concernait une validation antérieure qui traitait `asset_identity` comme un champ physique. En 2.16.1+, il doit être reconnu comme une stratégie d'identité virtuelle.

## Job : `0 processed, N failed`

Contrôler d'abord :

1. ressource distante ;
2. authentification ;
3. forme JSON retournée ;
4. chemin de collection ;
5. mappings ;
6. type cible ;
7. droits du profil GLPI.

## Doublons après import

Arrêter le job puis vérifier :

- clé d'identité ;
- serial / UUID / inventory number ;
- ObjectLinks ;
- origine multi-source ;
- modification récente du `match_field` ;
- normalisation des valeurs.

## HTTP 429 Zendesk

Le moteur respecte `Retry-After`. Si les 429 deviennent permanents, réduire la fréquence / concurrence et vérifier les limites du tenant.

## TLS / certificat

Si l'appel échoue avec un certificat auto-signé ou une inspection TLS d'entreprise, corriger la chaîne de confiance du système.

Ce principe s'applique notamment aux connexions Jira et, plus généralement, à tous les connecteurs HTTPS.

Lorsque l'entreprise utilise une autorité de certification intermédiaire ou une inspection TLS, intégrer la CA nécessaire dans la chaîne de confiance du système.

Ne pas désactiver globalement la vérification TLS comme solution permanente.