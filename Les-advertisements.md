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
- `putValues̀
- `handleElement(Element e)`

