# Cas D'utilisations
***
Lorsqu'un utilisateur lance le logiciel, la bibliothèque JXTE doit s'occuper de relier le pair aux autres noeuds du réseau P2P. L'interface utilisateur lui permet de rechercher des objets, et de diffuser des offres & demandes. Chaque fonction est disponible dans un onglet différent accessible en un clic.

##### Connection:
Lors du lancement du logiciel, l'utilisateur n'est pas connecté, il doit donc cliquer sur le bouton connection, il doit alors remplir les champs, si ils ne sont pas completés ou alors les critères des champs ne sont pas respectés un message d'erreur s'affiche à côtès des champs concernés. Si l'utilisateur quitte le logiciel, il se reconnecte automatiquement. Il reste connecté à son compte à son compte.

##### Fonction recherche:
S'il veut rechercher un objet, l'utilisateur clique sur recherche et spécifie les termes de sa recherche. La bibliothèque JXTE s'occupe de contacter le pair qui s'occupe de cette partie de la table de hashage et renvoie les annonces correspondantes.

##### Ajout d'offres/demandes:
S'il veut diffuser une offre/demande, l'utilisateur clique sur l'onglet correspondant et remplit un formulaire. L'objet offre/demande est stocké en local jusqu'à ce que la bibliothèque JXTA la diffuse aux autres pairs du réseau.