# Les principes à respecter concernant les fichiers déposés:
* quérabilité : qu’on peut aller chercher
* intangibilité : qui ne changera pas
* traçabilité : dont on connaît l’historique
* disponibilité : qu’on peut voir

# Analyse des risques

## La valeur métier (a faire en équipe)
| **Users stories** | **Disponibilité** | **Intégrité** | **Confidentialité** | **Preuve** |
|---------------|---------------|---------------|---------------|---------------|
| Un contrôleur créé un espace de dépôt ou un questionnaire |  |  | * |  |
| Un contrôleur peut créer des accès à d'autres agents (contrôleurs et contrôlés)|  | * |  | * |
| Un contrôlé peut déposer des réponses | * | * | ** | ** |
| Un contrôleur a accès aux réponses déposées | * | ** | ** |  |

/ * Besoin important / ** Besoin très important

## Composants du système que nous gérons
* code
* les données stockées
* les dépendances
* script de déploiement

## Composants tiers que nous ne gérons pas
### DSI (A vérifier avec la DSI)
* Serveurs
* Serveur d'envoi d'email
* Active Directory

# Evènements redoutés
| **Evenements redoutés** | **Impact métier** | Niveau de priorité |
|---------------|---------------|---------------|
| Fuite des données à la presse | Perte d'image -> perte de clients, risque juridique | *** |
| Suite à une erreur humaine des administrateurs, les données sont supprimées dans l'admin | perte de données + interruption de service -> perte de clients| *** |
| Captation de données sensibles par un Etat tiers | perte d'image -> perte de client, risque juridique | ** |
| Un hacker "script kiddies" fait un défaçage du site | Perte d'image > perte de confiance | * |
| Un attributaire de marchés publics corrompt des données déposées par un organisme contrôlé | Fausses données, Perte d'image > perte de confiance | * |

# Mesures existantes et besoin de sécurité
| **Evènements redoutés** | **Mesures déjà prises** | **Mesures que nous voulons mettre en place** |
|---------------|---------------|---------------|
| Fuite/captation des données | - L'utilisateur n'a accès qu'aux données de ses contrôles <br/> - Lien unique de connexion par email <br/> - Accès aux serveurs de données uniquement sur le réseau interne de la Cour <br/> - Validation obligatoire des CGU lors de la première connexion en validant les CGU <br/> - Déconnexion automatique pour les utilisateurs après une période d'inactivité de 24h sur l'application <br/>  - Traçabilité de toutes [les actions indispensables (notamment admin)](https://docs.google.com/spreadsheets/d/10XFDta6qR-xEB8OXdy8zwH0Quz82Jeve6mIW9ekbXjo/edit#gid=0) <br/> - Notifier par email, à l'équipe de contrôle, l'ajout ou la suppression d'utilisateur à leur espace de dépôt <br/> - modalités de validation si CGU MAJ | - Bloquer l'admin de l'extérieur ou double identification <br/> |
| Suppression des données | - Seul la DSI à accès aux serveurs de PROD <br/> - Sauvegarde journalière sur 30 jours en lecture seule <br/> - Accès aux serveurs de données uniquement sur le réseau interne de la Cour <br/> - Rendre impossible la modification des logs d'activités en tant qu'admin <br/> - Les droits des administrateurs de l'application sont limités à certaines données <br/> - L'accès au lien admin a été modifié |   |
| Défaçage du site | - Connexion Https (SSL) <br/> - Alerte de sécurité envoyée par GitHub sur les dépendances de l'application <br/> - Mise en œuvre de mesures de sécurité pour le header du site internet <br/> | - Quid reverse proxy <br/> - Évaluer les risques des dépendances (inventaire: [front](https://github.com/betagouv/e-controle/blob/develop/package-lock.json) et [back](https://github.com/betagouv/e-controle/blob/develop/requirements.txt)) |
| Corruption des données | - Accès aux serveurs de données uniquement sur le réseau interne de la Cour <br/> - Surveillance automatique du code sur GitHub par l'ANSSI | - Comment est sécurisée la base de donnée ? (restriction IP; mécanisme de changement de MDP de l'ADMIN) |

## Questions pour lesquels il n'y pour l'instant pas de réponse
- Faut-il inclure les adresse IP dans les Logs d'activités des utilisateurs ?
- Etre alerté si un utilisateur accède à l'application avec une IP différente de l'IP utilisée pour se connecter (nous utilisons un mode de connexion par magic link)
- [Logs système et logs juridiques](https://pad.incubateur.net/9DK1sfpMR5Wtb44903WVZQ#)


## Sécurité et tests de charge 

- [Rapport de tests de charge - acces restreint équipe e.contrôle](https://docs.google.com/presentation/d/1aP28-1rfeRza2NE96PGhGDDCEh3nbtZVJeVe6ljxBMQ/)


# Ressources 
- [Guide de l'ANSSI "Agilité & Sécurité numérique"](https://www.ssi.gouv.fr/uploads/2018/11/guide-securite-numerique-agile-anssi-pa-v1.pdf)
Exemples de documents à arriver après l'atelier sécurité :
- [Analyse des risques](https://github.com/betagouv/aplus/wiki/Analyses-de-risques)
- [Analyse des risques exemple "le taxi"](https://github.com/openmaraude/le.taxi/wiki/Analyse-des-risques)
- [ Analyse des risques renforcée "A+"](https://github.com/betagouv/aplus/wiki/Cycle-de-vie-de-la-demande-et-r%C3%B4les-des-utilisateurs) notamment la clarification des rôles et fonctionnalités par type d'utilisateurs.