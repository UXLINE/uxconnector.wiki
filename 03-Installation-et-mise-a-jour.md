# 03 - Installation et mise Ã  jour

## PrÃ©requis

- GLPI 11.x ;
- PHP >= 8.2 ;
- accÃ¨s administrateur GLPI ;
- accÃ¨s au systÃ¨me tiers Ã  connecter ;
- package UXConnector validÃ© pour la version cible.

## Installation

Le package doit contenir un seul rÃ©pertoire racine :

```text
uxconnector/
â”œâ”€â”€ setup.php
â”œâ”€â”€ hook.php
â”œâ”€â”€ src/
â”œâ”€â”€ front/
â”œâ”€â”€ resources/
â”œâ”€â”€ templates/
â”œâ”€â”€ sql/
â””â”€â”€ vendor/
```

Copier ce dossier dans :

```text
<GLPI_ROOT>/plugins/uxconnector
```

Puis dans GLPI : **Configuration > Plugins > UXConnector > Installer > Activer**.

## Mise Ã  jour

1. sauvegarder la base GLPI ;
2. sauvegarder le dossier actuel du plugin ;
3. remplacer le dossier `plugins/uxconnector` par le contenu de la nouvelle release ;
4. **ne pas dÃ©sinstaller le plugin** ;
5. dans GLPI, cliquer sur **Mettre Ã  jour** si proposÃ© ;
6. vider le cache si nÃ©cessaire ;
7. tester une connexion existante ;
8. lancer un job de faible volume avant une exÃ©cution massive.

Commande utile :

```bash
php bin/console cache:clear
```

> [!CAUTION]
> DÃ©sinstaller le plugin dans le cadre d'une simple mise Ã  jour peut supprimer des donnÃ©es ou casser les liens de synchronisation selon le mÃ©canisme de dÃ©sinstallation de la version utilisÃ©e. Toujours faire une mise Ã  jour in-place.

## AprÃ¨s mise Ã  jour

ContrÃ´ler au minimum :

- version affichÃ©e ;
- prÃ©sence des connexions ;
- prÃ©sence des jobs ;
- accÃ¨s aux secrets existants ;
- test d'une connexion ;
- historique d'exÃ©cution ;
- absence de duplication sur un job rejouÃ©.
