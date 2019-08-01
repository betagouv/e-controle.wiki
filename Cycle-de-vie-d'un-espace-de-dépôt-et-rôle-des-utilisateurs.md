## Cycle de vie d'un espace de dépôt

DRAFT
![image](https://user-images.githubusercontent.com/43180136/62058135-338c2c00-b221-11e9-9fa3-2f1797771f3c.png)


## Listes des rôles

- Contrôleurs
    - Rapporteurs
    - Vérificateurs
    - Experts
    - Contre-rapporteurs
    - agents du CAM à l'appuie des équipes de contrôle
- Organismes interrogés
    - Dirigeants de l'organisme interrogé
    - Assistant/e de l'organisme interrogé
- Administrateur général
    - Intrapreneur e.contrôle
    - Développeurs/se e.contrôle
    - Intégrateur de la DSI de la Cour des comptes
    - Coach de l'équipe
- Administrateur système
    - Développeurs/se de l'équipe e.contrôle

## Fonctionnalités par rôle

Les fonctionnalités des "administreurs générals" seront à redéfinir.

| |Admin Général|Contrôleurs|Organismes interrogés|
| -----------------------------                 |:-:|:-:|:-:|
| Connexion à l'application                     | ✔ | ✔ | ✔ |
| **Création générale**|Admin Général|Contrôleurs|Organismes interrogés|
| Créer un espace de dépôt                             | ✔ | ✔ | ✖ |
| Supprimer un espace de dépôt :warning: :construction:                             | ✔ | ✔ | ✖ |
| Créer un questionnaire                         | ✔ | ✔ | ✖ |
| Dupliquer un questionnaire                         | ✔ | ✖ | ✖ |
| Déposer un ou plusieurs fichiers de réponse     | ✖ | ✖ | ✔ |
| Visualisation des fichiers déposés dans l'interface web  :warning:   | ✔ | ✔ | ✔ |
| Visualisation des fichiers déposés dans le webdav :warning:        | ✔ | ✔ | ✖ |
| Réception d'un email de notification lors de dépôt de pièce         | ✖ | ✔ | ✖ |
| Déplacer une pièce déposée dans la corbeille :construction:     | ✖ | ✖ | ✔ |
| **Utilisateurs**|Admin Général|Contrôleurs|Organismes interrogés|
| Ajouter un utilisateur :warning: | ✔ | ✔ | ✖ |
| Nommer un utilisateur "Contrôleur"                  | ✔ | ✔ | ✖ |
| Nommer un utilisateur "Organisme interrogé"                   | ✔ | ✔ | ✖ |
| Modifier la qualité et le nom d'un utilisateur| ✔ | ✔ | ✖ |
| Désactiver un utilisateur | ✔ | ✔ | ✖ |
| Supprimer un utilisateur :warning:                  | ✔ | ✖ | ✖ |
| **Stats**|Admin Général|Contrôleurs|Organismes interrogés|
| Voir les stats globale détaillé :construction:              | ✔ | ✖ | ✖ |

- :construction: : Fonctionnalités à venir
- :warning: Fonctionnalités sensibles pouvant entrainer le non respect des quatre principes : quérabilité, intangibilité, traçabilité et disponibilité

### Opérationnel
Administrateur système
- Accès aux serveurs
- Ajout d'un administrateur général
