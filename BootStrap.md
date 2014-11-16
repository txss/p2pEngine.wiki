Sans configuration poussée, le logiciel marche très bien sur le réseau local.
Toute fois, en pratique, le logiciel doit être utilisable sur internet. Cepandant il ne trouvera jamais d'autre peer sur la toile s'il ne sait pas par ou commencer. Il faut donc définir des points de rendez vous.

Le programme à déjà été configurer pour ça (mise en place de l'adresse ip publique, ouverture de connexions tcp .. Mais il faut encore faire le bootstrap.

#Le bootStrap
La première solution est de garder sur une page web(par exemple) une liste de rendez vous. Le format serait donc une adresse ip par ligne : 

tcp://123.123.123.123:1234

tcp://XXX.XXX.XXX.XXX:XXXX

tcp://XXX.XXX.XXX.XXX:XXXX

...

Une classe est présente dans le logiciel (la classe bootstrap) et permet à partir d'une url de faire ledit bootstrap.  L'interet du bootstrat est que cela simplifie la mise en place sur internet (plus de problème de nat ou de firewall tant que les client du bootstrap sont visibles)

#Manuellement
Si vous on veut se passer d'une page qui recense quelques point de rendez vous, il faut ajouter manuellement
des adresses. 
Pour l'instant lorque l'on lance le logiciel, notre adresse publique ainsi que le port utilisé s'affichent dans la console; c'est les informations donner aux autres. 

Les port 9000 à 9100 doivent être redirigés sur votre machine.

#Les rendez vous ou les relays
Ces adresses doivent donc pointer sur une machine possèdant soit une instance du logiciel, soit un simple client JXTA en mode rendez vous ou relays.

Les rendez vous stoquent des données, les relays sont juste des point de relai entre plusieurs machines.
Si on veut ajouter des relays, il faut utiliser la méthode addSeedingRelay() du configurator de JXTA.