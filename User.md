# Les Users
Un user est caractérisé par : 
* nom
* numéro de telephone
* adresse mail
* login
* prenom
* adresse
* ses annonces
* password

# Comment créer un User recherchable sur le réseau
Il faut pour cela étendre la classe AbstractAdvertisable. Toutes les méthodes sont à implémenter (getAdvertisement(), getMoyenneNotes(), addNote(), ...).

Une fois cela fait, vous pouvez modifier le mot de passe, ajouter une annonce, ajouter une annonce au panier, voir le panier, envoyer des messages, ajouter un autre user à la liste "d'ami", supprimer des users, noter des users ...

La méthode getAdvertisement doit retourner un User. Un user représente la classe sur le réseau.

# Créer un User
Une fois que vous avez un objet Advertisable, celui-ci doit être capable de donner un objet User via la méthode getAvertisement.