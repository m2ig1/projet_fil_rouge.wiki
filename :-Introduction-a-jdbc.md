Java Database Connectivity est une API pour l’accès aux bases de données avec le langage SQL. Conforme au standard SQL-92. 
Elle permet :
* Établir une connexion avec une BDD
* Envoyer des instructions SQL

# Histoire

Créé par Sun Microsystems en février 1997 et racheté par Oracle corporation.
* JDBC 1.1 : février 1997 (partie du JDK 1.1)
* JDBC 4.0 (Java SE 6) : décembre 2006
* JDBC 4.1 (Java SE 7) : juillet 2011
* JDBC 4.2 (Java SE 8): mars 2014

# Pilote

JDBC est indépendant du SGBD, il est donc nécessaire de lui fournir le pilote lui fournissant un point d'entré dans le SGBD

[![Pilotes](https://www.anouvene.com/wp-content/uploads/2019/05/Tableau_pilote.png)](https://www.anouvene.com/wp-content/uploads/2019/05/Tableau_pilote.png)

# Les requetes en JDBC

* **Statement** : Pour construire une requête unique qui sera construite et soumise à la BDD.
```JAVA
Statement s = _Cnn.prepareStatement("SELECT FROM ville");
```
* **PreparedStatement** : Pour construire une requête paramétrée, avec des parties variables qui pouront être remplie avec les méthodes setInt, setString, setFloat, setObject ...
```JAVA
PreparedStatement ps = _Cnn.prepareStatement("INSERT INTO ville 
                       (id_ville, nom_ville) VALUES (?,?)");
```
