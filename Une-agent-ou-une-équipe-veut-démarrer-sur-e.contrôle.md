# **Pourquoi lire cette fiche ?**
- Si un agent ou une équipe des JF, vous demander comment démarrer sur e.contrôle.

**Pour le reste, les équipes sont dorénavant autonomes**
- si une équipe de contrôle vous demande l'ouverture d'un espace de dépôt pour un contrôle 
- si une équipe de contrôle vous demande la création d'un questionnaire (premier ou suivants)
- si une équipe de contrôle vous demande la création de comptes contrôlés ou contrôleurs.
- si une équipe de contrôle vous demande l'accès au webdav (explorateur de fichiers Windows) 

# Message à leur envoyer :

_Bonjour,_

_e.contrôle vous permet de récolter plus facilement les réponses à vos questionnaires._

_Pour démarrer, vous pouvez vous connecter à e.contrôle : https://e-controle-beta.ccomptes.fr/_

_Vous pourrez ainsi :_

_1.     Créer autant d'espace de dépôt que vous le souhaitez. Ils seront étanches et indépendants les uns des autres._

_2.	Ajouter les membres de votre équipe de contrôle à chaque espace de dépôt_

_3.	Créer votre premier questionnaire_

_4.	Ajouter les agents chargés de déposer les réponses_

