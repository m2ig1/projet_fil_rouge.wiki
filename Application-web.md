### Cahier des charges de l'application web - Restaurants Lyonnais

**Description du projet:**
Vous devez concevoir une application Web permettant de gérer des restaurants situés à Lyon.
Cette application sera construite en 5 couches:
- la couche présentation utilisera des JSPs
- la couche coordination des Contrôleurs Spring
- **la couche métier des Services Spring et des classes Hibernate**
- **les objets de la couche DAO un objet sessionFactory injecté par Spring**
- **la couche persistance une base de données MySQL.**

La page d'accueil de votre application Web listera tous les restaurants stockés dans la base de
données.

Pour chaque restaurant, la carte du restaurant sera affichée. Un lien "Ajouter un élément"
permettra d'ajouter un élément à la carte du restaurant.

En bas de la page d'accueil, un lien "Ajouter un restaurant" redirigera l'utilisateur vers un formulaire
HTML lui permettant de préciser:
- Le nom du restaurant
- L'arrondissement où il est situé, ceci par le biais d'une liste déroulante
- Le type de cuisine, une liste déroulante permettra de choisir un et un seul type de cuisine.

En cliquant sur Ajouter, la date et l'heure à laquelle le restaurant a été ajouté seront stockées dans
la base de données MySQL.

***

### Modèle Conceptuel de Données (MCD)
