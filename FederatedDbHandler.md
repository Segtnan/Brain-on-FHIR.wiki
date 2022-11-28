The FederatedDbHandler is responsible for maintaining connections to the Gaian network. 

## scanForDbs
Upon instantiation, the FederatedDbHandler will call the scanForDbs method and connect to a node in the network, and read the `source` table. This table contains information for all connected databases. It will store this information in a DbConnection object. Furthermore, it will create 2 maps. The first map is the dbMap, which uses the gaian node+leaf string as a key. The second map `sourceMap` uses the sourcelist, which is equivalent to the tenant ID, as the key. These two maps enables us to switch connections to the correct Gaian node, when updates, create, and delete requests are received.


```java
public void scanForDbs(){
    try {
        Class.forName("org.apache.derby.jdbc.ClientDriver").newInstance();
        this.connect = DriverManager
                .getConnection("jdbc:derby://18.197.78.189:6414/gaiandb","gaiandb","passw0rd");
        ResultSet rs = connect.createStatement().executeQuery(
                "select * from new com.ibm.db2j.GaianQuery('select * from source', 'with_provenance') GQ");
        while(rs.next()){
            DbConnection dbConn = new DbConnection(DriverManager
                    .getConnection(rs.getString("url"),"gaiandb","passw0rd"),
                    rs.getString("sourcelist"),
                    rs.getString("node"),
                    rs.getString("leaf"));
            this.dbMap.put(rs.getString("node")+rs.getString("leaf"), dbConn);
            this.sourceMap.put(dbConn.sourceList, dbConn);
        }
    } catch (Exception e) {
        e.printStackTrace();
        throw new RuntimeException(e);
    }
}
```


## findConnection
A helper function has also been created `findConnection`. Given a UUID and a resource type, optionally a tenant ID as well, this method will return a list of DbConnections which have this specific UUID in their databases. It has a last parameter `saveResult`, which, when set to true, will also return the read information for the UUID. 
```java
public ArrayList<DbConnection> findConnection(String uuid, ResourceType resourceType, String tenantID, boolean saveResult){
    String table = "";
    switch (resourceType){
        case PATIENT:
            table = "patient";
            break;
        case SEGTNAN_QUESTIONNAIRE_RESPONSE:
            table = "segtnan";
            break;
    }
    try {
        ResultSet rs = this.connect.createStatement().executeQuery(
                String.format("select * from new com.ibm.db2j.GaianTable('%s', 'with_provenance') T where uuid='%s'",
                        table,
                        uuid));
        ArrayList<DbConnection> arr = new ArrayList<DbConnection>();
        while (rs.next()) {
            // GaianTable appends the table name as well, split to remove
            DbConnection dbConnection = this.dbMap.get((rs.getString("gdb_node") + rs.getString("gdb_leaf")).split("::")[0]);
            if(dbConnection.sourceList.equals(tenantID) || tenantID.equals("all")){
                if(saveResult){
                    HashMap<String,String> result = new HashMap<>();
                    for (int i = 1; i <= rs.getMetaData().getColumnCount(); i++) {
                        result.put(rs.getMetaData().getColumnLabel(i),rs.getString(i));
                    }
                    dbConnection.setResult(result);
                }
                arr.add(dbConnection);
            }
        }
        return arr;
    } catch (SQLException e) {
        e.printStackTrace();
        throw new RuntimeException(e);
    }
}
```