Un design pattern (patron de conception) est un arrangement caractéristique de modules, reconnu comme bonne pratique en réponse à un problème de conception d'un logiciel. Il décrit une solution standard, utilisable dans la conception de différents logiciels. C'est la meilleure solution connue à un problème de conception récurrent.

Il existe une multitude de designs patterns, le plus simple à mettre en œuvre est le pattern singleton.
Le singleton de connexion interdit les connexions multiples à la base de données (BDD), car cela ne sert à rien et consomme des ressources inutilement 
```java
public class Connexion {
	
	//Attributs
	private static Connection _instance = null;

	private Connexion () 
	{}
	
	public static Connection getConnection(String url, String user, String pwd)
	{
		if(_instance == null)
		{
			synchronized(Connexion.class)
			{
		
				if(_instance == null)
				{
					try {
						_instance = DriverManager.getConnection(url, user, pwd);
					} catch (SQLException e) {
						System.out.println(e.getMessage());
					}
				}
			}
		}
		return _instance;	
}
```

Un second design pattern utile dans la gestion de BDD est le Data Access Object (DAO). Il permet d’effectuer plusieurs opérations (créer, lire, modifier et supprimer) sur le contenue d'une BDD.
il contient en attributs les paramètres de connexion à la base de données :

```JAVA
public class DAO_Ville implements IDAO<Ville> 
{
	final static String url = "jdbc:mysql://ip_server:3306/restaurant?serverTimezone=UTC"; 
	final static String user = "xxx";
	final static String pwd = "xxx";

	private static Connection _Cnn = Connexion.getConnection(url, user, pwd);
```
Ainsi que plusieurs méthodes permettant des opération sur cette base de donnée. 
Parmi ses méthodes, la première permet d'ajouter une ligne dans une table de la BDD cette méthode prend en entrée l'objet à créer dans la table et retourne un entier indiquant le nombre de ligne ajouté à la table 
```JAVA
	@Override
	public int Create(Ville obj) {
                int rep = -1; 
		//Squelete de la requete SQL
		String chSql_insert = Utilitaire2.GenereCreateSql("ville") ;
		try { 
			PreparedStatement ps = _Cnn.prepareStatement(chSql_insert);
			//Remplissage de la requete SQL
			ps.setInt(1, obj.getID_Ville());					
			ps.setString(2, obj.getNom());
			//Execution de la requete
			rep = ps.executeUpdate();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return rep;	
	}
```
Deux autres méthodes permettent de lire une ou toutes les lignes d'une table elle retourne donc un objet ou une liste d'objets correspondant au contenu de la table
```JAVA
	@Override
	public Ville Retreive(int id) {
		Ville rep = null;
		String chSql = Utilitaire2.GenereReadSql("ville");
		try {
			PreparedStatement ps = _Cnn.prepareStatement(chSql);
			ps.setInt(1, id);
			ResultSet rs = ps.executeQuery();
			
			if(rs.next())
			{
				int id_ville = rs.getInt(1);
				String nom = rs.getString(2);				
				rep = new Ville(id_ville, nom);
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}		
		return rep;
	}

	@Override
	public List<Ville> RetreiveAll() {
		ArrayList<Ville> rep = new ArrayList<Ville>();
		String chSql = Utilitaire2.GenereReadAllSql("ville");
		try {
			Statement s = _Cnn.createStatement();
			ResultSet rs = s.executeQuery(chSql);
			while(rs.next())
			{
				int id_ville = rs.getInt(1);
				String nom = rs.getString(2);
				
				rep.add(new Ville(id_ville, nom));
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return rep;
	}
```
Ce design pattern contient également une méthode permettant de modifier une ligne de la table, toutes les colonnes peuvent être modifiées à l’exception de l'identifiant de la ligne. Cette méthode prend en entrée un objet qui permettra la modification de la ligne et retourne un entier qui représente le nombre de lignes modifié.
```JAVA
	@Override
	public int Update(Ville obj) 
	{
		int rep = -1;
		String chSql = Utilitaire2.GenereUpdateSql("ville");
		
		try {
			PreparedStatement ps = _Cnn.prepareStatement(chSql);
			
			ps.setString(1, obj.getNom());
			ps.setInt(2, obj.getID_Ville());
			
			rep=ps.executeUpdate();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return rep;
	}
```
Pour terminer, ce design pattern a une méthode permettant la suppression d'une ligne à partir de l'identifiant de celle ci.
```JAVA
	@Override
	public int Delete(int id) {
		int rep = -1;
		String chSql = Utilitaire2.GenereDeleteSql("ville");
		
		PreparedStatement ps;
		try {
			ps = _Cnn.prepareStatement(chSql);
			ps.setInt(1, id);
			rep=ps.executeUpdate();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return rep;
	}
}
```

gang of four design pattern