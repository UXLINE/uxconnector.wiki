# 03 - Installation et mise à jour

## Prérequis

- GLPI 11.x ;
- PHP >= 8.2 ;
- accès administrateur GLPI ;
- accès au système tiers à connecter ;
- package UXConnector validé pour la version cible.

## Installation

Télécharger [l’archive de la RC2](https://github.com/UXLINE/uxconnector/releases/download/v2.18.38-rc.2/uxconnector-2.18.38-rc.2.tar.gz) et vérifier son SHA-256 dans le [processus de release](13-Processus-de-release). Pour la recette locale de cette candidate, utiliser GLPI 11.0.12.

Après extraction du fichier `.tar.gz`, l’archive contient un seul répertoire racine :

```text
uxconnector/
├── setup.php
├── hook.php
├── src/
├── front/
├── resources/
├── templates/
└── sql/
```

Copier ce dossier dans :

```text
<GLPI_ROOT>/plugins/uxconnector
```

Puis dans GLPI : **Configuration > Plugins > UXConnector > Installer > Activer**.

## Mise à jour

1. sauvegarder la base GLPI ;
2. attendre la fin des exécutions en cours et suspendre les déclenchements du plugin, puis sauvegarder son dossier actuel ;
3. remplacer le dossier `plugins/uxconnector` par le contenu de la nouvelle release ;
4. **ne pas désinstaller le plugin** ;
5. dans GLPI, cliquer sur **Mettre à jour** si proposé ;
6. vider le cache GLPI pour charger les nouveaux modèles Twig ;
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
- utilisation des credentials existants lors d’un test de connexion ;
- test d'une connexion ;
- historique d’exécution et droits de lecture ou de modification sur les profils ;
- absence de duplication sur un job rejoué.
