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

Dans **Administration > Profils**, l’onglet UXConnector distingue les droits des connexions et ceux des jobs. La RC2 affiche la matrice native des droits GLPI dans un formulaire Twig. Le droit de lecture du profil permet de consulter l’onglet. La modification exige le droit de mise à jour du profil.

Le formulaire de connexion contrôle séparément les droits de création et de modification. Les actions **Stop**, **Resume** et **Cancel** exigent le droit de mise à jour des jobs et une requête POST avec jeton CSRF dans GLPI 11. Le téléchargement CSV des échecs neutralise les préfixes que les tableurs peuvent interpréter comme des formules.

Créer des comptes techniques dédiés avec les droits strictement requis. Pour un flux de lecture de parc, ne pas utiliser un compte administrateur global si un profil lecture suffit.

## Git et documentation

Avant une release :

```bash
git grep -niE 'client_secret|access_token|refresh_token|password'
```

Analyser les résultats ; les noms de champs sont légitimes, les valeurs réelles ne le sont pas.
