# Fonctionnement GUI
La GUI utiliser du Java, du Javascript (plus spécifiquement du JQuery), du HTML et du CSS. Il n'y a qu'une seule page qui sera remplie et vidée au besoin, ceci afin d'évite d'avoir à refermer et réouvrir des websockets.

A l'ouverture de la GUI, tout les morceaux de code HTML qu'on l'on aura besoin de charger (ou non) ultérieurement, sont stockés dans des variables globales.

_exemple :_
    var loginForm = null;

    $("<div>").load("/SXPManager/html/loginForm.html", function() {

    	loginForm = $(this).children();

    });

Dans cet exemple, la page contenant le formulaire de connection est chargée dans la varibale "loginForm".

## Communication Javascript/Java :
### Côté Javascript :
La gestion de la socket est réalisé par le fichier websocket.js. Ce fichier contient quatre méthodes :

→ openSocket() : qui sert à ouvrir une socket pour pouvoir communiquer avec la partie Java

→ serverReply(data) : qui capture les messages envoyés par la partie Java et les rediriger vers les bonnes méthodes.

→ sendQuery(query, content) : qui permet d'envoyer un requête dont le titre est query et qui contiendra l'objet JSON content.

→ sendQueryEmpty(query) : qui permet d'envoyer une requête sans contenu dont le titre est query.

### Côté Java :
Du côté Java, la classe Server gère l'ouverture de la websocket (Java) et de la redirection des requêtes vers les bonnes classes. Afin de simplifier le traitement des requêtes, chacune est traité par une classe différente. Afin de déclarer une nouvelle requête, il suffit de créer une classe étendant la classe abstraite AbstractInterlocutor et déclarer la nouvelle classe dans la classe Server.
Les interlocuteurs communique ensuite avec les ManagerBridge qui sert de pont entre les différents manager de l'application (partie model) et les différents interlocuteurs (partie view).

### Les requêtes :
Les requêtes sont envoyé sous la forme d'objet JSON, elles doivent toujours contenir le nom de la requête et un contenu qui lui même peut contenir toutes les informations nécessaires au traitement ou ne rien contenir du tout. Les réponses sont construites exactement de la même manière.

_exemple :_

    data = {

     	query:"loadItem",

     	content:{

     		itemKey:"1557846-35431-343861-3138-413131",

     		owner:"Eldoran"

     	}

     }

***

# Utilisation de la GUI
Lors de la première utilisation, après lancement de l'application, un onglet s'ouvre dans le navigateur par défaut proposant de se logger à l'application. Cette première page propose aussi de s'inscrire ou de régler les préférence de bootstrap (Bootstrap Settings).
## Bootstrap Setting :
Si on souhaite se connecter à d'autres utilisateurs sur un réseau local, il n'est pas utile d'utiliser le bouton Bootstrap Settings. Si par contre on souhaite rejoindre un réseau extérieur, il faut forcément passé par le réglage du bootstrap. Pour cela, il faut que l'un des utilisateurs présent sur le réseau est invité le nouveau utilisateur qui doit copier/coller la liste des ip (protocole TCP) qu'il a reçu par mail et valider. Il faut ensuite relancer l'application pour qu'elle puisse appliquer le bootstrap.
## Inscription :
En cliquant sur le bouton Registration, on accède à un formulaire d'inscription, il suffit de compléter les champs et de valider. L'interface affiche le message suivant :
« Account created locally. You must log in at least once to complete registration. »
Il faudra se connecter au moins une fois pour compléter l'inscription. Lors de la déconnexion, le compte actuel est enregistrer sur le disque dur. Ce qui signifie que même hors connexion (en restant sur la même machine) on peut travailler sur son compte, ajouter des objets, … Ces modifications ne seront prise en compte que lors de la prochaine connexion.
## Connexion :
Pour se connecter à l'application (avec ou sans une connexion au réseau), il suffit de rentrer l'identifiant et le mot de passe renseigné lors de l'inscription. Si le mot de passe est erroné ou si le compte utilisateur n'est pas trouvé, un message apparaîtra (vérifier alors que vous vous êtes correctement inscrit et que le réseau est disponible).
## My objects :
La première page qui s'affiche après la connexion est le gestionnaire des objets permettant de voir la liste des objets que l'on a déjà proposé à l'échange (en demande ou en offre).

