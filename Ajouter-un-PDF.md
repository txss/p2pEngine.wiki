## Outils nécessaires:
* OpenOffice Writer / Draw
* AdobeReader
* Librairie iText sur Eclipse


# Créer un template
Un template est un fichier pdf contenant des champs éditables.

Ouvrez OpenOffice Writer et créez un nouveau _document texte_. Il est possible de faire un template avec Draw, plus simple pour aligner vos champs, mais vous ne pourrez pas ajouter de texte en dehors des champs.
Dans l'onglet _Affichage > Barre d'outils_ cochez _Contrôles de formulaire_.
Une nouvelle barre d'outils s'ouvre, elle contient les seuls éléments dont vous aurez besoin.

A savoir que les seuls éléments implémentés sur la version originale du programmes sont:
* Texte
* Image
* CheckBox

Les textes et images sont insérés dans le champ _Texte_ et la CheckBox dans _Case à cocher_. Vous aurez aussi besoin du bouton _(Dés)activer le mode ébauches_ lorsque vous ouvrez un template déjà existant.

Le principe est le même pour tous les éléments, vous sélectionnez l'outil voulut et le placez sur la page. Faites ensuite un clic-droit dessus et allez dans _Contrôle..._. Une fenêtre s'ouvre avec tous les réglages qui seront appliqués au contenu de ce champ une fois rempli. 

Il est conseillé de donner un nom distinct des autres PDF (ex: _variableMonObjet_, pour la variable _variable_ de l'objet _MonObjet_). Notez bien ce nom pour ne pas avoir à revenir le chercher plus tard.

Vous pouvez aussi ajouter directement du texte sur la page et il ne sera pas modifié par la suite.

Une fois votre template fini enregistrez le pour pouvoir y ajouter des modifications puis exportez le au format PDF dans le dossier _modeles_ du programme.

# Ajouter un modèle
Le modèle est une classe de type _MonObjetPdfModel_ de _model.pdf_ qui implémente _AbstractPdfModel_ que vous allez devoir créer.
Cette classe doit contenir 3 HashMap dans la version originale:
*      HashMap<String,String> monObjetTextMap => Texte
*      HashMap<String,Boolean> monObjetBoolMap => CheckBox
*      HashMap<String,String> monObjetImageMap => Image

Vous devez remplir ces Maps en fonction du contenu du champ que vous leur donnez.
Il y a deux champ obligatoires à remplir dans la HashMap texte:
* modele : qui contient le nom du fichier PDF (sans l'extension) à utiliser
* fileOut : le nom du fichier PDF de sortie (sans l'extension)

Il faut ensuite remplir les HashMaps avec comme Clé le nom du champ et en Valeur son contenu.
monObjetTextMap.put("variableMonObjet", monObjet.getVariable());

Certaines fonctions sont déjà présentes dans _AbstractPdfModel_ pour simplifier la création des Valeurs.

# Ajouter le générateur
Le générateur est la classe de type _MonObjetPdfGenerator_ qui implémente _AbstractPdfGenerator_. Elle insère votre modèle dans le template avec la méthode _createPdf(fileOut, modele)_ appelée dans le constructeur après avoir récupéré les 3 HashMaps.


# Pour finir
Il ne vous reste plus qu'à mettre dans la classe MonObjet les méthodes suivantes. 

    public MonObjetPdfModel createModel(){
	    return new MonObjetPdfModel(this);
    }
	
    public void createPdf(){
	    MonObjetPdfModel model = createModel();
	    new MonObjetPdfGenerator(model);
    }

Appelez ensuite _createPdf()_ depuis un bouton pour générer votre PDF que vous trouverez dans le dossier _pdf_ du programme.