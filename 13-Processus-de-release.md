# 13 — Processus de release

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

```bash
git tag -a vX.Y.Z -m "UXConnector X.Y.Z"
git push origin vX.Y.Z
```

> [!IMPORTANT]
> Ne jamais déplacer ou recréer silencieusement un tag déjà publié. Une correction après publication doit donner lieu à un nouveau commit et, si nécessaire, une nouvelle version.

## Distribution privée

Pour une distribution contrôlée via GLPI Network, transmettre à l'éditeur le package, la version, le SHA-256 et les instances autorisées. Le mécanisme exact de `download_url` / catalogue privé doit être validé avec Teclib pour le circuit retenu.
