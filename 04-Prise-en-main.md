# 04 - Prise en main

## Objectif

Cette page décrit le parcours commun à tous les connecteurs.

## 1. Créer une Connection

Depuis le menu UXConnector, créer une nouvelle connexion puis choisir le type de connecteur.

![Liste des connexions UXConnector](images/connections/01-list-connections.png)

![Création d'une nouvelle connexion](images/connections/02-create-connection.png)

Renseigner :

- **Nom** : compréhensible et unique, par exemple `GLPI PARC 1` ;
- **Endpoint** : URL racine du système ;
- **Test path** : ressource légère et authentifiée ;
- **Authentication method** : selon le connecteur ;
- credential / configuration OAuth correspondante.

Exemple d'une connexion Zendesk configurée dans UXConnector :

![Exemple de connexion UXConnector](images/zendesk/02-uxconnector-zendesk-connection.png)

Lorsque le connecteur utilise OAuth2 Client Credentials, renseigner les champs dédiés dans le bloc d'authentification :

![Configuration OAuth2 Client Credentials](images/zendesk/03-uxconnector-oauth2-client-credentials.png)

> [!WARNING]
> Ne jamais mettre un secret directement dans l'URL, dans un nom de job, un commentaire, un fichier JSON ou un champ non prévu pour les credentials.

## 2. Tester la connexion

Le test doit renvoyer un code HTTP 2xx. Certaines APIs paginées peuvent répondre **206 Partial Content** ; ce code appartient bien à la famille 2xx et peut constituer un succès attendu.

Ne pas continuer si le test échoue.

## 3. Instancier un Job

Utiliser le catalogue du connecteur lorsque le job existe déjà. Cela évite de ressaisir manuellement le chemin de ressource, la pagination et les mappings standards.

![Catalogue de templates de connecteurs](images/connections/03-connector-catalog-template.png)

![Connexion AI Agent Copilot](images/connections/04-ai-agent-copilot.png)

![Création d'un job de synchronisation](images/jobs/01-create-job.png)

![Configuration des mappings du job](images/jobs/02-field-mappings.png)

## 4. Contrôler le Job avant activation

Vérifier :

- ressource distante ;
- sens inbound / outbound ;
- type d'objet cible ;
- champ d'identité / `match_field` ;
- mappings ;
- pagination ;
- affectation d'entité ;
- taille de page.

## 5. Tester avec un faible volume

Exécuter d'abord un périmètre réduit. Pour un endpoint où `limit` est disponible, commencer idéalement par 1 puis 10 objets avant de lancer la pagination complète.

## 6. Contrôler dans GLPI

Vérifier les objets créés / mis à jour, les valeurs critiques et les relations métier. Ne pas se contenter du message `Succès` du job.

## 7. Rejouer une seconde fois

Le deuxième run est un test d'idempotence : le nombre d'objets ne doit pas augmenter si aucune nouvelle donnée n'est apparue côté source.

## 8. Activer l'exploitation régulière

Une fois le flux validé : planifier le cron ou le mécanisme prévu et documenter le responsable, la fréquence, le périmètre et la procédure de rollback.
