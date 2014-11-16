L'envoi de message est crucial pour la communications entre peer. Cela peut servir pour discuter entre utilisateur, ou envoyer de simples requetes.

#L'objet chatter
C'est l'objet central. C'est lui qui s'occupe d'ouvrir un pipe de communication entre 2 utilisateurs, simplement en spécifiant un nom d'utilisateur (pas besoin d'adresse ou quoi que ce soit !)
Il reçoit tout les messages. Par convention, tout les messages possède un champ "toService", qui spécifie vers quel service il devrait être renvoyer. Chatter reçoit donc les messages et les "route" vers les services correspondant.

#L'ajout des services
Il faut étendre la classe service pour ajouter un service. Ensuite il faut utiliser la méthode addService de Chatter

#L'envoi de message
Le mieu est de définir des méthodes statique dans chaque service permettant d'envoyer des messages. Voir par exemple ChatService