_Retrouvez sur [SESAM](https://lintranet-sesam.ccomptes.fr/collection/e-controle?q=node/1144), une [présentation générale pour démarrer](https://lintranet-sesam.ccomptes.fr/sites/default/files/ged/Ressources/Aide_aux_outils/Supports/E_controle/2019.07.19_Premiers_Pas_EC.pdf)._   
_Enfin, n’hésitez pas à revenir vers nous,_

_Cdt,_


_L'équipe e.contrôle_

# L'agent ou l'équipe souhaite dupliquer un questionnaire identique dans plusieurs espaces de dépôt

Pré-requis: le questionnaire sera identique à 100% dans chaque espace de dépôt.

1. Lui demander de créer tous les espaces de dépôt nécessaire ;
2. Lui demander de créer ce questionnaire (jusqu'à publication) au moins une fois dans un seul espace de dépôt ;
3. Lui demander la liste des espaces de dépôt devant contenir ce questionnaire ;
4. Nous dupliquons soit un à un soit via la méthode "megacontrôle"

## Dupliquer juste une fois : 
1. Etape 1 - questionnaires
![Etape 1 - questionnaires](https://user-images.githubusercontent.com/43180136/62031664-34ed3280-b1e8-11e9-8873-1ad7c4ff04b9.png)
2. Etape 2 - cliquer sur le questionnaire à dupliquer
![Etape 2 - cliquer sur le questionnaire à dupliquer](https://user-images.githubusercontent.com/43180136/62031702-4cc4b680-b1e8-11e9-834a-bc2838e6ce0a.png)
3. Etape 3 - Changer "contrôle" par celui que l'on souhaite rendre destinataire
![Etape 3 - Changer "contrôle" par celui que l'on souhaite rendre destinataire](https://user-images.githubusercontent.com/43180136/62031803-7bdb2800-b1e8-11e9-9dba-db5980d99299.png)
4. Etape 4 - Cliquer sur "enregistrer en tant que nouveau" .


## Dupliquer dans plusieurs espaces de dépôt à la fois

Pré-requis : le nom de la procédure de contrôle doit être identique pour chaque espace de dépôt devant recevoir ce questionnaire.
1. Etape 1 - questionnaires
![Etape 1 - questionnaires](https://user-images.githubusercontent.com/43180136/62031664-34ed3280-b1e8-11e9-8873-1ad7c4ff04b9.png)
2. Etape 2 - cocher le questionnaire à dupliquer
![Etape 2 - cocher le questionnaire à dupliquer](https://user-images.githubusercontent.com/43180136/62031702-4cc4b680-b1e8-11e9-834a-bc2838e6ce0a.png)
3. Etape 3 - cliquer sur "megacontrôle"
![Etape 3 - cliquer sur "megacontrôle"](https://user-images.githubusercontent.com/43180136/62031993-e5f3cd00-b1e8-11e9-90d4-2c920b126535.png)
4. Etape 4 - vérifier que le nombre d'espace dans le quel le questionnaire sera dupliqué correspond au nombre indiqué par l'équipe de contrôle
5. Etape 5 - valider

________________________________________________________________________________

# **Dorénavant les équipes de contrôle sont autonomes pour la suite.**

# 1. Créer un contrôle

**Pré-requis: l'équipe de contrôle vous indique le nom de la procédure et de l'organisme contrôlé.**

## 1.1. Connection à Django administration
## 1.2. Accueil/Control/Controles - Ajouter
![image](https://user-images.githubusercontent.com/43180136/56131744-9adee280-5f88-11e9-80f0-d41d8a19501f.png)
### 1.2.1. Remplir “Title” selon les cas : Jugement des comptes/Contrôle des comptes et de la gestion/ Contrôle budgétaire - Organismes - Chambre/CRC - Année d’ouverture
### 1.2.2. Code de référence : JUG/CCG/CB_ANNEE_TYPE D’ORGANISME_NOM ORGA
Il servira pour le nommage du dossier dans webdav;
![image](https://user-images.githubusercontent.com/43180136/56131774-b2b66680-5f88-11e9-8694-6a120bf1ebc9.png)
### 1.2.3 Créer un utilisateur (contrôleur) et lui affecter ce contrôle
### 1.2.4 Envoyer email à l'utilisateur: 
_Bonjour,_

_Le contrôle vient d’être ouvert._
_Vous pouvez :_
_1.	Vous connecter à e.contrôle : https://e-controle-beta.ccomptes.fr/_
_2.	Ajouter les membres de votre équipe de contrôle_
_3.	Créer votre premier questionnaire_
_4.	Ajouter les agents chargés de déposer les réponses _

_N’hésitez pas à revenir vers nous,_

_Cdt,_

# 2. Créer un questionnaire 

**Pré-requis : l'équipe de contrôle vous adresse le questionnaire au format word.**

## 2.1 QUESTIONNAIRES :
![image](https://user-images.githubusercontent.com/43180136/56131820-d5e11600-5f88-11e9-91a5-7631a2345f16.png)
### 2.1.1 Ajouter un questionnaire
 - Titre : “Questionnaire n°x - Jugement des comptes - Commune de XX
 - Description : Rappeler les principales infos: Type de contrôle, organisme contrôlé, exercices concernées, Chambre ou CRC ou ne rien mettre
 - Fichier : charger le document pdf ou word transmis par l'équipe de contrôle
 - Échéance : Date limite de dépôt
 - Contrôle : sélectionner le contrôle concerné

### 2.1.2 Enregistrer

## 2.2. Créer un thème (Accueil/Control/Thèmes) et ses questions :
![image](https://user-images.githubusercontent.com/43180136/56131910-04f78780-5f89-11e9-9f77-230a61d4714c.png)
### 2.2.1. Ajouter thème
 - Titre : indiquer le titre du thème
 - Questionnaire : rattacher au bon questionnaire
 - Description : Rédiger les questions les une après les autres
 - Enregistrer
![image](https://user-images.githubusercontent.com/43180136/56131862-ef825d80-5f88-11e9-909e-36e2382f8b7d.png)

## 2.3 Ajouter une annexe (Accueil/ Control/Questions) :
![image](https://user-images.githubusercontent.com/43180136/56131957-235d8300-5f89-11e9-8709-d1c8cc808d5c.png)
### 2.3.1 Ajouter annexe à une question
 - Filtrer par questionnaire
 - Filtrer par thème
 - Thème : choisir le bon thème
 - Sélectionner la question
 - Ajouter annexe à la question
 - Enregistrer
![image](https://user-images.githubusercontent.com/43180136/56132000-38d2ad00-5f89-11e9-9a96-58e67e7497e0.png)

## **2.4 Faire valider le questionnaire à l'équipe de contrôle et attendre leur confirmation**  

# 3. Ajouter un utilisateur
![image](https://user-images.githubusercontent.com/43180136/56132039-4ab45000-5f89-11e9-9467-0f6ca25d5783.png)
## 3.1 Accueil / Authentification et autorisation /Utilisateur
 - Nom d’utilisateur : email de l'utilisateur
 - Mot de passe: en indiquer un au hasard mais ça n'a pas d'importance (ce n'est pas lié à une fonctionnalité)
 - Profile type : organisme contrôlé ou contrôleur
 - Contrôle : sélectionner
 - organisme : écrire le nom de l'organisme (exemple : Commune de Poissy ou Pôle emploi)
### Pour les équipes de contrôle UNIQUEMENT
 - Cocher "envoi rapport de fichiers"
 - Login sur l'activité directory de la Cour : renseigner pnom (première lettre du prénom suivi du nom)
C'est indispensable pour connecter le webdav - [Voir procédure](https://github.com/betagouv/e-controle/wiki/Connecter-via-webdav)
## 3.2 Suite
 - Prénom
 - Nom
 - email
## 3.3 Enregistrer
## 3.4 Communiquer le lien e-controle-beta.ccomptes.fr à l'équipe de contrôle

