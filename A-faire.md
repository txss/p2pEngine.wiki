#Environnement de production
Le logiciel est pour l'instant plus dans un mode "developpement"
Bien qu'il marcherait très bien pour un déploiement, plusieurs choses restent à faire: 
- Ne plus creer un nouveau dossier a chaque lancement du logiciel: c'était pratique pour les tests en local pour lancer plusieurs client sur la même machine en évitant les conflits
- Enlever tout ce qui s'affiche dans la console


#Une vue pour le bootstrap ou l'ajout de peer
Si on ajoute aucun point de rendez vous, on ne peut voir que son réseau local, voir la page BootStrap

#Affichage des amis
Tout est en place pour l'ajout des contacts, sauf l'affichage de ceux-ci. (oublit !)

#Amélioration recherche
Ajouter le support des parathèses. L'idéal serai même de repartir de zero en utilisant un lib avec un vrai reconnaisseur et analyseur.

#Portage android !
La structure est prête pour être portée sur android. Théoriquement, il n'y aurai que la vue à changer. Et peut être remplacer JXSE par JXME (minimal edition) selon la version d'android.

#Portage iOS
Hum hum. Il faut traduire le programme en objective-C (sans la vue) et utiliser JXTA-C à la place de JXTA. Comme JXTA-C est en C, et donc non orienté objet(dans le sens de vrai objet comme on peut les voir en objective C ou C++), il faudra peut être écrire des wrappers autour de la lib, pour que l'utilisation reste similaire. Ou sinon il faudra un peut modifier le model lors des appels à JXTA.