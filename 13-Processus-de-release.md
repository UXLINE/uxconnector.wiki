# 13 - Processus de release

## Principe

Une release doit Ãªtre reproductible et correspondre Ã  un commit / tag identifiÃ©.

## DÃ©pÃ´t source vs package GLPI

Le dÃ©pÃ´t conserve le code, les tests et la documentation dÃ©veloppeur. Le ZIP de distribution doit Ãªtre plus minimal et contenir uniquement ce qui est nÃ©cessaire Ã  l'installation et Ã  l'exploitation du plugin.

## Avant le tag

- version cohÃ©rente dans `VERSION` et `setup.php` ;
- README Ã  jour ;
- auteur / mÃ©tadonnÃ©es cohÃ©rents ;
- aucun secret ;
- tests / analyse effectuÃ©s autant que l'environnement le permet ;
- working tree propre.

## Build du package

Construire depuis les fichiers trackÃ©s puis ajouter `vendor/` gÃ©nÃ©rÃ© Ã  partir du `composer.lock`.

Le ZIP doit contenir :

```text
uxconnector/setup.php
uxconnector/VERSION
uxconnector/vendor/autoload.php
```

et ne doit pas contenir le dÃ©pÃ´t `.git` ni des fichiers de credentials locaux.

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
> Ne jamais dÃ©placer ou recrÃ©er silencieusement un tag dÃ©jÃ  publiÃ©. Une correction aprÃ¨s publication doit donner lieu Ã  un nouveau commit et, si nÃ©cessaire, une nouvelle version.

## Distribution privÃ©e

Pour une distribution contrÃ´lÃ©e via GLPI Network, transmettre Ã  l'Ã©diteur le package, la version, le SHA-256 et les instances autorisÃ©es. Le mÃ©canisme exact de `download_url` / catalogue privÃ© doit Ãªtre validÃ© avec Teclib pour le circuit retenu.
