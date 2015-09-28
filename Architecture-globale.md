# Architecture globale

## 1. Les différents Packages

### 1.1. Package Model

Le package « model » contient tout ce qui est nécessaire (et indispensable) au bon
fonctionnement de l'application. Il s'agit du coeur de l'application. Il est lui même divisé en sous-packages tel que « communication », « data », etc. Si l'application devait être intégrée à une application plus grande, c'est cette partie qu'il faudrait conserver.

### 1.2. Package Util

Le package « util » contient tout ce que l'on peut avoir besoin d'utiliser mais qui peut (et doit
pouvoir) être modifié très facilement. Nous trouverons dans ce package, par exemple, les différentes
Constantes que nous utilisons dans l'application (exemple : temps maximum de recherche sur le
réseau). Il contient aussi un sous-package nommé « secure » qui contient les outils nécessaires au
cryptage, à la signature, au décryptage et autre des données. Nous avons fait le choix de laisser le
package « secure » dans le package « util » car l'application ne doit pas être dépendante des
protocoles de cryptage qu'elle utilise. Ainsi si une personne n'est pas satisfaite du protocole de
cryptage symétrique (actuellement Serpent) elle pourra facilement décider d'utiliser un autre
protocole. Attention cependant, étant donné qu'il s'agit d'une application fonctionnant en réseau, il
faut que l'ensemble des autres utilisateurs du réseau décident de changer aussi, sinon les données ne
seront pas décryptables par les autres.

### 1.3. Package Controler

Le package « controler » s'occupe de lancer un serveur local afin de pouvoir communiquer avec
la vue, de capter les messages en provenance du modèle ou de la vue et de les rediriger au bon
endroit. Ce package contient donc tout ce qui fait l'interface entre la GUI (Graphical User Interface)
et le package model.

### 1.4. Package View

Cette partie est prévue pour être interchangeable, c'est à dire que d'un utilisateur à un autre, on
peut changer la partie graphique sans que cela n'influe sur le réseau. Pour cette partie, le choix a été
fait de créer l'interface en html, javascript et css. Puis les données transitent via des websockets
jusqu'à la partie Java du Controler. Le controler redirige ensuite les données dans les bonnes
méthodes du package model. Contrairement au reste de l'application, ce package n'en est pas
vraiment un puisqu'il ne contient pas de code Java.

## 2. Structure de données

### 2.1. User, Item, Favorites et Deal

Les différentes classes stockant les données sont les classes suivante : 
* User pour stocker les informations sur les utilisateurs
* Item pour stocker les informations sur les objets
* Favorites pour stocker les favoris de recherche d'objet
* Deal pour stocker les contrats (états possibles : _draft_, _signed_, _to sign_ ou _waiting_)

### 2.2. Manager

