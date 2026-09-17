# 16 - Plan des captures

Cette page sert de checklist pour complÃ©ter progressivement le Wiki avec les Ã©crans rÃ©els d'UXConnector.

## RÃ¨gles de prÃ©paration des captures

- masquer secrets, tokens et mots de passe ;
- masquer les donnÃ©es personnelles non nÃ©cessaires ;
- prÃ©fÃ©rer des environnements de test ;
- ne pas afficher un domaine client si ce n'est pas nÃ©cessaire Ã  la comprÃ©hension ;
- conserver une rÃ©solution lisible ;
- ajouter un cadre / numÃ©ro uniquement si cela facilite le mode opÃ©ratoire.

## Captures dÃ©jÃ  intÃ©grÃ©es

Ces captures sont intÃ©grÃ©es directement dans les pages concernÃ©es avec des liens Markdown relatifs `images/...`.

- [x] crÃ©ation OAuth Zendesk avec secret masquÃ© ;
- [x] Connection Zendesk ;
- [x] champs OAuth2 Client Credentials.

## Captures Ã  fournir

### Connexions

- [ ] `images/connections/01-list-connections.png` - liste des connexions ;
- [ ] `images/connections/02-create-connection.png` - crÃ©ation d'une connexion ;
- [ ] `images/connections/03-test-success.png` - rÃ©sultat d'un test rÃ©ussi.

### GLPI High-Level

- [ ] `images/glpi-hl/01-connection-glpi-hl.png` - connexion GLPI source ;
- [ ] `images/glpi-hl/02-oauth-password.png` - paramÃ¨tres OAuth2 Password ;
- [ ] `images/glpi-hl/03-jobs-six-assets.png` - les six jobs ;
- [ ] `images/glpi-hl/04-computer-job.png` - fiche job Ordinateurs ;
- [ ] `images/glpi-hl/05-execution-success.png` - exÃ©cution rÃ©ussie ;
- [ ] `images/glpi-hl/06-computer-enriched.png` - asset enrichi dans la cible.

### Jobs / mappings

- [ ] `images/jobs/01-create-job.png` ;
- [ ] `images/jobs/02-field-mappings.png` ;
- [ ] `images/jobs/03-pagination.png` ;
- [ ] `images/jobs/04-history.png`.

### Zendesk

- [ ] `images/zendesk/04-jobs-list.png` - liste des jobs Zendesk ;
- [ ] `images/zendesk/05-ticket-imported.png` - ticket repris dans GLPI ;
- [ ] `images/zendesk/06-comments-attachments.png` - commentaires et documents ;
- [ ] `images/zendesk/07-itil-category.png` - catÃ©gorie hiÃ©rarchique reconstruite.

### Troubleshooting

- [ ] timeout PHP ;
- [ ] 404 resource path ;
- [ ] historique d'un run en Ã©chec ;
- [ ] exemple de collision / doublon contrÃ´lÃ©.

## Convention de nommage

```text
NN-sujet-court.png
```

Les images sont versionnÃ©es dans le dÃ©pÃ´t Wiki afin que les liens relatifs restent stables.
