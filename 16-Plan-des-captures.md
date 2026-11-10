# 16 - Plan des captures

Cette page sert de checklist pour compléter progressivement le Wiki avec les écrans réels d'UXConnector.

## Règles de préparation des captures

- masquer secrets, tokens et mots de passe ;
- masquer les données personnelles non nécessaires ;
- préférer des environnements de test ;
- ne pas afficher un domaine client si ce n'est pas nécessaire à la compréhension ;
- conserver une résolution lisible ;
- ajouter un cadre / numéro uniquement si cela facilite le mode opératoire.

## Captures déjà intégrées

- [x] création OAuth Zendesk avec secret masqué ;
- [x] Connection Zendesk ;
- [x] champs OAuth2 Client Credentials ;
- [x] [liste des connexions, formulaire de modification et gestion des interactions](04-Prise-en-main) ;
- [x] [catalogue des connecteurs](14-Catalogue-des-connecteurs) ;
- [x] [liste des jobs](04-Prise-en-main) ;
- [x] [historique, accès aux avertissements et détail de rejeu](10-Exploitation-et-supervision).

## Captures à fournir

### Connexions

- [ ] `images/connections/02-create-connection.png` - création d'une connexion ;
- [ ] `images/connections/03-test-success.png` - résultat d'un test réussi.

### GLPI High-Level

- [ ] `images/glpi-hl/01-connection-glpi-hl.png` - connexion GLPI source ;
- [ ] `images/glpi-hl/02-oauth-password.png` - paramètres OAuth2 Password ;
- [ ] `images/glpi-hl/03-jobs-six-assets.png` - les six jobs ;
- [ ] `images/glpi-hl/04-computer-job.png` - fiche job Ordinateurs ;
- [ ] `images/glpi-hl/05-execution-success.png` - exécution réussie ;
- [ ] `images/glpi-hl/06-computer-enriched.png` - asset enrichi dans la cible.

### Jobs / mappings

- [ ] `images/jobs/01-create-job.png` ;
- [ ] `images/jobs/02-field-mappings.png` ;
- [ ] `images/jobs/03-pagination.png` ;
- [ ] onglet des droits UXConnector en lecture et en modification.

### Zendesk

- [ ] `images/zendesk/04-jobs-list.png` - liste des jobs Zendesk ;
- [ ] `images/zendesk/05-ticket-imported.png` - ticket repris dans GLPI ;
- [ ] `images/zendesk/06-comments-attachments.png` - commentaires et documents ;
- [ ] `images/zendesk/07-itil-category.png` - catégorie hiérarchique reconstruite.

### Troubleshooting

- [ ] timeout PHP ;
- [ ] 404 resource path ;
- [ ] historique d'un run en échec ;
- [ ] exemple de collision / doublon contrôlé.

## Convention de nommage

```text
NN-sujet-court.png
```

Les images sont versionnées dans le dépôt Wiki afin que les liens relatifs restent stables.
