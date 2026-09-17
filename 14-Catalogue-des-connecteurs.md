# 14 - Catalogue des connecteurs

## Ã‰tat du catalogue 2.17.1

| Connecteur | Authentification dÃ©clarÃ©e | Usage principal | Niveau de qualification |
|---|---|---|---|
| GLPI 11 High-Level API | OAuth2 Password | consolidation d'assets | validÃ© sur le flux de parc utilisÃ© en projet |
| Zendesk Support | OAuth2 Client Credentials / Bearer / Basic | migration tickets / rÃ©fÃ©rentiels | validÃ© sur le scÃ©nario de migration dÃ©veloppÃ© |
| Jira Cloud | Bearer | projets / issues | template disponible, Ã  qualifier par tenant |
| Microsoft Intune | OAuth2 Client Credentials | devices â†’ computers | template disponible, Ã  qualifier |
| Microsoft Graph | OAuth2 Client Credentials | users â†’ GLPI users | template disponible, Ã  qualifier |
| MDM gÃ©nÃ©rique REST | Bearer / API key / Basic / OAuth2 | devices â†’ computers | template disponible |
| ServiceNow | Basic / OAuth2 Client Credentials | incidents â†’ tickets | template disponible |
| Zabbix | Bearer | hosts â†’ computers | template disponible |
| REST gÃ©nÃ©rique | variable | flux personnalisÃ© | dÃ©pend de la configuration |
| API OpenAI compatible | Bearer | fonctions Copilot / Semantic | dÃ©pend du provider |

> [!WARNING]
> La prÃ©sence d'un connecteur dans le catalogue ne signifie pas que tous les tenants, schÃ©mas ou variantes d'API ont Ã©tÃ© qualifiÃ©s. Toujours effectuer une recette sur l'environnement cible.

## GLPI High-Level - jobs 2.17.1

Les jobs de parc utilisent `asset_identity` et une pagination `count_offset` avec paramÃ¨tre `start`.

## Zendesk - jobs principaux

- Users â†’ GLPI Users ;
- Groups â†’ GLPI Groups ;
- Organizations â†’ GLPI Entities ;
- Sujets utilisÃ©s â†’ GLPI CatÃ©gories ITIL ;
- reprise initiale `status<closed` ;
- delta incrÃ©mentiel cursor-based.

Des templates de compatibilitÃ© avec des versions antÃ©rieures peuvent Ãªtre prÃ©sents dans le catalogue. Pour un nouveau projet, utiliser les jobs les plus rÃ©cents documentÃ©s dans ce Wiki.
