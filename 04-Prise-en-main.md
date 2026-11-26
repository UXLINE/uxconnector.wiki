# Créer une connexion et sa première interaction

Dans UXConnector, une **connexion** contient l’adresse et l’authentification d’un système. Une **interaction** (ou *job*) décrit un flux qui utilise cette connexion. Chaque passage du flux crée une **exécution**, identifiable dans **History**. Une même connexion Zendesk peut ainsi porter une interaction pour les groupes et une autre pour les tickets.

Ce parcours suit un exemple de bout en bout sur **UXConnector 2.18.39**. On y lit les groupes d’un Zendesk de recette pour les rapprocher de ceux d’une entité GLPI. Les boutons sont cités tels qu’ils apparaissent dans le plugin.

## 1. Créer et tester la connexion

1. Dans GLPI, ouvrir **Outils > UXConnector > Connections**, puis **New connection**. Utiliser un profil qui peut créer et modifier les connexions et les interactions dans l’entité de recette.
2. Choisir **Zendesk Support** dans **Connection type**. Compléter les champs ci-dessous avec les valeurs de l’environnement de recette. Le test utilise une ressource légère du système distant.
3. Cliquer sur **Create connection**, puis sur **Test** dans la fiche ou dans la liste des connexions. Vérifier le message de retour. Un HTTP 2xx valide l’accès à la ressource de test. En cas de 401 ou 403, vérifier l’authentification, les autorisations du compte et la ressource, puis refaire **Test**.
4. Après le test réussi, cliquer sur **Activate** sur la connexion. Le statut actif permet d’activer ses interactions.

| Champ | Exemple ou valeur à renseigner |
|---|---|
| **Name** | `Zendesk - Recette`, pour distinguer cette connexion de la production |
| **Endpoint** | `https://<sous-domaine>.zendesk.com`, avec le sous-domaine réel de recette |
| **Test path** | `/api/v2/users/me.json` |
| **Authentication method** | **OAuth2 - Client Credentials** si le client Zendesk est configuré pour ce mode |
| **OAuth2 Client Credentials** | **Token URL** = `https://<sous-domaine>.zendesk.com/oauth/tokens`. Renseigner **Client ID** et **Client secret** du client de recette, puis `read` dans **Scope** |

![Formulaire New connection avec le choix du connecteur, l’endpoint et la méthode d’authentification](images/connections/02-create-connection.png)

Pour modifier la connexion, ouvrir **Connections > Edit**. À protocole, hôte, port et méthode d’authentification identiques, laisser les champs de secrets vides conserve les identifiants enregistrés. Un changement d’origine ou de méthode demande de nouveaux identifiants. Après modification de l’endpoint, du chemin de test ou des identifiants, refaire **Test**, puis **Activate** si proposé.

## 2. Créer une interaction depuis le catalogue

1. Sur la ligne de la connexion, cliquer sur **Interactions**. Dans la fiche, repérer **2 - Zendesk Groups → GLPI Groups**. Les interactions déjà créées à partir de ce modèle apparaissent sous son titre. Vérifier leur entité avant d’en créer une nouvelle.
2. Dans **GLPI entity ID / source scope**, renseigner l’ID de l’entité GLPI qui recevra les groupes. Dans **Groupes par page**, conserver par exemple `100`. Cette valeur règle la taille des pages. UXConnector suit le lien vers la page suivante jusqu’à la fin de la collection. Pour limiter le premier essai à quelques groupes, utiliser une source de recette qui contient uniquement ces groupes.
3. **Décocher Activate immediately** pour contrôler la configuration avant le premier passage. Cette case est précochée si la connexion est active. Cliquer sur **Create interaction**. Une nouvelle ligne apparaît avec son numéro et le statut **Brouillon**.
4. Ouvrir la fiche en cliquant sur le nom de l’interaction. Vérifier les valeurs du tableau. Si plusieurs groupes GLPI portent le même nom dans le périmètre, résoudre l’ambiguïté avant l’import.
5. Pour décider de l’heure du premier essai, ouvrir **Edit interaction**, puis **Planification du job**. Décocher **Passages automatiques activés** et cliquer sur **Save changes**. Le job conserve son statut **Brouillon** jusqu’à son activation.

