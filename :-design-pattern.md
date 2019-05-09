Un design pattern (patron de conception) est un arrangement caractéristique de modules, reconnu comme bonne pratique en réponse à un problème de conception d'un logiciel. Il décrit une solution standard, utilisable dans la conception de différents logiciels. C'est la meilleure solution connue à un problème de conception récurrent.

Il existe une 


```java
public class Connexion {
	
	//Attributs
	private static Connection _instance = null;

	//constructeur privé pour qu'il ne soit pas possible d'instencier la classe
	private Connexion () 
	{
		
	}
	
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