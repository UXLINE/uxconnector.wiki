# 15 - Checklists opÃ©rationnelles

## Avant une nouvelle connexion

- [ ] endpoint confirmÃ© ;
- [ ] compte technique dÃ©diÃ© ;
- [ ] droits minimaux ;
- [ ] mÃ©thode OAuth / auth confirmÃ©e ;
- [ ] secret stockÃ© hors documentation ;
- [ ] test path lÃ©ger ;
- [ ] test de connexion 2xx.

## Avant un nouveau job

- [ ] objet cible identifiÃ© ;
- [ ] resource path confirmÃ© ;
- [ ] JSON source observÃ© ;
- [ ] pagination confirmÃ©e ;
- [ ] match field compris ;
- [ ] mappings contrÃ´lÃ©s ;
- [ ] entitÃ© cible dÃ©finie ;
- [ ] faible volume de test configurÃ©.

## AprÃ¨s le premier run

- [ ] nombre traitÃ© cohÃ©rent ;
- [ ] Ã©checs analysÃ©s ;
- [ ] Ã©chantillon contrÃ´lÃ© dans GLPI ;
- [ ] rÃ©fÃ©rentiels corrects ;
- [ ] aucun ID source copiÃ© comme ID cible ;
- [ ] piÃ¨ces jointes / commentaires contrÃ´lÃ©s si applicable.

## AprÃ¨s le deuxiÃ¨me run

- [ ] pas de hausse anormale du nombre d'objets ;
- [ ] ObjectLinks prÃ©sents ;
- [ ] mises Ã  jour attendues seulement ;
- [ ] pas de duplication mÃ©tier.

## Avant un import massif

- [ ] sauvegarde base ;
- [ ] version UXConnector notÃ©e ;
- [ ] SHA-256 de la release notÃ© ;
- [ ] pÃ©rimÃ¨tre et date de rÃ©fÃ©rence figÃ©s ;
- [ ] procÃ©dure de rollback ;
- [ ] fenÃªtre d'exÃ©cution ;
- [ ] personne responsable du contrÃ´le post-run.

## Avant une bascule Cloud

- [ ] consolidation des quatre sources terminÃ©e ;
- [ ] doublons traitÃ©s ;
- [ ] serial / UUID fiables ;
- [ ] stratÃ©gie utilisateurs / Entra / SCIM dÃ©finie ;
- [ ] dump final validÃ© ;
- [ ] rÃ¨gles d'inventaire cible prÃ©parÃ©es ;
- [ ] plan de redirection des agents ;
- [ ] test anti-doublon aprÃ¨s premier inventaire Cloud.
