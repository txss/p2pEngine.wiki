# Fonctionnement GUI
La partie graphique est en Java et Javascript (Jquery).
Il n'y a qu'une seule page html pour la GUI, ce choix permet de n'avoir rien de codé en dur. Tout ce qui s'affichera est généré par du Javascript. Le choix a été fait de mettre en place des objets JSON pour décrire le contenu des divers modules qui s'afficheront.

_exemple :_

    PageBonjour =

              {element:"div", attributes:{}, inside:[

              {element:"h1", attributes:{}, inside:[

                     {element:"text", value:"Page bonjour"},

              ]},

              {element:"p", attributes:{}, inside:[

                     {element:"text", value:"Bonjour"}

              ]}

       ]};

    $("body").append(getElement(PageBonjour));


Sur cet exemple, l'objet PageBonjour est un objet JSON qui contient un div, lui même contenant un titre et un paragraphe. Le ligne de code JQuery permet d'ajouter à l'élément body un element html généré à partir de l'objet PageBonjour.
La fonction getElement(JSONObject) est une fonction qui prend en entrée un objet JSON, correctement formé et le transforme en élément HTML.

Le fichier variables.js contient tous les objets JSON responsables de la génération des pages.
Le fichier htmlGenerator.js contient les méthodes de génération générales.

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
La première page qui s'agit après la connexion est le gestionnaire des objets permettant de voir la liste des objets que l'on a déjà proposé à l'échange (en demande ou en offre).

En cliquant sur le bouton d'ajout d'objet, un formulaire d'ajout d'objet permet d'enregistrer des objets supplémentaires dans l'application.

En cliquant sur un objet existant déjà, on fait apparaître le formulaire d'édition de l'objet.


Dans les formulaire d'ajout et de modification, on a la possibilité d'ajouter une image (qui sera convertie au format base64) ou de prendre une photo via la webcam (photo qui sera convertie au format base64).