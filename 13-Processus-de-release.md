# 13 - Processus de release

## Candidate pour revue TECLIB

| Élément | Valeur |
|---|---|
| Version déclarée dans GLPI | `2.18.38` |
| Branche de revue | `release/2.18.38-rc.2` |
| Tag et préversion | [v2.18.38-rc.2](https://github.com/UXLINE/uxconnector/releases/tag/v2.18.38-rc.2) |
| Archive à installer | [uxconnector-2.18.38-rc.2.tar.gz](https://github.com/UXLINE/uxconnector/releases/download/v2.18.38-rc.2/uxconnector-2.18.38-rc.2.tar.gz) |
| SHA-256 de cette archive | `a6f2e7318672df7e8f7b86b244dd47007aebf6891b60d6c33b995c251a45453f` |
| Descripteur de distribution | `uxconnector-2.18.38-rc.2.xml` |
| Compatibilité déclarée | GLPI `>=11.0.0 <12.0.0` |

La RC2 est une candidate pour examen. La décision de mise à disposition sur une instance GLPI Cloud relève de TECLIB.

## Vérifier et publier un package

1. Vérifier la cohérence de `VERSION` et `setup.php`, le commit ciblé et les notes de release.
2. Construire l’archive de distribution avec un seul dossier racine `uxconnector/`. Vérifier la présence de `setup.php`, `hook.php` et `VERSION`, puis contrôler l’absence de secrets, de métadonnées Git et de fichiers temporaires.
3. Pour la revue TECLIB, joindre le fichier `.tar.gz` testé à la préversion GitHub et consigner son SHA-256.
4. Si une candidate publiée doit être corrigée, publier un nouveau commit et utiliser un nouveau tag de candidate.

Sous PowerShell :

```powershell
Get-FileHash .\uxconnector-2.18.38-rc.2.tar.gz -Algorithm SHA256
```

## Transmettre le descripteur à TECLIB

1. Publier `uxconnector-2.18.38-rc.2.xml` à la racine de la branche RC2.
2. Vérifier que sa balise `<download>` contient l’URL HTTPS directe de l’archive RC2. La balise `<num>` contient `2.18.38`.
3. Ouvrir le fichier XML dans GitHub et copier son URL via **Raw**. Vérifier que l’URL affiche le XML brut et que le téléchargement de l’archive fonctionne sans session GitHub, pour ce mode de partage public.
4. Dans le ticket, transmettre l’URL brute du XML et identifier l’instance cible. Demander la revue de la candidate avant sa mise à disposition. En cas d’hébergement privé, convenir du mécanisme d’accès avec TECLIB et transmettre les éléments d’authentification par le canal convenu.

## Contrôles et points ouverts

Sur le contenu de la RC2, PHPCS PSR-12 a remonté zéro erreur et zéro avertissement. Les 19 modèles Twig ont compilé et le préflight a passé. La [recette locale](15-Checklists-operationnelles) couvre les vérifications à effectuer dans GLPI 11.0.12.

Le contrôle des appels SQL directs relève dix appels de création de tables à l’installation et deux appels de verrouillage en fonctionnement. Leur acceptation pour la distribution Cloud reste à confirmer avec TECLIB.
