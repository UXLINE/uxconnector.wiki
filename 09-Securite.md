# 09 - Sécurité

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
