# 03 — Installation et mise à jour

## Prérequis

- GLPI 11.x ;
- PHP >= 8.2 ;
- accès administrateur GLPI ;
- accès au système tiers à connecter ;
- package UXConnector validé pour la version cible.

## Installation

Le package doit contenir un seul répertoire racine :

```text
uxconnector/
├── setup.php
├── hook.php
├── src/
├── front/
├── resources/
├── templates/
├── sql/
└── vendor/
```

Copier ce dossier dans :

```text
<GLPI_ROOT>/plugins/uxconnector
```

Puis dans GLPI : **Configuration > Plugins > UXConnector > Installer > Activer**.

## Mise à jour

1. sauvegarder la base GLPI ;
2. sauvegarder le dossier actuel du plugin ;
3. remplacer le dossier `plugins/uxconnector` par le contenu de la nouvelle release ;
4. **ne pas désinstaller le plugin** ;
5. dans GLPI, cliquer sur **Mettre à jour** si proposé ;
6. vider le cache si nécessaire ;
7. tester une connexion existante ;
8. lancer un job de faible volume avant une exécution massive.

Commande utile :

```bash
php bin/console cache:clear
```

> [!CAUTION]
> Désinstaller le plugin dans le cadre d'une simple mise à jour peut supprimer des données ou casser les liens de synchronisation selon le mécanisme de désinstallation de la version utilisée. Toujours faire une mise à jour in-place.

## Après mise à jour

Contrôler au minimum :

- version affichée ;
- présence des connexions ;
- présence des jobs ;
- accès aux secrets existants ;
- test d'une connexion ;
- historique d'exécution ;
- absence de duplication sur un job rejoué.
