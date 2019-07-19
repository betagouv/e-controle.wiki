# Analyse des risques
## Composants du système
* code
* les données stockées
* les dépendances
* script de déploiement

## Evènements redoutés
| **Evenements redoutés** | **Impact métier** | Sévérité |
|---------------|---------------|---------------|
| Fuite des données à la presse | Perte d'image -> perte de clients, risque juridique | *** |
| Suite à une erreur humaine des administrateurs, les données sont supprimées dans l'admin | perte de données + interruption de service -> perte de clients| *** |
| Captation de données sensibles par un Etat tiers | perte d'image -> perte de client, risque juridique | ** |
| Un hacker "script kiddies" fait un déphasage du site | Perte d'image > perte de confiance | * |
| Un attributaire de marchés publics corrompt des données déposées par un organisme contrôlé | Fausses données, Perte d'image > perte de confiance | * |

# Agilité et SSI

## Ressources 
- [Guide de l'ANSSI "Agilité & Sécurité numérique"](https://www.ssi.gouv.fr/uploads/2018/11/guide-securite-numerique-agile-anssi-pa-v1.pdf)
Exemples de documents à arriver après l'atelier sécurité :
- [Analyse des risques](https://github.com/betagouv/aplus/wiki/Analyses-de-risques)
- [Analyse des risques exemple "le taxi"](https://github.com/openmaraude/le.taxi/wiki/Analyse-des-risques)
- [ Analyse des risques renforcée "A+"](https://github.com/betagouv/aplus/wiki/Cycle-de-vie-de-la-demande-et-r%C3%B4les-des-utilisateurs) notamment la clarification des rôles et fonctionnalités par type d'utilisateurs.