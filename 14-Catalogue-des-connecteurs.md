# 14 - Catalogue des connecteurs

## État du catalogue 2.17.1

| Connecteur | Authentification déclarée | Usage principal | Niveau de qualification |
|---|---|---|---|
| GLPI 11 High-Level API | OAuth2 Password | consolidation d'assets | validé sur le flux de parc utilisé en projet |
| Zendesk Support | OAuth2 Client Credentials / Bearer / Basic | migration tickets / référentiels | validé sur le scénario de migration développé |
| Jira Cloud | Bearer | projets / issues | template disponible, à qualifier par tenant |
| Microsoft Intune | OAuth2 Client Credentials | devices -> computers | template disponible, à qualifier |
| Microsoft Graph | OAuth2 Client Credentials | users -> GLPI users | template disponible, à qualifier |
| MDM générique REST | Bearer / API key / Basic / OAuth2 | devices -> computers | template disponible |
| ServiceNow | Basic / OAuth2 Client Credentials | incidents -> tickets | template disponible |
| Zabbix | Bearer | hosts -> computers | template disponible |
| REST générique | variable | flux personnalisé | dépend de la configuration |
| API OpenAI compatible | Bearer | fonctions Copilot / Semantic | dépend du provider |

> [!WARNING]
> La présence d'un connecteur dans le catalogue ne signifie pas que tous les tenants, schémas ou variantes d'API ont été qualifiés. Toujours effectuer une recette sur l'environnement cible.

## GLPI High-Level - jobs 2.17.1

Les jobs de parc utilisent `asset_identity` et une pagination `count_offset` avec paramètre `start`.

## Zendesk - jobs principaux

- Users -> GLPI Users ;
- Groups -> GLPI Groups ;
- Organizations -> GLPI Entities ;
- Sujets utilisés -> GLPI Catégories ITIL ;
- reprise initiale `status<closed` ;
- delta incrémentiel cursor-based.

Des templates de compatibilité avec des versions antérieures peuvent être présents dans le catalogue. Pour un nouveau projet, utiliser les jobs les plus récents documentés dans ce Wiki.
