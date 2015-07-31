Les advertisements sont au centre de JXTA et il est nécessaire de bien comprendre leur utilité et leur fonctionnement.

## Principe de base
Un advertisement représente une ressource disponible sur le réseau. Cet advertisement va servir à localisé, indexer, et décrire la ressource. Ce qui permet de retrouver ce dont on a besoin assez rapidement, pour peu que l'on sache quel champs sont indexés. JXTA utilise les advertisement pour vraiment n'importe quel ressource: un Pipe, une socket, un Peer ... Ces advertisements sont des classes qui peuvent produire un fichier XML compréhensible pour JXTA. Il contient une entêtes, des champs spécifiques, des champs personalisés, des indexes ...

## Advertisement personalisés
Bien qu'il existe plusieur advertisement prédéfinis (justement pour les peer, pipe, etc) il peut être interessant d'utiliser ce système pour la recherche de nos objets et utilisateur par exemple, car ils sont considérés comme une ressource.

Créer un advertisement personalisé est assez difficile et redondant: il faut le faire a chaque fois et il est facile de se tromper. C'est pour cela que nous vous fournissons une classe `AbstractAdvertisement` qui va faciliter le travail. Cette classe abstraite fourni tout ce dont on a besoin pour créer une classe que l'on souhaite pouvoir diffuser sur le réseau.

## AbstractAdvertisement API
`public class MaClass extends AbstractAdvertisement`

C'est le réflexe à prendre dès lors que l'on veut que la classe puisse être utilisable sur le réseau.
N'oubliez pas d'implémenter tout les constructeurs, même si cela peut paraitre inutile et que votre IDE ne vous signale rien. Nous utilisons la réfléction de Java (appel de class et de méthode de façon dynamique) et toute les méthodes et constructeurs ont besoin d'être définie. Par exemple :

    public class Item extends AbstractAdvertisement {
        public Item() {
            super()
        }
        public Item(String xml) {
            super(xml)
        }
        //etc
    }

A chaque fois regardez tout les constructeurs de AbstractAdvertisement et reportez les sur votre nouvelle classe.

Il reste maintenant plusieurs méthodes à implémenter (Référez vous à la documentation pour plus de détails):
- `getSimpleName()`
- `getAdvertisementName()`
- `setKeys()`
- `putValues()`
- `handleElement(Element e)`

Une fois que les méthodes ont été implémenter, vous pouvez publier une instance avec la méthode `publish(NetworkInterface n)`
Mais au préalable, assurez vous que le groupe de la classe à été crée !

## Propriétaire d'un advertisement
On peut si on le souhaite être proprietaire de l'advertisement et le **signer**. Vous pouvez définir le propriétaire d'un advertisement en lui donnant une clé publique, grâce à la méthode `setKeys(AsymKeyImpl keys)` . Ce n'est pas obligatoire d'appelé cette méthode, mais c'est plus simple pour que les autres vérifie votre signature. Vous n'avez rien d'autre à vérifier, par exemple si la clé privé et dans l'instance d'AsymKeyImpl celle ci ne sera pas gardée.

Vous pouvez donc signer l'advertisement avec votre jeu de clé, grâce à la méthode `sign(AsymKeysImpl keys)` et vérifier la signature avec `checkSignature(AsymKeyImpl keys)`. Pour la signature l'objet AsymKeysImpl doit contenir une clé privé en clair. Vous pouvez décrypter la clé privée avec le bon mot de passe et la méthode `decrypt`.
Cela à pour conséquence que, si quelqu'un d'autre modifie l'advertisement (sous forme de classe ou XML), la signature deviendra invalide.

Dans la plupart des schémas, tout les objets qui ont une signature invalide sont ignorés lors de leur réceptions.

## Cas d'utilisation
Comme nous l'avons dis, les Advertisements représente une ressource sur le réseau. Cela peut décrire le type et l'emplacement d'un fichier par exemple. Dans notre cas, la plupart du temps, nos advertisement décrivent des objets (utilisateurs, objets à échanger, messages), qui peuvent être recherchés sur le réseau.

## Exemple pour la création d'un nouvel Advertisement grâce à l'Api.
Créer un nouvel advertisement grâce à notre API devient beaucoups plus simple. Tout est prévu pour que rien ne soit oublié et que tout marche, tant que vous implémenter correctement les interfaces.

Imaginons que l'on veut crée un utilisateur, et que l'on souhaite que cette utilisateur soit trouvable sur le réseau.

