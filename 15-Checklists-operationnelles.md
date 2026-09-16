# 15 — Checklists opérationnelles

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
