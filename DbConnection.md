the DbConnection is a data-class. It stores 4 parameters:
1. `connection`: This is the java.sql.Connection that connects to a specific Gaian node.
2. `sourceList`: This is the tenant ID of a specific database connected to the Gaian node.
3. `node`: This is the name of the Gaian node.
4. `leaf`: This is the jdbc URL of the specific database.

Node and leaf are returned by all queries made to Gaian, which allows us to find the correct DbConnection.

Furthermore it is possible to use the `setResult` and related methods to save a query result as a hashmap, with column names as keys and results as values.