En cliquant sur le bouton d'ajout d'objet, un formulaire d'ajout d'objet permet d'enregistrer des objets supplémentaires dans l'application.

En cliquant sur un objet existant déjà, on fait apparaître le formulaire d'édition de l'objet.


Dans les formulaire d'ajout et de modification, on a la possibilité d'ajouter une image (qui sera convertie au format base64) ou de prendre une photo via la webcam (photo qui sera convertie au format base64).
## Search Object : 
Il s'agit du moteur de recherche de l'application. Ce moteur de recherche va chercher sur le réseau des items (et uniquement des items) en se basant sur son titre. La recherche n'est pas une recherche exacte, c'est à dire qu'en recherchant "patate" on peut trouver "patate", comme "patates" ou encore "patates fraîches".

_A ajouter ultérieurement :_
La recherche améliorer dont la grammaire est définie à la page <https://github.com/pja35/p2pEngine/wiki/Recherche-Avanc%C3%A9e>
## Contracts :
Il s'agit de la page contenant la liste des contrats avec leur état (brouillon, en cours, signé ou à signer).
En cliquant sur un des contrats existant, s'il est en mode draft (brouillon) on peut l'éditer, sinon, s'il est dans un autre mode, aucun des changements ne sera sauvegardé.

On peut aussi grace à cette page créer un nouveau contrat (en indiquant ou non son titre).

Pour ajouter des objets, il faut les avoir ajouté à ses favoris.

Les contrats sont composé d'une liste d'objet, de la liste des propriétaires de ces objets (les signataires), d'une liste de régles d'échange (tel objet va de tel personne à tel autre personne) et d'une liste de clause que l'on peut définir une à une.

Le bouton **Lauch signature protocol** permet d'initialiser le protocol de signature de contrat (pour le moment Sigma protocol ou AVProtocol).

_A ajouter ultérieurement :_
* Faire en sorte que l'on puisse ajouter des objets lors de la recherche au contrat de son choix.
* Ajouter une génération de PDF pour les contrats.

## Messages :
Il s'agit là d'une sorte de boite mail en P2P, son fonctionnement est standard et similaire à la plupart des gestionnaires de mail.

## Favorites :
Les favoris servent à stocker temporairement une liste d'objets qui nous intéressent. C'est à partir de là que l'on ajoutera des objets au contrat. Les favoris peuvent être affiché sur n'importe quelle page. C'est le seul bouton du menu ayant un fonctionnement différent. Il permet de faire apparaître et disparaître les favoris.

## Menu Settings :
Il contient les sous parties suivantes :
* Bootstrap
* Profile
* Logout
* Turn Off
### Bootstrap :
Il s'agit du système permettant d'inviter des amis à utiliser l'application. Nous avons fait le choix de générer un lien du type _mailto_ plutôt que d'envoyer un mail via Java car l'identifiant et le mot de passe de l'utilisateur sont nécessaire, ce qui n'inspire par confiance.

Le mail généré sera composé des différentes adresses IP connues pour pouvoir se connecter au réseau. Sans ça, l'application sera isolée.

### Profile :
Comme son nom l'indique, il s'agit d'afficher son profil personnel et de le modifié si nécessaire. Le formulaire est similaire à celui de registration.

### Logout :
Permet de se déconnecter et de se reconnecter avec un autre compte (ou le même).

### Turn Off :
Arrête complètement l'application.

/ ! \ L'application ne semble pas s'arrêter pour le moment, il s'agit sans doute d'un thread qui continu de tourner.
