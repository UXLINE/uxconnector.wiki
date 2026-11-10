# 14 - Catalogue des connecteurs

## Catalogue livré avec 2.18.38 RC2

![Catalogue UXConnector et modèles disponibles](images/connections/05-catalogue-connecteurs.png)

| Connecteur | Authentification déclarée | Usage principal | Niveau de qualification |
|---|---|---|---|
| GLPI 11 High-Level API | OAuth2 Password | consolidation d'assets | validé sur le flux de parc utilisé en projet |
| Zendesk Support | OAuth2 Client Credentials / Bearer / Basic | migration tickets / référentiels | validé sur le scénario de migration développé |
| Jira Cloud | Bearer | projets et issues | modèles entrants, sortants et webhook, à qualifier par tenant |
| Jira Service Management Cloud | Basic / Bearer | incidents et demandes de portail | deux modèles pilotes |
| GLPI REST v1 (source GLPI 9/10) | GLPI REST v1 | télécoms, réseau et licences | trois modèles de migration à qualifier par source |
| Matrix42 Enterprise Service Management | Bearer | incidents et demandes de service | deux modèles pilotes entrants, deux modèles sortants désactivés |
| EasyVista Service Manager | Basic / Bearer | ITSM et parc | cinq modèles pilotes entrants, un modèle sortant planifié |
| Microsoft Intune | OAuth2 Client Credentials | devices → computers | template disponible, à qualifier |
| Microsoft Graph | OAuth2 Client Credentials | users → GLPI users | template disponible, à qualifier |
| MDM générique REST | Bearer / API key / Basic / OAuth2 | devices → computers | template disponible |
| ServiceNow | Basic / OAuth2 Client Credentials | incidents → tickets | modèle planifié |
| Zabbix | Bearer | hôtes → ordinateurs | connecteur référencé, transport JSON-RPC à qualifier |
| REST générique | variable | flux personnalisé | dépend de la configuration |
| API OpenAI compatible | Bearer | fonctions Copilot / Semantic | dépend du provider |

> [!WARNING]
> La présence d'un connecteur dans le catalogue ne signifie pas que tous les tenants, schémas ou variantes d'API ont été qualifiés. Toujours effectuer une recette sur l'environnement cible.

## GLPI High-Level - six jobs de parc

Les jobs de parc utilisent `asset_identity` et une pagination `count_offset` avec paramètre `start`.

## Zendesk - jobs principaux

- Users → GLPI Users ;
- Groups → GLPI Groups ;
- Organizations → GLPI Entities ;
- Catalogue des sujets → GLPI Catégories ITIL ;
- reprise initiale `status<closed` ;
- delta incrémentiel cursor-based.

Des templates de compatibilité avec des versions antérieures peuvent être présents dans le catalogue. Pour un nouveau projet, utiliser les jobs les plus récents documentés dans ce Wiki.
