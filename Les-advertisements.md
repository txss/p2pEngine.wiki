# Les advertisements

Actuellement, tout ce que nous voulons partager sur le réseau, notamment tout ce qui doit être trouvable via une recherche, doit se faire par le biais des advertisements.

![Advertisements classes](http://image.noelshack.com/fichiers/2014/46/1415799856-adv.png)

# Comment créer une classe recherchable sur le réseau

Il faut pour cela étendre la classe AbstractAdvertisable.
La seul méthode a implémenter sera getAdvertisement().

Une fois cela fait, vous pouvez publier, supprimer, ou mettre a jour via les methode publish, flush, et update.

La méthode getAdvertisement doit retourner un Advertisement. Un advertisement représente la classe sur le réseau.

# Créer un advertisement
Une fois que vous avez un objet Advertisable, celui-ci doit être capable de donner un objet Advertisement via la méthode getAvertisement.

Il existe une classe AbstractAdvertisement à étendre, qui permet de créer de nouveaux advertisements simplement.

Il y a 4 méthodes à implémenter :
- protected void setKeys()
Permet de définir les champs de l'advertisement (par exemple titre, description, date). Pour cela vous pouvez utiliser la méthode addKey(). Elle rajoute une nouvelle clé, indexée ou non.

- public ID getID()
cette methode est nécessaire pour jxta, mais il n'y as pas besoin, dans l'immédiat, de l'implémenter (return null)

- public String getAdvType()
Retourne le nom de l'advertisement. Cette méthode est nécessaire pour JXTA, afin que la lib sache quel objet instancié quand elle recçoit un advertisement. Vous pouvez par exemple retourner le nom de l'objet (MonObjet.class.getName())

- public T toClass() 
Cette méthode retourne un objet correspondant à l'advertisement. Le but est d'instancier un nouvelle objet à partir des information disponible grave à getValue(), qui permet e récuperer la valeur des clés.

#Enregister l'advertisement auprès de JXTA
Créer un nouvel advertisement ne suffit pas, il faut ensuite l'enregistrer auprès de JXTA pour qu'il en ait connaissance. En effet lorsqu'il reçoit un advertisement, il va regarder son type (son nom formel, par exemple "ObjetAdvertisement" et il doit donc savoir quel classe instancier pour lui fournir le document xml.

Pour cela un objet AdvertisementInstanciator existe, il suffit de lui donner notre classe en argument (MonAdvertisement.class) et l'objet se chargera de créer un instanciator. Il suffit ensuite d'enregistrer cet instanciator auprès de JXTA, comme dans la fonction register() présente dans ObjetAdvertisement et UserAdvertisement.



