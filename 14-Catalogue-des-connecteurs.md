# 14 - Catalogue des connecteurs

## État du catalogue 2.18.3

| Connecteur | Authentification déclarée | Usage principal | Niveau de qualification |
|---|---|---|---|
| GLPI 11 High-Level API | OAuth2 Password | consolidation d'assets | flux de parc testés et opérationnels ; sécurité commune 2.18.3 |
| Zendesk Support | OAuth2 Client Credentials / Bearer / Basic | migration tickets / référentiels | campagne de validation 2.18.3 la plus complète sur le scénario Zendesk qualifié |
| Jira Cloud | Bearer | projets / issues | projets et issues testés et fonctionnels sur les flux qualifiés ; qualification tenant toujours requise |
| Microsoft Intune | OAuth2 Client Credentials | devices -> computers | template disponible, à qualifier |
| Microsoft Graph | OAuth2 Client Credentials | users -> GLPI users | template disponible, à qualifier |
| MDM générique REST | Bearer / API key / Basic / OAuth2 | devices -> computers | template disponible |
| ServiceNow | Basic / OAuth2 Client Credentials | incidents -> tickets | template disponible |
| Zabbix | Bearer | hosts -> computers | template disponible |
| REST générique | variable | flux personnalisé | dépend de la configuration |
| API OpenAI compatible | Bearer | fonctions Copilot / Semantic | dépend du provider |

> [!IMPORTANT]
> Le niveau de qualification fonctionnelle et le niveau de sécurité du moteur sont deux notions distinctes. GLPI, Jira et Zendesk utilisent les contrôles de sécurité communs d'UXConnector 2.18.3. La profondeur de recette métier varie en revanche selon le connecteur et le scénario testé.


> [!WARNING]
> La présence d'un connecteur dans le catalogue ne signifie pas que tous les tenants, schémas ou variantes d'API ont été qualifiés. Toujours effectuer une recette sur l'environnement cible.

## GLPI High-Level - jobs

Les jobs de parc utilisent `asset_identity` et une pagination `count_offset` avec paramètre `start`.

## Jira - flux qualifiés

Les essais réalisés couvrent notamment :

- Jira Projects -> GLPI Projects ;
- Jira Issues -> GLPI Tickets ;
- création / mise à jour ;
- second run et idempotence ;
- historique d'exécution ;
- validation TLS.

Une recette reste nécessaire sur chaque tenant Jira, en particulier pour les champs personnalisés, workflows, statuts et mappings spécifiques.

## Zendesk - jobs principaux

- Users -> GLPI Users ;
- Groups -> GLPI Groups ;
- Organizations -> GLPI Entities ;
- Sujets utilisés -> GLPI Catégories ITIL ;
- reprise initiale `status<closed` ;
- delta incrémentiel cursor-based.

Des templates de compatibilité avec des versions antérieures peuvent être présents dans le catalogue. Pour un nouveau projet, utiliser les jobs les plus récents documentés dans ce Wiki.
