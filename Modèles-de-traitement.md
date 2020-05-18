# Modèles de traitements

Vous trouverez ci-dessous le modèle pour chaque type de traitement, et leur résultat attendu, avec des exemples basés sur la table d'origine suivante :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82096841-03efd700-9702-11ea-93dc-eb262ce4782d.png" alt="DOMMA" width="50%">
</p>

### SELECT

* *Type* : select (sélectionne colonnes) 
* *Exécution* : affiche seulement le contenu des colonnes sélectionnées
* *Format de code* : “Nom de colonne1”, “Nom de colonne2”
* *Code appliqué* : `“Prénom”, “Ville de naissance”`
* *Résultat attendu* :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82096772-defb6400-9701-11ea-9f96-903845e20770.png" alt="DOMMA" width="30%">
</p>


* *Type* : select (ajout de nouvelles colonnes)
* *Exécution* : applique des traitements sur les données d'une ou plusieurs colonnes et ajoute le résultat dans une nouvelle colonne. 
* *Format de code* : “Nom de colonne1” AS “Nom de colonne à ajouter”
* *Code appliqué* : `SUBSTR("Nom", 1, 3) || SUBSTR("Prénom", 1, 3) AS Identifiants`
* *Résultat attendu* :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097076-7fea1f00-9702-11ea-9fd0-34edc69cef36.png" alt="DOMMA" width="60%">
</p>


### INSERT

* *Type* : insert
* *Exécution* :  ajoute des nouvelles lignes. Il est obligatoire d'ajouter une valeur (“ “ pour un champ vide) pour chaque colonne du fichier.
* *Format de code* : 'Valeur id', 'Valeur pour colonne1', 'Valeur pour colonne2', ' ' , 'Valeur pour colonne4'
* *Code appliqué* : `'8', 'Dupoint', 'Antoine', ' ', 'Nantes'`
* *Résultat attendu* :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097648-993f9b00-9703-11ea-955b-ca2fe44a6dd3.png" alt="DOMMA" width="50%">
</p>

### UPDATE

* *Type* : update
* *Exécution* : actualise les valeur de toutes les lignes ou seulement de celles qui remplissent une condition donnée.
* *Format de code* : 

1. “Nom de colonne” = 'valeur' (modifie toutes les lignes)
    * *Code appliqué* : `“Ville de naissance” = 'Nantes'`
    * *Résultat attendu* :
    
<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097842-fdfaf580-9703-11ea-9ac2-c3d8c4160e0d.png" alt="DOMMA" width="50%">
</p>


2. “Nom de colonne” = 'valeur' WHERE <condition>
    * *Code appliqué* : `“Ville de naissance” = 'Nantes' WHERE “Age”::INT < 25`
    * *Résultat attendu* :
    
<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097692-b1afb580-9703-11ea-8c0a-36faa172b663.png" alt="DOMMA" width="50%">
</p>

### DELETE

* *Type* : delete
* *Exécution* : supprime toutes les lignes qui ne remplissent pas une condition donnée.
* *Format de code* : “Nom de colonne” <condition>
* *Code appliqué* : `“Nom” NOT LIKE 'D%'`
* *Résultat attendu* :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097888-179c3d00-9704-11ea-93df-fe919623554f.png" alt="DOMMA" width="50%">
</p>

### TRI

* *Type* : tri
* *Exécution* : tri toutes les lignes du fichier selon l'ordre choisi.
* *Format de code* : “Nom de colonne” <ordre souhaité>
* *Code appliqué* : `“Nom” DESC`
* *Résultat attendu* :

<p align="center">
  <img src="https://user-images.githubusercontent.com/48241779/82097914-2682ef80-9704-11ea-832c-1c9a9fb51a03.png" alt="DOMMA" width="50%">
</p>

