# 13 - Processus de release

## Principe

Une release doit être reproductible et correspondre à un commit / tag identifié.

## Dépôt source vs package GLPI

Le dépôt conserve le code, les tests et la documentation développeur. Le ZIP de distribution doit être plus minimal et contenir uniquement ce qui est nécessaire à l'installation et à l'exploitation du plugin.

## Avant le tag

- version cohérente dans `VERSION` et `setup.php` ;
- README à jour ;
- auteur / métadonnées cohérents ;
- aucun secret ;
- tests / analyse effectués autant que l'environnement le permet ;
- working tree propre.

## Contrôles techniques avant publication

Contrôler l'état du dépôt :

```powershell
git status
git diff
```

Vérifier la version :

```powershell
Get-Content .\VERSION
Select-String -Path .\setup.php -Pattern "X.Y.Z"
```

Rechercher les secrets potentiels :

```powershell
git grep -niE "client_secret|access_token|refresh_token|password"
```

Les noms de champs peuvent être légitimes. En revanche, aucune vraie valeur de secret, token ou mot de passe ne doit être versionnée.

Exécuter les tests disponibles dans l'environnement de release. Tout test qui ne peut pas être exécuté doit être identifié et documenté.

## Build du package

Construire depuis les fichiers trackés puis ajouter `vendor/` généré à partir du `composer.lock`.

Le ZIP doit contenir :

```text
uxconnector/setup.php
uxconnector/VERSION
uxconnector/vendor/autoload.php
```

et ne doit pas contenir le dépôt `.git` ni des fichiers de credentials locaux.

## SHA-256

Sous PowerShell :

```powershell
Get-FileHash .\uxconnector-X.Y.Z.zip -Algorithm SHA256
```

Conserver le hash dans la Release.

## Tag

Commande générique :

```powershell
git tag -a vX.Y.Z -m "UXConnector X.Y.Z - description de la release"
git push origin vX.Y.Z
```

Exemple utilisé pour la release 2.18.3 :

```powershell
git tag -a v2.18.3 -m "UXConnector 2.18.3 - Security hardening and Zendesk import stabilization"
git push origin v2.18.3
```

> [!IMPORTANT]
> Ne jamais déplacer ou recréer silencieusement un tag déjà publié. Une correction après publication doit donner lieu à un nouveau commit et, si nécessaire, une nouvelle version.

## Publication de la GitHub Release

Après création et publication du tag :

1. ouvrir le dépôt UXConnector sur GitHub ;
2. ouvrir **Releases** ;
3. créer ou éditer la release correspondant au tag `vX.Y.Z` ;
4. joindre l'archive ZIP du plugin ;
5. publier le SHA-256 de l'archive ;
6. ajouter un résumé des modifications ;
7. vérifier que le ZIP correspond exactement au tag publié.

> [!IMPORTANT]
> Une release publiée doit rester reproductible. Ne pas remplacer silencieusement le contenu d'un tag déjà publié.

## Distribution privée

Pour une distribution contrôlée via GLPI Network, transmettre à l'éditeur le package, la version, le SHA-256 et les instances autorisées. Le mécanisme exact de `download_url` / catalogue privé doit être validé avec Teclib pour le circuit retenu.
