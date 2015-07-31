L'application utilise JXTA comme interface réseau P2P. JXTA est multi-plateforme et multi-langage et utilise le format XML pour communiquer.

## Trouver des Peers
JXTA découvre d'autre peer de manière assez automatique. Il va envoyer des messages en broadcast sur le réseau local et attendre des réponses.

Pour trouver des peers qui sont autre part que sur le LAN, il faut soit :
- Connaître un peer qui est déjà connecté à un réseau de Peers sur internet
- Ajouter manuellement l'adresse d'un peer.

De manière générale, les logiciels P2P utilisent la méthode du **bootstrap** : un fichier est disponible sur un serveur connecté à Internet, contenant une liste de Peer fiable pour se connecter au réseau.
Dans notre logiciel, nous avons une interface qui sert pour le réseau et JXTA : **NetworkInterface** 
Il nous faut pouvoir distribuer notre adresse ainsi que le port d'écoute, pour que d'autre puissent nous trouver. Pour cela, la méthode `NetworkInterface.getBootStrapIp()` nous retourne notre adresse publique suivit du port d'écoute de JXTA.

Au contraire si vous connaissez l'adresse de quelqu'un, vous pouvez l'ajouter via `NetworkInterface.boot(String adresse)`. La méthode attends une chaîne de caractère comme la suivante:
tcp://adresse:port

A savoir qu'il faut configurer son PC ainsi que son routeur si l'on souhaite que quelqu'un ajoute notre adresse. Cela n'est pas nécessaire dans le sens inverse. Si votre PC peut donc être contacté depuis l'extérieur, il peut devenir un **Rendez-vous**.

## Les Advertisements
[[Lire la page sur les Advertisements|Les-advertisements]]

## Les groupes
Les groupes sont des sortes d'espace de noms. On ne peut trouver que les objets de son groupe, et seulement ceux là (pas ceux du groupe parent ou d'un sous groupe). Cela permet de créer différents groupes (différente communautés, intérêts) et sous groupes (un groupe pour chaque type de ressources, objets, utilisateurs, messages …) 

Mettre en place un groupe peut se reveler plutot fastidieux, c'est pour cela que nous avons créé une methode `NetworkInterface.addGroup(String name)`. Une fois la méthode appelée on peut retrouver le groupe avec `NetworkInterface.getGroup(String name)`. Généralement, nous avons un groupe par classe que nous souhaitons pouvoir partager sur le réseau. Par exemple le groupe pour les objets se crée de la manière suivante :
`network.addGroup(Item.class.getSimpleName())`

Il existe aussi une méthode `NetworkInterface.addGroup(String name, boolean id)`. Celle-ci crée en faite 2 groupes : name et id-name. Id-name est un groupe contenant des Advertisements condensés pour optimiser la bande passante.