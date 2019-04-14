Hello There,

I would take a moment to explain about the important methods that we have used in this project here for quick reference.

### /TeamcenterJDBCConnection/src/com/teamcenter/jdbc/sqlprocessors/TcJdbcSqlProcessor.java

This class has the implementation to make a connection with the database, execute a query and return results to the caller. It also has the implementations to close the open resources like db connections, result of queries etc.

* `Class.forName()` This is needed to load the JDBC driver specified in the input. In this case, it would be the JDBC driver [supplied by the vendor, Oracle](https://imgur.com/5gUSPLY). Typically, when the `new` keyword is used for instantiating an instance of a class, two things happen.
1. An in-memory representation of the corresponding class from the .class files is created. This is when the statics are initialized.
2. An instance from the in-memory representation of the class actually gets created. This is when the instance variables are initialized.

`Class.forName`, does only the first one. It would just load an instance of the class that is specified in the input.

* `DriverManager.getConnection()` This method establishes a database connection by taking the URL, username and password as input.
* `dbConnection.createStatement()` and `sqlStatement.executeQuery(sqlToExecute)` A Statement is an interface that represents a SQL statement. You execute Statement objects, and they generate ResultSet objects, which is a table of data representing a database result set. 
* `*.close()` These are the close methods that close the different resources like database connections, statements and result tables. And naturally, we should be closing them starting with the result set, then with the statement and finally with the connection to the database.

### /TeamcenterJDBCConnection/src/com/teamcenter/jdbc/driverprograms/TcJdbcMainDriver.java
This is the client driver program for our TcJdbcSqlProcessor class and would run an SQL and map the results to a Java.util.map and display the results. Since there can be different clients connecting to the SQL engine, the conversion from ResultSet to a java.util.Map is supposed to be done by the client itself, and consequently, we have the two methods mentioned below:

* `sqlProcessor.executeSQL()` This method would execute the input SQL and give the results back in the form of a ResultSet.
* `getItemIdAndOwners()` This method would take the ResultSet obtained by the SQL executed above and would build a Map out of it, with the key being the ItemID in Teamcenter and the value being the Owner name of it in Teamcenter.

There is a lot to JDBC that you may want to explore, you can get started [here](https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html).


Thanks,
Pavan.
