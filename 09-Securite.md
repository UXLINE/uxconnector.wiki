# 09 - SÃ©curitÃ©

## Secrets

UXConnector stocke les secrets via son mÃ©canisme de coffre chiffrÃ©. Les Ã©crans de configuration doivent permettre de conserver un credential existant sans le rÃ©afficher.

> [!CAUTION]
> Un secret qui apparaÃ®t en clair dans une capture, un export ou un dÃ©pÃ´t Git doit Ãªtre considÃ©rÃ© comme compromis et renouvelÃ©.

## Transport

Les credentials ne doivent pas Ãªtre envoyÃ©s sur HTTP non chiffrÃ©. Utiliser HTTPS et une chaÃ®ne de certificats de confiance.

## SSRF / destinations

Le moteur contrÃ´le les destinations afin d'Ã©viter que la fonction de connecteur serve Ã  joindre arbitrairement des adresses sensibles ou internes non autorisÃ©es.

## Champs GLPI inscriptibles

`TargetFieldPolicy` limite les champs autorisÃ©s. Ne pas contourner ce contrÃ´le en ajoutant des mappings libres vers des champs sensibles.

## EntitÃ©s

`entities_id` doit Ãªtre pilotÃ© par la stratÃ©gie d'affectation d'entitÃ© et non par un mapping arbitraire.

## Webhooks

L'endpoint est :

```text
/plugins/uxconnector/front/webhook.php
```

PrÃ©fÃ©rer le header :

```text
X-UXConnector-Webhook-Key: <clÃ©>
```

Ã  une clÃ© passÃ©e dans l'URL afin de limiter l'exposition dans les logs d'accÃ¨s.

## Principe du moindre privilÃ¨ge

CrÃ©er des comptes techniques dÃ©diÃ©s avec les droits strictement requis. Pour un flux de lecture de parc, ne pas utiliser un compte administrateur global si un profil lecture suffit.

## Git et documentation

Avant une release :

```bash
git grep -niE 'client_secret|access_token|refresh_token|password'
```

Analyser les rÃ©sultats ; les noms de champs sont lÃ©gitimes, les valeurs rÃ©elles ne le sont pas.
