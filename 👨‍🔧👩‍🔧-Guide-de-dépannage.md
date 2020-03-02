# Sommaire
- [Comment on gère le support ?](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#comment-on-g%C3%A8re-)
- [Cas les plus fréquents pour les contrôlés](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4l%C3%A9-) : 
  * ["on m'indique que mon email n'existe pas quand j'essaie de me connecter"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4l%C3%A9-on-mindique-que-mon-email-nexiste-pas-quand-jessaie-de-me-connecter)
  * ["quand je clique sur le bouton de connexion de l'email reçu, on me dit que ce lien ne fonctionne plus et qu'il faut recommencer"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4l%C3%A9-quand-je-clique-sur-le-bouton-de-connexion-de-lemail-re%C3%A7u-on-me-dit-que-ce-lien-ne-fonctionne-plus-et-quil-faut-recommencer-cest-sans-fin)
  * ["il y a certaine page d'e.contrôle qui ne s'affiche pas"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4l%C3%A9-il-y-a-certaine-page-decontr%C3%B4le-qui-ne-saffiche-pas)
  * ["quand je clique sur le bouton de connexion de l'email, mon navigateur ouvre une page blanche"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4l%C3%A9-quand-je-clique-sur-le-bouton-de-connexion-de-lemail-mon-navigateur-ouvre-une-page-blanche)
- [Cas les plus fréquents pour les contrôleurs](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-je-ne-vois-pas-lespace-de-d%C3%A9p%C3%B4t-que-mes-coll%C3%A8gues-ont-cr%C3%A9%C3%A9) :  
  * ["je ne vois pas l'espace de dépôt que mes collègues ont créé"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-je-ne-vois-pas-lespace-de-d%C3%A9p%C3%B4t-que-mes-coll%C3%A8gues-ont-cr%C3%A9%C3%A9)
  * ["j'ai publié un questionnaire par erreur"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-jai-publi%C3%A9-un-questionnaire-par-erreur)
  * ["je souhaite supprimer un espace de dépôt"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-je-souhaite-supprimer-un-espace-de-d%C3%A9p%C3%B4t)
  * ["je souhaite dupliquer un questionnaire dans un autre espace de dépôt"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-je-souhaite-dupliquer-un-questionnaire-dans-un-autre-espace-de-d%C3%A9p%C3%B4t)
  * ["Je ne peux pas ouvrir de document pdf depuis le webdav-explorateur de fichiers Windows"](https://github.com/betagouv/e-controle/wiki/👨%E2%80%8D🔧👩%E2%80%8D🔧-Guide-de-dépannage#en-tant-que-contr%C3%B4leur-je-ne-peux-pas-ouvrir-de-document-pdf-depuis-le-webdav-explorateur-de-fichiers-windows)

## Comment on gère ?
### Comment les utilisateurs peuvent nous contacter pour une assistance ?
  - répondre directement à l'email de connexion : e-controle@beta.gouv.fr
  - cliquer sur aide sur la page de connexion : e-controle@beta.gouv.fr
  - cliquer sur aide sur le bandeau : e-controle@beta.gouv.fr
Toutes ces emails convergent vers la liste de diffusion : e-controle@beta.gouv.fr
Tous les membres de l'équipe sont membres de cette liste de diffusion et sont donc destinataires des demandes d'aides des utilisateurs.
### Comment on traite ces demandes ?
Léry est le premier a prendre en charge les demandes. 
En cas d'absence, un membre de l'équipe prend la relève.
### Comment on documente les résolutions des demandes
1. On créée un issue sous GIT en essayant de renseigne : 
  - Qui demande ?
  - Quel problème ?
  - Quel navigateur ?
  - Quelle version de windows ?
  - Quelle solution alternative trouvée ?
2. On ajoute une image/capture d'écran si possible 
3. On l'affecte à un membre de l'équipe pour trouver la source du problème

## En tant que contrôlé : 
### "En tant que contrôlé, on m'indique que mon email n'existe pas quand j'essaie de me connecter"
- Il y a trois causes possibles :
  * L'équipe de contrôle a mal orthographié l'email de cet personne;
  * Cet agent essaie de se connecter alors que l'équipe ne l'a pas autorisé
  * Cet agent essaie de se connecter avec un autre email professionnel. Parfois, ils en ont deux et je ne sais pas pourquoi (exemple : louise.jura@Ch8ssieu.fr et dga@ch8ssieu.fr).
- Piste pour résoudre ce problème : 
  * Comparer l'email dans l'admin à celui de le personne qui demande de l'aide. Si il y un écart orthographique, il suffit d'informer l'équipe de contrôle afin qu'elle corrige elle-même. Nous ne sommes pas habilités à le faire.
  * S'il n'y a aucun email ou nom de personne comparable dans l'admin, il convient d'informer l'équipe de contrôle de la demande de cet utilisateur. L'équipe est la seule à pouvoir ajouter ou nom cette personne.
  * S'il y a bien le nom et le prénom de cette personne mais que l'email est différent, il convient d'inviter cette personne à se connecter avec l'email indiquer dans l'admin.

### "En tant que contrôlé, quand je clique sur le bouton de connexion de l'email reçu, on me dit que ce lien ne fonctionne plus et qu'il faut recommencer. C'est sans fin."
- Cause possible : 
  * Le SI de cette administration clique par défaut dans tous les liens des emails reçus avant qu'ils ne soient visibles pour la personne. Le lien (token) de connexion unique est alors périmée.
- Piste de solution : 
  * A venir…

### "En tant que contrôlé, il y a certaine page d'e.contrôle qui ne s'affiche pas"
- Cause possible : 
  * le firewall ne laisse pas passer le flux HTTPS de la page ou de certaines pages de « e-controle-beta.ccomptes.fr », mais pas le flux de la page « webanalytics.ccomptes.fr », utilisé par votre site, empêchant ainsi l’affichage.
- Piste de solution : 
  * Demander à leur DSI d'ajouter « *.ccomptes.fr » à leur whitelist afin de palier aux problèmes.

### "En tant que contrôlé, quand je clique sur le bouton de connexion de l'email, mon navigateur ouvre une page blanche"
- Cause possible : 
  * C'est surtout le cas pour les postes de la DGFIP/DDFIP. Ils ont conservé IE8 mais uniquement pour accéder à leur intranet. La boite email de ces agents ouvrent par défaut tous les liens contenus dans les email reçus vers IE8. Conséquence, si le lien renvoie vers le web et non vers l'intranet, une page blanche s'affiche.
De notre côté, nous pourrons constater dans l'admin qu'un token a bien été généré mais qu'il n'a pas été cliqué.
- Piste de solution : 
  * Demander à l'utilisateur de copier-coller le lien contenu dans l'email et de le coller dans Mozilla ou Chrome. C'est déjà indiqué par défaut dans l'email. En outre, nous avons un support de 5 slides si nécessaire.

## En tant que contrôleur : 
### "En tant que contrôleur, je ne vois pas l'espace de dépôt que mes collègues ont créé"
- Cause possible : 
  * Le membre de l'équipe de contrôle a mal orthographié l'email de son collègue.
- Piste de solution : 
  * Vérifier dans l'admin s'il n'y a pas deux emails comparables pour cet utilisateur. Si c'est bien le cas, il convient d'informer l'équipe de contrôle afin qu'elle corrige l'erreur. Seule l'équipe est habilitée à le faire.

### "En tant que contrôleur, j'ai publié un questionnaire par erreur"
- Cause possible : 
  * Le contrôleur a publié par erreur. L'organisme interrogé n'est pas informé du questionnaire publié et aucun document n'a été publié.
- Piste de solution : 
  * Allez dans l'admin et cocher "brouillon".

### "En tant que contrôleur, je souhaite supprimer un espace de dépôt"
- Cause possible : 
  * Le contrôleur avait créé un espace test.
- Piste de solution : 
  * En attendant le développement de la fonctionnalité, tu peux aller sur le compte de toutes les personnes affectées à cet espace de dépôt et leur retirer l'accès qu'à cet espace. Il te faudra impérativement un email de la part de l'utilisateur précisant le nom exacte de l'espace de dépôt concerné.

On peut avoir la liste des utilisateurs d'un espace avec ce lien : `<url de l'admin>/user_profiles/userprofile/?controls__id__exact=<ID de l'espace>`. 

Pour trouver l'ID de l'espace, il faut aller sur la page de l'espace dans l'admin, et regarder dans l'URL. Par exemple : `<url de l'admin>/control/control/123/change/` : l'ID est 123.

### "En tant que contrôleur, je souhaite dupliquer un questionnaire dans un autre espace de dépôt"
- Cause possible : 
  * Une enquête avec le même questionnaire pour plusieurs organismes.
- Piste de solution : 
  * Voir [ici](https://github.com/betagouv/e-controle/wiki/Assistance-pour-les-demandes-%22hotline%22-li%C3%A9es-aux-questionnaires#4-dupliquer-un-questionnaire-dans-dautres-espaces-de-d%C3%A9p%C3%B4ts)

###  "En tant que contrôleur, je ne peux pas ouvrir de document pdf depuis le webdav-explorateur de fichiers Windows"
-  Cause possible :
   * Lorsqu’un contrôleur ouvre pour la 1er fois un PDF depuis le webdav, un pop-up s’affiche dans adobe lui demandant de valider l’ouverture des doc depuis webdav ;
   * Si l’utilisateur clique sur oui, ça marchera toujours sans lui redemander.
   * Si il clique sur non, ça n’ouvrira jamais les PDF depuis le webdav et il verra toujours le pop-up reçu par cette dame.
- Piste de solution : 
   * Le problème a été résolu en suivant ce tuto : https://helpx.adobe.com/fr/acrobat/using/allow-or-block-links-internet.html 
   * Ajouter le nom de domaine du webdav + e.controle + SSL dans les sites web autorisés ou cliquer sur "Autoriser les fichiers PDF…"

## Comment on ajoute un membre à la liste de diffusion ?
Pour ajouter un membre à cette liste de diffusion, il suffit d'indiquer dans [:speech_balloon:`#incubateur-secretariat`](https://startups-detat.slack.com/messages/incubateur-secretariat):
  - /emails join "e-controle@beta.gouv.fr" "email de la personne à ajouter"
  - Exemple : /emails join e-controle@beta.gouv.fr lery.jicquel@beta.gouv.fr
La création est automatique.

## Si Problème SSL avec adobe : https://helpx.adobe.com/fr/acrobat/using/allow-or-block-links-internet.html