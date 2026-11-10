# 04 - Prise en main

## Objectif

Cette page décrit le parcours commun à tous les connecteurs.

## 1. Créer une Connection

![Formulaire de modification d’une connexion Zendesk](images/connections/06-modifier-connexion.png)

Sur une connexion existante, le champ **New credential** reste vide. Laisse-le vide pour conserver le credential enregistré. Après modification de l’endpoint, de la méthode d’authentification, de la ressource de test ou du credential, refais le test avant activation.

Depuis le menu UXConnector, créer une nouvelle connexion puis choisir le type de connecteur.

Renseigner :

- **Nom** : compréhensible et unique, par exemple `GLPI PARC 1` ;
- **Endpoint** : URL racine du système ;
- **Test path** : ressource légère et authentifiée ;
- **Authentication method** : selon le connecteur ;
- credential / configuration OAuth correspondante.

> [!WARNING]
> Ne jamais mettre un secret directement dans l'URL, dans un nom de job, un commentaire, un fichier JSON ou un champ non prévu pour les credentials.

## 2. Tester la connexion

Le test doit renvoyer un code HTTP 2xx. Certaines APIs paginées peuvent répondre **206 Partial Content** ; ce code appartient bien à la famille 2xx et peut constituer un succès attendu.

Ne pas continuer si le test échoue.

## 3. Instancier un Job

Sur la fiche de la connexion, la section **Interactions** présente les modèles associés. Choisis l’entité cible et les paramètres du flux avant de cliquer sur **Create interaction**.

![Fiche de connexion et modèles d’interactions associés](images/connections/07-gerer-interactions.png)

Utiliser le catalogue du connecteur lorsque le job existe déjà. Cela évite de ressaisir manuellement le chemin de ressource, la pagination et les mappings standards.

## 4. Contrôler le Job avant activation

![Liste des jobs de synchronisation avec leur statut, leur cible et le bouton History](images/jobs/04-liste-jobs.png)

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
