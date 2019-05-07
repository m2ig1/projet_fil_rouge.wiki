### Objectif
Dans le cadre de la formation intensive de développeur JAVA EE de trois mois au sein de M2i, notre équipe est chargée de concevoir une application web. A travers de cette application, l'objectif principal est de mettre en pratique nos connaissances acquises sur JAVA EE, sur les différentes technologies du web et surtout de travailler en équipe Agile/SCRUM. De plus, il nous a été demandé de présenter un exposé sur "**SQL**, **JDBC**, **JPA**", technologies que nous avons utilisées dans notre application web de gestion des restaurants Lyonnais. Nous allons expliquer en détails les différentes technologies en suivant le plan ci-dessous.

### Plan de notre étude
```XML
<cours nom="SQL, JDBC et JPA" 
       duree="47 heures"
       preRequis="Avoir une connaissance pratique d’un langage orienté objet ou avoir suivi le cours OBJ-INT :
       Introduction à la programmation objet, maîtriser les concepts de base du modèle relationnel et bonne pratique des
       applications Web avec Java et bonne pratique de Java." 
       publicConcerne="Développeurs, architectes, chefs de projets techniques, informaticiens et gestionnaires de données.">

  <!-- Présentation de l'application web - Restaurants Lyonnais -->
  <restaurant info="Présentation de l'application web - Restaurants Lyonnais">
    <point>Cahier des charges</point>
    <point>DCU(Diagramme de Cas d'Utilisation</point>
    <point>MCD(Modèle conceptuel de données) avec JMerise</point>
    <point>DC(Diagramme de classes avec ArgoUML)</point>
  </restaurant>
    
  <!-- SQL -->
  <sql>
    <theorie>
      <point>Historique des **SGDB**(Système de Gestion des Bases de Données)</point>
      <point>Normes</point>
      <point>Définitions</point>
      <point>Types</point>
      <point>Les mots clés</point>
      <point>Connexion à une BDD</point>
    </theorie>
    <pratique info="Mise en place d'une base de données basé sur le projet fil rouge  - Restaurants Lyonnais">
      <point>Création de la base de données "restaurant"</point>
      <point>Création des tables</point>
      <point>Insertion des données</point>
      <point>Requêtes simples</point>
      <point>Jointures</point>
    </pratique>
    <avance info="Aller plus loin">
      <point>Transactions</point>
      <point>Procédures stockées - Fonctions stockées</point>
      <point>Trigger</point>
      <point>Index</point>
      <point>Dump SQL (MySQL)</point>
    </avance>
  </sql>

  <!-- JDBC -->
  <jdbc>
    <theorie>
      <point>Architecture de JDBC (le DriverManager, les URL JDBC, les types de drivers)</point>
      <point>Histoire</point>
      <point>Définitions</point>
      <point>Pourquoi JDBC?</point>
      <point>Architecture</point>
      <point>Utilisations</point>
    </theorie>
    <pratique info="Application - Restaurants Lyonnais">
      <point>Utilisation de JDBC dans l'application "Restaurant"</point>
      <point>Connecteur MySQL</point>
      <point>
        Les grandes interfaces utilisées:
        - Connection, 
        - Statement, PreparedStatement, 
        - ResultSet, ResultSetMetaData,
        - CallableStatement
      </point>
    </pratique>
  </jdbc>
  
  <!-- JPA - Hibernate Framework -->
  <jpa info="Tour d’horizon des solutions de persistance">
    <theorie>
      <point>Liens entre JDBC et JPA</point>
      <point>Connaître les concepts de la norme JPA</point>
      <point>Présentation de Hibernate</point>
      <point>Définir et utiliser un modèle persistant</point>
      <point>Connaître les problématiques liées à la persistance d'objets sur bases relationnelles</point>
      <point>Utiliser le langage de requêtes objet JPQL</point>
      <point>Maîtriser les techniques et compromis permettant de garantir de bonnes performances.</point>
    </theorie>
    <pratique info="Application - Restaurants Lyonnais">
      <point>Configuration d'Eclipse pour utiliser Hibernate</point>
      <point>Annotations de classes métier vers la BDD</point>
      <point>Ecriture de la couche DAO avec Hibernate</point>
    </pratique>
  </jpa>
</cours>
```
