# Macros

Dans le but de faciliter la réalisation de tâches répétitives sur certains types de fichiers, vous pouvez créer vos propres macros. Les macros sont associées à votre compte utilisateur et peuvent être utilisées sur l'ensemble de vos contextes de travail.


### Partage
Une macro peut être partagée avec d'autres utilisateurs de l'application. L'option de partage est disponible sur la page “Mes macros” et également sur la page d'un contexte de travail.

### Structure
Chaque macro est composée d'un titre, d'une description, d'un code et d'un type.

### Type

* **Select (sélectionne les colonnes)** : affiche seulement le contenu des colonnes choisies.
* **Select (ajout de colonnes)** : permet l'ajout de nouvelles colonnes sur la table. Les lignes sont le résultat des traitements sur une ou plusieurs colonnes existantes dans la table.
* **Insert** : permet l'ajout de nouvelles lignes sur la table. Pour utiliser cette option, vous devez impérativement ajouter une valeur (même si elle vide) pour chaque colonne du fichier chargé.
* **Update** : permet d'actualiser les lignes du fichier avec une valeur donnée.
* **Delete** : supprime les lignes du fichiers qui remplissent une condition donnée.
* **Tri** : tri toutes les lignes du fichier selon l'ordre (ascendant ou descendant) d'une des colonnes.


### Code
Le code d'une macro correspond à une requête SQL qui sera exécutée sur la table de la base de données contenant les informations d'un fichier. Le code devra obéir à un modèle précis, selon le type de la macro.

Pour voir les modèles de traitement disponibles, consultez la section [Modèles de traitement](https://github.com/cristianemenna/DOMMA/wiki/Mod%C3%A8les-de-traitement).
