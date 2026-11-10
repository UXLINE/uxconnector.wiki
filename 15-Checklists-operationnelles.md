# 15 - Checklists opérationnelles

## Avant une nouvelle connexion

- [ ] endpoint confirmé ;
- [ ] compte technique dédié ;
- [ ] droits minimaux ;
- [ ] méthode OAuth / auth confirmée ;
- [ ] secret stocké hors documentation ;
- [ ] test path léger ;
- [ ] test de connexion 2xx.

## Avant un nouveau job

- [ ] objet cible identifié ;
- [ ] resource path confirmé ;
- [ ] JSON source observé ;
- [ ] pagination confirmée ;
- [ ] match field compris ;
- [ ] mappings contrôlés ;
- [ ] entité cible définie ;
- [ ] faible volume de test configuré.

## Après le premier run

- [ ] nombre traité cohérent ;
- [ ] échecs analysés ;
- [ ] échantillon contrôlé dans GLPI ;
- [ ] référentiels corrects ;
- [ ] aucun ID source copié comme ID cible ;
- [ ] pièces jointes / commentaires contrôlés si applicable.

## Après le deuxième run

- [ ] pas de hausse anormale du nombre d'objets ;
- [ ] ObjectLinks présents ;
- [ ] mises à jour attendues seulement ;
- [ ] pas de duplication métier.

## Avant un import massif

- [ ] sauvegarde base ;
- [ ] version UXConnector notée ;
- [ ] SHA-256 de la release noté ;
- [ ] périmètre et date de référence figés ;
- [ ] procédure de rollback ;
- [ ] fenêtre d'exécution ;
- [ ] personne responsable du contrôle post-run.

## Avant une bascule Cloud

- [ ] consolidation des quatre sources terminée ;
- [ ] doublons traités ;
- [ ] serial / UUID fiables ;
- [ ] stratégie utilisateurs / Entra / SCIM définie ;
- [ ] dump final validé ;
- [ ] règles d'inventaire cible préparées ;
- [ ] plan de redirection des agents ;
- [ ] test anti-doublon après premier inventaire Cloud.

## Recette locale de la RC2 sur GLPI 11.0.12

- [ ] Vérifier le SHA-256 et installer ou mettre à jour le plugin sur un environnement de recette.
- [ ] Vider le cache GLPI et vérifier l’affichage de l’onglet UXConnector dans les profils.
- [ ] Avec un profil en lecture seule, vérifier l’affichage des droits et le refus de la modification.
- [ ] Avec un profil administrateur, modifier un droit et vérifier sa persistance après rechargement.
- [ ] Vérifier qu’un profil disposant uniquement du droit de création de connexion peut créer, mais ne peut pas modifier une connexion existante.
- [ ] Tester la mise en file et l’enchaînement de deux jobs de faible volume. Vérifier le refus d’un double lancement du même job.
- [ ] Tester l’arrêt, la reprise et l’annulation. Vérifier qu’une exécution annulée reste visible dans l’historique sans action de reprise.
- [ ] Ouvrir un détail avec avertissements ou échecs, exporter le CSV et tester le rejeu des éléments éligibles.
