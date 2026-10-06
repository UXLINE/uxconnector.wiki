# 17 - Mode opératoire Jira -> GLPI

## Objectif

Connecter Jira à UXConnector afin de récupérer des objets Jira et de les transcrire dans GLPI selon les jobs disponibles dans le catalogue.

Les flux Jira ayant fait l'objet des essais portent notamment sur :

- les projets Jira ;
- les issues Jira ;
- leur création ou mise à jour dans GLPI ;
- l'idempotence des traitements ;
- l'historique d'exécution.

> [!IMPORTANT]
> La validation d'un flux Jira ne signifie pas que toutes les configurations Jira Cloud, tous les champs personnalisés ou tous les workflows sont automatiquement compatibles. Une recette doit être réalisée sur le tenant cible.

## 1. Créer la connexion

Créer une Connection de type **Jira Cloud**.

Renseigner :

- l'endpoint du tenant Jira ;
- la méthode d'authentification prévue par le template ;
- le credential dans le mécanisme sécurisé UXConnector ;
- un chemin de test léger.

Ne jamais stocker de token Jira dans un manifest, un job, le Wiki ou Git.

## 2. TLS et certificats

UXConnector doit conserver la validation TLS active.

Dans un environnement utilisant une inspection TLS d'entreprise, l'autorité de certification correspondante doit être ajoutée à la chaîne de confiance du système exécutant GLPI.

> [!CAUTION]
> Ne pas désactiver la vérification TLS pour contourner une erreur de certificat.

Ce cas a notamment été rencontré et validé avec une inspection TLS d'entreprise.

## 3. Tester la connexion

Le test doit obtenir une réponse HTTP valide et authentifiée avant la création ou l'exécution d'un job.

Ne pas poursuivre tant que :

- le DNS ;
- le routage ;
- TLS ;
- l'authentification

ne sont pas tous validés.

## 4. Jira Projects -> GLPI Projects

Le flux Projet doit être testé initialement sur un faible nombre d'objets.

Contrôler :

- le projet créé dans GLPI ;
- son nom ;
- son identifiant externe ;
- les valeurs mappées ;
- l'ObjectLink ;
- l'absence de duplication lors d'un second run.

## 5. Jira Issues -> GLPI Tickets

Le flux Issues permet de créer ou mettre à jour les tickets correspondant aux éléments Jira couverts par le job.

Contrôler au minimum :

- titre ;
- contenu ;
- statut ;
- identifiant externe ;
- ObjectLink ;
- résultat d'un second run.

## 6. Limites de qualification

Les essais réalisés valident les fonctions testées.

Les éléments suivants doivent toujours faire l'objet d'une recette adaptée au tenant :

- champs personnalisés Jira ;
- workflows spécifiques ;
- statuts personnalisés ;
- mappings de groupes et utilisateurs ;
- relations supplémentaires entre objets ;
- variantes d'authentification.

## 7. Sécurité

Le connecteur Jira bénéficie des contrôles transverses d'UXConnector 2.18.3 :

- coffre de credentials ;
- validation TLS ;
- contrôle des destinations ;
- garde-fous HTTP ;
- politiques d'écriture GLPI ;
- contrôle des droits.

La sécurité du socle ne dispense pas d'appliquer le principe du moindre privilège au compte technique Jira.

## Contrôles avant production

- [ ] connexion authentifiée validée ;
- [ ] TLS valide ;
- [ ] faible volume testé ;
- [ ] projet contrôlé dans GLPI ;
- [ ] issue contrôlée dans GLPI ;
- [ ] deuxième run sans duplication ;
- [ ] historique UXConnector contrôlé ;
- [ ] droits du compte Jira limités au besoin ;
- [ ] aucun secret présent dans Git ou la documentation.