La classe Manager qui contient des instances des classes User, Item,
Message et Conversation. Ces différentes classes stockent respectivement les informations des
utilisateurs, des objets proposés à l'échange, des messages échangés entre les utilisateurs et des
conversations (liste de messages) entre deux utilisateurs.
La classe User contient les informations d'un utilisateur, ce qui comprend une clef publique
(composée de trois BigInteger), une clef privée (composée d'un BigInteger), un pseudonyme, un
nom, un prénom, un email, un numéro de téléphone, le haché de son mot de passe et la date de
création de son compte.

Nous avons choisi de séparer les discussions entre deux utilisateurs dans les classes
Conversation et Message pour des questions de sécurité (cryptage et signature). En effet, lors de la
déconnexion, les copies du compte (tenues à jour par la classe SharingManager) prennent le relais
pour que les données restent présentes sur le réseau. Cependant, il ne faut pas que la personne en
charge de ce compte puisse modifier les données comme elle l'entend. Nous cryptons donc une
partie des informations importantes de plusieurs façons différentes.

La classe Message contient donc des messages cryptés non lus par le propriétaire, impossibles à
ouvrir pour quelqu'un d'autre et signés par l'expéditeur. Alors que la classe Conversation contient
l'archivage des anciens messages cryptés mais signés cette fois par le propriétaire. Un compte
délégué enregistre donc les messages reçus dans la classe Message alors qu'un compte connecté
enregistre ses messages dans la classe Conversation.

La classe Item contient les informations des objets proposés au troc sur le réseau. Un objet est
donc défini par son titre et son propriétaire (qui serviront à l'indexation sur le réseau). Mais l'objet
est aussi décrit par le pseudonyme du propriétaire, sa catégorie (vêtements, véhicules, …), sa
description, une image (en base 64), son pays, la méthode de contact du propriétaire, la date de mise
en ligne, la durée de vie de la proposition d'échange et le type (proposition ou souhait).
On peut donc voir ici que le Manager est la classe centrale dans la gestion des données ; c'est elle
qui contient toutes les informations nécessaires à l'application. On retrouve dans cette classe les
méthodes permettant d'ajouter, de modifier ou de supprimer des utilisateurs et des objets. Ce choix a été fait car il permet de faire toutes les vérifications de validité et de recenser des données dans une
seule classe.

### 2.3. Sharing Manager

On voit aussi qu'il existe une classe nommée SharingManager. Nous avons fait le choix pour
s'assurer de la pérennité des données sur le réseau de maintenir n copies de chaque compte. La
classe SharingManager s'assure que les copies sont toujours en nombre suffisant, et que les données
sont bien actualisées. Si ce n'est pas le cas, c'est aussi cette classe qui renvoie les données dans le
réseau pour rétablir le nombre de copies (actualisées).

### 2.4. AbstractAdvertisement

Les différentes classes abordées précédemment héritent de la classe d'abstraction
AbstractAdvertisment. Cette classe étend la classe Advertisement (de la librairie JXTA), ce qui
permet de faire des classes qui étendent des sujets d'advertisements. Les advertisements permettent
de faire passer des informations sur le réseau sous la forme de données XML. Nous avons donc
ajouté dans cette classe abstraite des méthodes de transformation en XML, c'est à dire qu'une classe
étendant AbstractAdvertisement peut être convertie en XML par le biais de la méthode toString() ou
getDocumentString().

Nous avons également utilisé cette classe abstraite pour déclarer la méthode de signature. La
signature permet de s'assurer qu'un élément est bien un élément légal et de s'assurer de son
origine. La date de dernière mise à jour d'un élément est également contenue dans cette classe.
Ladite date est mise à jour lors d'une signature (qui doit toujours précéder un envoi sur le réseau).

## 3. Communication sur le réseau

La partie communication de l'application est contenue par le package « network » du model.
Celui-ci contient un package « communication », un package « search » ainsi qu'une classe
Network et son interface.

L'identité d'un compte est définie par sa clé publique, les identifiants (nickname) étant uniquement une information « human friendly » associée à un compte (plusieurs comptes peuvent posséder le même identifiant).

_remarque :_ En définissant l'identité par l'identifiant (nickname), une analyse des échanges entre les différents pairs permet facilement d'usurper l'identité d'un autre pair. La modification de sa clé publique par une autre (dont la clé privée est connue) permet en effet de connaître le contenu de tous les messages lui étant adressés.

### 3.1. Network

La classe Network qui implémente l'interface NetworkInterface est le coeur de la communication
de l'application. Elle permet de paramétrer la librairie JXTA, de créer une connexion et les groupes
que nous utilisons pour communiquer.

### 3.2. Search

Le package « search » contient la classe RandomPeerFinder qui permet de trouver des pairs
aléatoirement, la classe Search qui permet de faire des recherches sur le réseau, ainsi que l'interface
SearchListener qui une fois implémentée permet de gérer les événements de recherche.

### 3.3. Communication

Le package « communication » contient une classe nommée Communication ainsi que le
package contenant les différents services qui sont détaillés dans la partie suivante.
La classe Communication est la classe qui permet de recevoir tous les messages (au sens
d'échange d'information) du peer. C'est aussi cette classe qui redirigera tous ces messages au service
approprié s'il existe. Cette classe a donc le rôle de répartiteur des messages vers les services qui eux
s'occuperont du contenu réel des messages. C'est aussi cette classe qui se charge d'envoyer les
messages vers d'autres pairs (toujours en spécifiant le service).

Lors de la réception d'un message, la classe se contente de vérifier que le message contient bien
une balise toService et une balise content. Puis que le contenu de la balise toService contient le nom
d'un service connu. Si l'une des deux vérifications échoue, le message est simplement ignoré par la
classe.

### 3.4. Services

Le package « service » contient la classe abstraite Service ainsi que son interface
ServiceInterface et les classes définissant les différents services disponibles.On retrouve ensuite les
différentes classes qui gèrent les services. ChatService gère les échanges de messages (au sens
commun) entre les différents utilisateurs du réseau. TransmitAccountService gère la transmission
des comptes utilisateurs. UpdateUser gère la mise à jour des comptes utilisateurs ; ce service doit
remplacer à terme le service TransmitAccountService.

L'ensemble des services permettent de gérer les échanges de message entre les pairs.