**Classe de base:**
    public class MyUser {
	private String login;
	private String password;
	private String clearpassword;
	
	public MyUser(String login, String clearPassword) {
		this.login = login;
		this.clearpassword = clearPassword;
		this.password = Hasher.SHA256(clearPassword);
	}
	
	/*
	 * Getter & setter
	 */
    }

Nous avons donc un utilisateur avec un login et un mot de passe. Une fois l'utilisateur crée, le champs password contient le hash du mot de passe tandis que clearpassword contient le password en clair, qui peut servir par exemple à crypter certaines données. Maintenant nous faisont de cette classe un Advertisements avec `extends AbstractAdvertisement`. Il faut ajouter tout les constructeurs requis et ne pas oublier d'ajouter `super()` au début du constructeur initial.

**Nouvelle version:**
    public class MyUser extends AbstractAdvertisement {
	private String login;
	private String password;
	private String clearpassword;
	
	public MyUser(String login, String clearPassword) {
		super();
		this.login = login;
		this.clearpassword = clearPassword;
		this.password = Hasher.SHA256(clearPassword);
	}
	
	public MyUser() {
		super();
	}
	
	public MyUser(String xml) {
		super(xml);
	}
	
	public MyUser(Element root) {
		super(root);
	}
	
	public MyUser(net.jxta.document.Element root) {
		super(root);
	}

	@Override
	public String getSimpleName() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	protected String getAdvertisementName() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	protected void setKeys() {
		// TODO Auto-generated method stub
		
	}

	@Override
	protected void putValues() {
		// TODO Auto-generated method stub
		
	}

	@Override
	protected boolean handleElement(Element e) {
		// TODO Auto-generated method stub
		return false;
	}
	
	/*
	 * Getter & setter
	 */
    }

Notre classe est maintenant un Advertisement, mais il sera vide. Il faut implémenter les nouvelles méthodes. Je vous conseille d'aller voir la documentation d'AbstractAdvertisement pour voir toute les nouvelles méthode fournie et déjà implémentés.

**getSimpleName()** la plupart du temps cette implémentation suffit. Elle est nécessaire à cause de la conception de Java. (`getClass()` si appelée dans la classe parente représente `AbstractAdvertisement`, et non `MyUser`, alors que `getSimpleName()` appelle `getClass()` dans la _"bonne"_ classe).

    public String getSimpleName() {
		return this.getClass().getSimpleName();
	}

Dans le même genre que getSimpleName mais en plus précis. En effer chaque Advertisement doit avoir un nom unique.

    protected String getAdvertisementName() {
		return this.getClass().getName();
	}

C'est ici qu'on définis les champs et l'Advetisement ainsi que leur propriété (voir documentation de `addKey`)
Ici les champs sont login (indexé, ne peut pas être mise à jour) et password (non indexé, mais peut être mis à jour).

    protected void setKeys() {
		addKey("login", true, false);
		addKey("password", false, true);
	}

La méthode `putValues()` sert à décrire comment les champs de l'advertisement doivent être remplis. Ici c'est assez simple, il suffit de prendre les attributs de la classe. Comme vous le voyez, à aucun moment nous nous servons de `clearPassword` ici, en effet nous ne souhaitons pas que le mot de passe en clair circule sur le réseau, nous ne gardons que le hash.

    protected void putValues() {
		addValue("login", this.login);
		addValue("password", this.password);
	}

La méthode `handleElement` fait l'opération un peu inverse, comment "remplir" la classe à partir des élements XML reçus ?

     protected boolean handleElement(Element e) {
		switch(e.getName()) {
		case "login": this.login = e.getValue(); return true;
		case "password": this.password = e.getValue(); return true;
		default: return false;
		}
	}

Et voilà, c'est quasiment fini ! Maintenant il faut dire à JXTA quel classe instancier quand il reçoit un advertisement de type "MyUser".

La manière la plus simple et de rajouter une méthode statique en utilisant une classe prévu pour l'enregistrement des advertisements, `AdvertisementInstanciator`. Vous devez ensuite appeler la méthode `register` nouvellement crée au début de votre programme, après le démarrage de JXTA par exemple.

    	public static void register() {
		MyUser u = new MyUser();
		AdvertisementFactory.registerAdvertisementInstance(u.getAdvType(), 
                     new AdvertisementInstaciator(u));
	}

Et là c'est fini, vous avez crée un advertisement personalisé. Vous pouvez par exemple afficher le XML complet à l'aide de la méthode `toString`, publier sur le réseau grâce à la méthode `publish`, et plein d'autre chose. Je vous conseille vivement de regarder la documentation d'`AbstractAdvertisement`.