| Contrôle dans la fiche | Valeur attendue pour l’exemple Groupes |
|---|---|
| Sens, déclencheur et cible | Entrant, interrogation de l’API (*polling*), objet GLPI Groupe |
| Ressource et collection | `/api/v2/groups.json?per_page=100` si la taille choisie est 100. Collection `groups` |
| Navigation entre les pages | Stratégie `next_link`, champ de réponse `next_page` |
| Identité et rapprochement | `id` identifie le groupe dans Zendesk. Le champ GLPI `name` sert au premier rapprochement |
| Correspondance des champs | `name` Zendesk alimente `name` GLPI, champ obligatoire |

![Fiche de connexion Zendesk avec les modèles d’interactions et les jobs existants](images/connections/07-gerer-interactions.png)

## 3. Construire une interaction pour une API sans modèle

Depuis la fiche de connexion, choisir **Advanced custom REST interaction**. Pour un flux entrant déclenché par interrogation de l’API, voici un exemple entièrement fictif. Il suppose que l’API métier renvoie une liste complète de la forme `{"groups":[{"id":"G-001","name":"Support recette"}]}` sur une seule page.

| Section du formulaire | Saisie pour cet exemple |
|---|---|
| **1. Interaction** | Donner un nom, sélectionner la connexion de l’API métier, puis **External system → GLPI - scheduled REST polling**. Choisir Groupe, saisir `groupe_metier` dans **External object type**, `name` dans **GLPI match field** et `id` dans **External ID JSON path** |
| **2A. Polling / inbound REST settings** | **Resource path** = `/api/groups`, **Collection JSON path** = `groups`, **Pagination strategy** = **None**. Pour une API paginée, choisir sa stratégie réelle et renseigner ses paramètres |
| **2B. External → GLPI field mappings** | Sur une même ligne, saisir `name` en source, `name` en cible et cocher **Required**. Le volet **Allowed GLPI target fields** liste les champs utilisables pour chaque objet |
| **3. Entity / source scope** | Choisir **Fixed**, puis saisir l’ID de l’entité de recette dans **Fixed entity ID** |
| **Planification du job** | Décocher les passages automatiques pour le premier essai, puis cliquer sur **Create interaction** |

Reprendre ensuite le parcours ci-dessous. Pour un webhook entrant ou un événement GLPI sortant, choisir le mode correspondant dans **1. Interaction**. Le premier essai de ces modes se déclenche en envoyant l’événement prévu par le flux.

## 4. Exécuter et vérifier le résultat dans GLPI

1. Depuis **Interactions**, repérer le job par son nom et son entité, puis cliquer sur **Activate** sur sa ligne. Pour ce flux de polling, cliquer une fois sur **Run now**. Relever le numéro d’exécution affiché.
2. Ouvrir **History** sur cette même ligne. Actualiser la page jusqu’au traitement de l’exécution. Regarder **Created**, **Updated**, **Skipped**, **Warnings** et **Failed**. Si le passage reste en attente ou présente des erreurs, suivre le [guide de l’historique et du rejeu](10-Exploitation-et-supervision).
3. Dans **Administration > Groupes**, sélectionner l’entité de recette et retrouver un groupe par son nom. Vérifier son entité et la présence d’une seule fiche pour le groupe source.
4. Pour cet exemple Groupes, lancer un second **Run now** sur la même source de recette, sans modification entre les deux passages. Le résultat attendu est **0 nouvelle création** et la même fiche GLPI. Ce contrôle détecte un mauvais rapprochement avant d’élargir le périmètre.
5. Si une synchronisation récurrente est prévue, mettre le job en **Pause**, ouvrir **Edit interaction**, cocher **Passages automatiques activés** et régler le délai après la fin du dernier passage. Le champ du premier passage utilise l’UTC. Enregistrer, puis cliquer sur **Activate** sur le job.

![Liste des interactions avec le statut du job et le bouton History](images/jobs/04-liste-jobs.png)

Pour poursuivre avec un autre flux, consulter [GLPI vers GLPI](05-Mode-operatoire-GLPI-vers-GLPI), [Zendesk vers GLPI](06-Mode-operatoire-Zendesk-vers-GLPI) ou [le catalogue des connecteurs](14-Catalogue-des-connecteurs).
