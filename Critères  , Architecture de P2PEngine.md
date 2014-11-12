# Critères du produit
***
L'objectif est de proposer une plateforme de troc axée autour d'un réseau Peer2Peer. Les utilisateurs doivent pouvoir diffuser et recevoir simplement les offres et les demandes des autres utilisateurs du réseau.

La plateforme doit permettre facilement à l'utilisateur de proposer et d'échanger des produits avec les autres utilisateurs.

# Architecture
***
Le logiciel utilise une table de hashage distribuée pour répertorier toutes les annonces.
C'est une base de données partagée entre tous les membres du réseau, chaque client en possédant une partie dans une table gérée par JTAX. Cela évite, lors de la recherche, de demander à tous les clients s'ils possèdent l'objet ou non, tout en se passant "d'annuaire central" et donc de serveur.

Lorsqu'un client est connecté, il va diffuser au réseau ses annonces. Les autres clients captent les annonces et les enregistrent.

La bibliothèque gère elle-même l'indexation, mais on doit toutefois lui dire quels objets sont à indexer. Par exemple on lui dit d'indexer le titre des annonces ainsi que le nom de son auteur.

Ainsi lors d'une recherche notre requête va prendre une route prédéfinie par JXTA selon l'organisation des index, jusqu'à arriver à une réponse positive ou non.
