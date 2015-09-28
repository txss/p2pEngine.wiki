# Recherche Avancée :

Le but est de pouvoir faire des recherches complexes, comme par exemple chercher des patates proposées par un utilisateur qui désire avoir des carottes. On peut envisager des recherches beaucoup plus complexes comme chercher des patates proposées par un utilisateur qui cherche un objet proposé par un utilisateur qui cherche des carottes. L'objectif étant de pouvoir créer des contrats où tout le monde sera content.

## Grammaire de la recherche :

requête := requête [AND] requête | requête OR requête | tag:mot | [all:]mot | [tag:]tag<requête

Des explications sont nécessaires. La requête peut être composé de :
* deux requêtes séparées d'un _AND_ ou d'un espace (qui sera alors analysé comme un AND),
* deux requêtes séparées d'un _OR_,
* d'un tag, suivi du caractère deux points et d'un mot,
* d'un mot, qui sera analysé (s'il est seul) comme un mot précédé du tag _all_,
* d'un tag du caractère chevron ouvrant et d'une requête. Le tag facultatif sera automatiquement le même que le suivant s'il n'est pas précisé.

## Utilisation de la grammaire :

### AND :

Le _AND_ sera le symbole d'intersection. Si le parseur détecte un espace entre deux requêtes, il remplacera automatiquement cet espace par un _AND_.

### OR :

Le _OR_ sera le symbole d'union.

### tag: :

Ce tag doit être remplacé par un des champs existants (pour les items, il peut s'agir par exemple du titre, de la catégorie, du type, ...). Ce tag signifie que l'on ajoute un filtre à notre recherche.

_Exemple_ :
**title:Patate** signifie que je fais une recheche d'un objet ayant Patate en titre.

Par défaut, si on ne met qu'un mot seul, un tag _all_ sera ajouté par le parseur.

_Exemple_ :
**Patate** sera remplacé par **all:Patate** et signifie que je fais un recherche d'un objet dont un des champs contient la chaine de caractère Patate

### tag< :

Le tag suivi du chevron signifie que l'on souhaite récupérer la liste de ce tag.

_Exemple_ :
**title<Patate** signifie que je souhaite récupérer la liste des titres contenant la chaine de caractère Patate.

Bien sûr, on ne peut pas afficher une liste de titre, ce qui signifie que si cette liste n'est pas utilisée pour composer une autre requête, un _tag:_ sera automatiquement ajouté devant.

_Exemple_ :
**title<Patate** deviendra **title:title<Patate** et signifiera que je recherche tous les objets dont le titre contient un des titres contenant la chaine de caractère Patate. Cet utilisation n'est pas bien utile mais il permet de comprendre le fonctionnement.

## Exemple d'utilisation :

_Je veux trouver des patates proposées par des utilisateurs cherchant des carottes._ :

* **owner:owner<(title:Carotte AND type:DEMAND) AND title:Patate AND type:OFFER**
* **owner:owner<(title:Carotte type:DEMAND) title:Patate type:OFFER**

_Je veux trouver des patates dans la région de Marseille ou Paris._ :

* **title:Patate AND (country:Marseille OR country:Paris)**

/ ! \ Attention, le champ de recherche de la localité s'appelle pour le moment "country" (il faudra sans doute le changer).