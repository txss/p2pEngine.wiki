# Critères du produit
***
L'objectif est de proposer une plateforme de troc axée autour d'un réseau Peer2Peer. Les utilisateur doivent pouvoir diffuser et recevoir simplement les offres et les demandes des autres utilisateurs du réseau.

La plateforme doit permettre facilement à l'utilisateur de proposer et d'échanger des produits avec les autres utilisateurs.

# Architecture
***
Le logiciel utilise une table de hashage distribuée pour répertorier toute les annonces.
C'est une base de données partagée entre tous les membres du réseau, chaque client en possédant une partie dans une table gérée par JTAX. Clea évite, lors de la recherche, de demander à tous les clients s'ils possèdent l'objet ou non, tout en se passant "d'annuaire central" et donc de serveur.

Lorsqu'un client est connecté, il va diffuser au réseau ses annonces. Les autres clients capte les annonces et les enregistres.

La bibliothèque gère elle-même l'indexation, mais on doit toutefois lui dire quels objets sont à indexer. Par exemple on lui dit d'indexer le titre des annonces ainsi que le nom de son auteur.

Ainsi lors d'une recherche notre requête va prendre une route prédéfinie par JXTA selon l'organisation des index, jusqu'à arriver à une réponse positive ou non.

# Cas D'utilisations
***
Lorsqu'un utilisateur lance le logiciel, la bibliothèque JXTE doit s'occuper de relier le pair aux autres noeuds du réseau P2P. L'interface utilisateur lui permet de rechercher des objets, et de diffuser des offres & demandes. Chaque fonction est disponible dans un onglet différent accessible en un clic.

##### Fonction recherche:
S'il veut rechercher un objet, l'utilisateur clique sur recherche et spécifie les termes de sa recherche. La bibliothèque JXTE s'occupe de contacter le pair qui q'occupe de cette partie de la table de hastage et renvoie les annonces correpondantes.

##### Ajout d'offres/demandes:
S'il veut diffuser une offre/demande, l'utilisateur clique sur l'omglet correspondant et rempilt un formulaire. L'objet Offre/demenande est stocké en local jusqu'à ce que la bibliothèque JXTA la diffuse aux autres pairs du réseau.