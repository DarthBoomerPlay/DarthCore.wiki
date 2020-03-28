# MySQLManager
This utility will help to work with the MySQL database.\
Version Support: 1.8 - 1.15.1

```java

public void setupMySQL(String host, int port, String database, String user, String password) // setup MySQL connection

public void execute(boolean async, String sql, Object... elements) // execute UPDATE,INSERT and etc.

public <T> T executeQuery(boolean async, String sql, ResponseHandler<T, ResultSet, SQLException> handler, Object... elements) // execute SELECT and etc.

//
// Example to usage:
//
MySQLManager mysql = DCore.getMySQLManager();

public void onEnable() {
    mysql.setupMySQL("localhost", 3306, "test_base", "root", "123123");
    String name="DarthCore";
    String version="0.1-0":

    mysql.executeQuery(false, "SELECT * FROM settings WHERE name=?", (rs) -> {
        try {
            String ver = rs.getString("version");
            if(version != ver) { 
                mysql.execute(false, "UPDATE settings SET version=? WHERE name=?", new Object[] { version,name });
            }
        } catch {SQLException e) { 
            e.printStackTrace(); 
        }
    }, new Object[] { name });
}

```