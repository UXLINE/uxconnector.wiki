# 04 - Prise en main

## Objectif

Cette page dÃ©crit le parcours commun Ã  tous les connecteurs.

## 1. CrÃ©er une Connection

Depuis le menu UXConnector, crÃ©er une nouvelle connexion puis choisir le type de connecteur.

Renseigner :

- **Nom** : comprÃ©hensible et unique, par exemple `GLPI PARC 1` ;
- **Endpoint** : URL racine du systÃ¨me ;
- **Test path** : ressource lÃ©gÃ¨re et authentifiÃ©e ;
- **Authentication method** : selon le connecteur ;
- credential / configuration OAuth correspondante.

Exemple d'une connexion Zendesk configurÃ©e dans UXConnector :

![Exemple de connexion UXConnector](images/zendesk/02-uxconnector-zendesk-connection.png)

Lorsque le connecteur utilise OAuth2 Client Credentials, renseigner les champs dÃ©diÃ©s dans le bloc d'authentification :

![Configuration OAuth2 Client Credentials](images/zendesk/03-uxconnector-oauth2-client-credentials.png)

> [!WARNING]
> Ne jamais mettre un secret directement dans l'URL, dans un nom de job, un commentaire, un fichier JSON ou un champ non prÃ©vu pour les credentials.

## 2. Tester la connexion

Le test doit renvoyer un code HTTP 2xx. Certaines APIs paginÃ©es peuvent rÃ©pondre **206 Partial Content** ; ce code appartient bien Ã  la famille 2xx et peut constituer un succÃ¨s attendu.

Ne pas continuer si le test Ã©choue.

## 3. Instancier un Job

Utiliser le catalogue du connecteur lorsque le job existe dÃ©jÃ . Cela Ã©vite de ressaisir manuellement le chemin de ressource, la pagination et les mappings standards.

## 4. ContrÃ´ler le Job avant activation

VÃ©rifier :

- ressource distante ;
- sens inbound / outbound ;
- type d'objet cible ;
- champ d'identitÃ© / `match_field` ;
- mappings ;
- pagination ;
- affectation d'entitÃ© ;
- taille de page.

## 5. Tester avec un faible volume

ExÃ©cuter d'abord un pÃ©rimÃ¨tre rÃ©duit. Pour un endpoint oÃ¹ `limit` est disponible, commencer idÃ©alement par 1 puis 10 objets avant de lancer la pagination complÃ¨te.

## 6. ContrÃ´ler dans GLPI

VÃ©rifier les objets crÃ©Ã©s / mis Ã  jour, les valeurs critiques et les relations mÃ©tier. Ne pas se contenter du message `SuccÃ¨s` du job.

## 7. Rejouer une seconde fois

Le deuxiÃ¨me run est un test d'idempotence : le nombre d'objets ne doit pas augmenter si aucune nouvelle donnÃ©e n'est apparue cÃ´tÃ© source.

## 8. Activer l'exploitation rÃ©guliÃ¨re

Une fois le flux validÃ© : planifier le cron ou le mÃ©canisme prÃ©vu et documenter le responsable, la frÃ©quence, le pÃ©rimÃ¨tre et la procÃ©dure de rollback.
