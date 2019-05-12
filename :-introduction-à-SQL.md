## Définition de SQL

SQL (Structured Query language) est un **langage d'accès normalisé aux bases de données**. Il a été crée en 1974 par Donald D. Chamberlin et Raymond F. Boyce. Il n'est pas à proprement parlé un langage de programmation mais plutôt **une interface standard permettant d'interagir avec les bases de données**. 

Une base de données est un ensemble de données stockées et organisées pour que ces dernières soient **facilement consultables**, **gérables et mises à jour.**

## Quels sont les éléments permettant au langage SQL d'être basé sous un modèle relationnel ?

### Tables 
 
Sous SQL, les bases de données sont constituées de **tables**. En effet, chaque table est composée de lignes et de colonne permettant d'organiser les données. Chaque colonne correspond à un **champs de données** (des catégories d'information dîtes des attributs) et chaque ligne à un **enregistrement**. Le langage de définition de SQL permet de créer et de modifier les différentes bases de données et les tables.  

Exemple de tables de données

### Index

Un **index** est une structure de données qui reprend la liste ordonnée des valeurs auxquelles il se rapporte. 

Dans cette structure les **valeurs sont triées**, ce qui permet d'**accéder** à chacune de ces valeurs de manière **efficace et rapide**.

Pourquoi il est créé et stocké une **structure spéciale pour l'index** ? En fait, il peut y avoir plusieurs index sur une même table, ce qui change l'ordre des lignes. Un index peut contenir la valeur de plusieurs colonnes. 

Dans une table, il est possible que l'**index soit unique**, celui-ci garantit alors l'**unicité d'une colonne**, ce qui engendre que chaque ligne de la table devient unique.

### Clés primaires

La **clé primaire** ressemble à un index unique : 
* Elle a le même contrainte d'unicité que l'index unique
* Elle peut être composée d'une ou plusieurs colonnes comme l'index

Mais elle possède des spécificités : 
* Elle permet d'identifier chaque ligne de manière unique 
* Donc, elle n'admet pas de valeurs nulles
* Elle est difficile à mettre à jour

### Clés étrangères

Un clés étrangère permet de gérer des relations entre plusieurs tables, ce qui garantit la cohérence des données.

Elle représente un ou plusieurs champs d'une table qui pointe sur une clés primaire d'une autre table .

## Les requêtes
SQL est un langage de manipulation de données (LMD), il permet donc, à l'aide de **requêtes** de sélectionner, d'insérer, de modifier ou de supprimer des données dans une table. 
C'est donc grâce à ces requêtes, répondant à une syntaxe précise, que l'on manipule ces tables. Ces requêtes vont interroger le serveur de la base de données.

Exemple de requêtes simples :

* Création d'une base de données
```sql
CREATE DATABASE Restaurant;
```
* Création d'une table
```sql
CREATE TABLE Restaurant(

-- Les différents champs de la table
        id_restaurant  Int  Auto_increment  NOT NULL ,
        nom_restaurant Varchar (250) NOT NULL ,
        date_creation  Datetime NOT NULL ,
        id_ville       Int NOT NULL ,
        id_specialite  Int NOT NULL ,
        login          Varchar (50) NOT NULL ,
        id_carte       Int NOT NULL
	
--La clès primaire
	,CONSTRAINT Restaurant_PK PRIMARY KEY (id_restaurant)

--Les différentes clès étrangères
	,CONSTRAINT Restaurant_Ville_FK FOREIGN KEY (id_ville) REFERENCES Ville(id_ville)
	,CONSTRAINT Restaurant_Specialite0_FK FOREIGN KEY (id_specialite) REFERENCES Specialite(id_specialite)
	,CONSTRAINT Restaurant_Gestionnaire1_FK FOREIGN KEY (login) REFERENCES Gestionnaire(login)
	,CONSTRAINT Restaurant_Carte2_FK FOREIGN KEY (id_carte) REFERENCES Carte(id_carte)
	,CONSTRAINT Restaurant_Carte_AK UNIQUE (id_carte)
)ENGINE=InnoDB; 
```
* Création du premier enregistrement
```sql
 INSERT INTO Restaurant ( id_restaurant, nom_restaurant, date_creation, id_ville, id_specialite, login, id_carte)
VALUES ('1','PaulBocuse','2019-05-11 11:45:00', '3','4','connectionbocuse', '3' );
```
* Récupération complète d'un enregistrement 
```sql
--Recupération du 1er enregistrement
SELECT * FROM Restaurant
WHERE id_restaurant=1;
```
* Récupération d'un enregistrement mais affichage seulement d'une colonne
```sql
SELECT nom_restaurant FROM Restaurant;
```
* Mise à jour d'un enregistrement
```sql
-- changement du nom du restaurant ainsi que l'id carte
UPDATE restaurant
SET nom_restaurant = 'Les 4 saisons', date_creation = '2019-05-11 11:45:00', id_ville = '3', id_specialite = '4', login ='connectionbocuse', id_carte ='2'
WHERE id_restaurant = 1;
```
* Suppression d'un enregistrement 
```sql
--Effacement du 2ème enregistrement 
DELETE FROM restaurant WHERE id_restaurant=2;
```

Requêtes plus complexes : extraire les données via les requêtes imbriquées :

* Jointure 

Objectif : Afficher sur une même table le descriptif de la carte et le nom du restaurant.

Le point commun entre la table restaurant et la table carte est la clé id_carte. Pour la carte, id_carte est la clé primaire. Pour le restaurant l'id_carte est une clé étrangère. 

```sql
SELECT restaurant.nom_restaurant, carte.description 
FROM restaurant INNER JOIN carte 
ON restaurant.id_carte = carte.id_carte
```
* Conditions combinées 
Afficher les enregistrements de la table restaurant seulement si l'id_ville = 1 et l'id_carte = 1 ou l'id_carte = 2
```sql
SELECT * FROM restaurant
WHERE id_ville = '1' AND (id_carte='1' OR id_carte='2');
```

## Quelles sont les types de données SQL ?

(Faire un tableau pour chaque grand point de la liste ci-dessous)

1. les nombres entiers 

2. Les nombres décimaux

3. Les caractères et les chaines de caractères

4. les dates

