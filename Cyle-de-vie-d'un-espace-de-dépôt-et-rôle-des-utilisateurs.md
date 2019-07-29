## Cycle de vie d'une demande

FAIRE SXHEMA
![image](https://user-images.githubusercontent.com/1238254/57469651-6a3c5100-7287-11e9-89a2-f14d9bc07b1a.png)

## Listes des rôles

- Contrôleurs
    - Rapporteurs
    - Vérificateurs
    - Experts
    - Contre-rapporteurs
    - agents du CAM à l'appuie des équipes de contrôle
- Contrôlés
    - Dirigeants de l'organisme interrogé
    - Assistant/e de l'organisme interrogé
- Administrateur général
    - Intrapreneur e.contrôle
    - Développeurs/se e.contrôle
    - Intégrateur de la DSI de la Cour des comptes
- Administrateur système
    - Développeurs/se de l'équipe e.contrôle

## Fonctionnalités par rôle

| |Admin Général|Contrôleurs|Contrôlés|
| -----------------------------                 |:-:|:-:|:-:|
| Connexion à l'application                     | ✔ | ✔ | ✔ |
| **Création générale**|Admin Général|Contrôleurs|Contrôlés|
| Créer un espace de dépôt                             | ✔ | ✔ | ✖ |
| Supprimer un espace de dépôt :construction:                             | ✔ | ✔ | ✖ |
| Créer un questionnaire                         | ✔ | ✔ | ✖ |
| Dupliquer un questionnaire                         | ✔ | ✖ | ✖ |
| Déposer un ou plusieurs fichiers de réponse :warning:     | ✖ | ✖ | ✔ |
| Visualisation des fichiers déposés dans l'interface web     | ✔ | ✔ | ✔ |
| Visualisation des fichiers déposés dans le webdav         | ✔ | ✔ | ✖ |
| Réception d'un email de notification lors de dépôt de pièce         | ✖ | ✔ | ✖ |
| Déplacer une pièce déposée dans la corbeille :construction:     | ✖ | ✖ | ✔ |
| **Utilisateurs**|Admin Général|Contrôleurs|Contrôlés|
| Ajouter un utilisateur | ✔ | ✔ | ✖ |
| Nommer un utilisateur "Contrôleur"                  | ✔ | ✔ | ✖ |
| Nommer un utilisateur "Organisme interrogé"                   | ✔ | ✔ | ✖ |
| Modifier la qualité et le nom d'un utilisateur| ✔ | ✔ | ✖ |
| Désactiver un utilisateur | ✔ | ✔ | ✖ |
| Supprimer un utilisateur :warning:                  | ✔ | ✖ | ✖ |
| **Stats**|Admin Général|Contrôleurs|Contrôlés|
| Voir les stats globale détaillé :construction:              | ✔ | ✖ | ✖ |

- :construction: : Fonctionnalités à venir
- :warning: Fonctionnalités sensibles pouvant entrainer le non respect des quatre principes : quérabilité, intangibilité, traçabilité et disponibilité

### Opérationnel
Administrateur système
- Accès aux serveurs
- Ajout d'un administrateur général
