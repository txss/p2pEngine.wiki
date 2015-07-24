# GUI
![](https://github.com/pja35/p2pEngine/blob/master/build/img/sxpLogo.png)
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

