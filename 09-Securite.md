# 09 - Sécurité

## Portée des contrôles de sécurité

Les principaux contrôles de sécurité d'UXConnector sont implémentés dans le socle commun du moteur et ne sont pas propres à Zendesk.

Ils s'appliquent notamment aux connecteurs GLPI, Jira et Zendesk lorsqu'ils utilisent les composants génériques concernés :

- stockage protégé des credentials ;
- non-réaffichage des secrets ;
- communications HTTPS et validation TLS ;
- contrôle des destinations HTTP ;
- protections contre les usages de type SSRF ;
- limitation des champs GLPI inscriptibles ;
- contrôle des droits GLPI ;
- stratégies dédiées pour les champs sensibles comme `entities_id`.

La qualification fonctionnelle de chaque connecteur reste distincte de la sécurité du socle commun.

## Niveau de qualification des principaux connecteurs

| Connecteur | Validation fonctionnelle | Sécurité 2.18.3 |
|---|---|---|
| GLPI High-Level | Flux de parc testés et opérationnels | Socle commun UXConnector |
| Jira Cloud | Projets et issues testés sur les flux qualifiés | Socle commun UXConnector + validation TLS |
| Zendesk Support | Migration et delta largement qualifiés en 2.18.3 | Socle commun + OAuth Client Credentials qualifié |

> [!NOTE]
> L'utilisation du socle de sécurité commun ne signifie pas que toutes les fonctionnalités, configurations ou variantes de tenant d'un connecteur ont été recettées.

## Secrets

UXConnector stocke les secrets via son mécanisme de coffre chiffré. Les écrans de configuration doivent permettre de conserver un credential existant sans le réafficher.

> [!CAUTION]
> Un secret qui apparaît en clair dans une capture, un export ou un dépôt Git doit être considéré comme compromis et renouvelé.

## Transport

Les credentials ne doivent pas être envoyés sur HTTP non chiffré. Utiliser HTTPS et une chaîne de certificats de confiance.

## SSRF / destinations

Le moteur contrôle les destinations afin d'éviter que la fonction de connecteur serve à joindre arbitrairement des adresses sensibles ou internes non autorisées.

## Champs GLPI inscriptibles

`TargetFieldPolicy` limite les champs autorisés. Ne pas contourner ce contrôle en ajoutant des mappings libres vers des champs sensibles.

## Entités

`entities_id` doit être piloté par la stratégie d'affectation d'entité et non par un mapping arbitraire.

## Webhooks

L'endpoint est :

```text
/plugins/uxconnector/front/webhook.php
```

Préférer le header :

```text
X-UXConnector-Webhook-Key: <clé>
```

à une clé passée dans l'URL afin de limiter l'exposition dans les logs d'accès.

## Principe du moindre privilège

Créer des comptes techniques dédiés avec les droits strictement requis. Pour un flux de lecture de parc, ne pas utiliser un compte administrateur global si un profil lecture suffit.

## Git et documentation

Avant une release :

```bash
git grep -niE 'client_secret|access_token|refresh_token|password'
```

Analyser les résultats ; les noms de champs sont légitimes, les valeurs réelles ne le sont pas.
