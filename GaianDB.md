GaianDB is a federated database system. It is made up of a network of Gaian nodes. In order to achieve our setup, we have configured Gaian in the following way.

In all of the following descriptions, the GUI that comes with GaianDB was used to send commands, however this can also be done with the queryDerby.sh script that comes with the install. The GUI and the queryDerby script allows the user to interact with the management API in Gaian. It is also possible to add these configurations directly to the Gaian config file instead.

## Hardwired connections
Because our Gaian Nodes are running on separate networks, a hardwired connection must be used to connect two nodes. The function to do this is
```
call gconnectx( <ConnectionID>, <HostName>, <Port Number>, <Remote Node UserName>, <Remote Node Password> )
```
This results in the following being added to the configuration file:
```
MAIN-NODE_DRIVER=org.apache.derby.jdbc.ClientDriver
MAIN-NODE_PWD=PASSWORD_HASH
DEFINED_GAIAN_CONNECTIONS=MAIN-NODE
MAIN-NODE_URL=jdbc:derby://xxx.xxx.xxx.xxx:6414/gaiandb;create=true
MAIN-NODE_USR=gaiandb
```
Here the ConnectionID is `MAIN-NODE`. This is simply a name to refer to this hardwired connection by. HostName and port number defines the `MAIN-NODE_URL`. Remote Node UserName and Password determines which GaianDB user we attempt to connect as.

To complete the hardwired connection, it is necessary so configure both nodes to connect to each other. 


## RDB Connection
In order to connect to a database, an RDB connection must first be made. This is done with the following API call:
```
call setrdbc(cid, driver, url, usr, pwd)
```
cid is the name of the connection. The url is the jdbc url for the database. Usr and pwd are the user credentials to authorize access to the database. Finally, a jdbc driver is required. The jdbc driver has to be placed in the `lib` directory in the Gaian installation. This project uses MySQL. The jdbc driver for MySQL can be found here [https://dev.mysql.com/downloads/connector/j/?os=26](https://dev.mysql.com/downloads/connector/j/?os=26)
This results in the following configuration:
```
MYSQL-CON_USR=root
MYSQL-CON_URL=jdbc:mysql://localhost:3306/segtnan
MYSQL-CON_PWD=PASSWORD_HASH
MYSQL-CON_DRIVER=com.MySQL.jdbc.Driver
```


## Sourcelist
In order to create the tenant IDs used by Hapi FHIR, a sourcelist must be configured. This is done with the following API call:
```
call setsourcelist(listid, cids*)
```
Listid is the tenant ID. Cids is the corresponding database connection id. Note that this is actually a list, but this project uses only a single database for each sourcelist. This is because a sourcelist must be specified when issuing create, update, and delete operations.
This results in the following configuration:
```
RDBMS_SOURCELIST=MYSQL-CON
```


## Logical tables
To federate a table in an RDB, a logical table must be defined. This is done with the following API call:
```
call setltforrdbtable(<New Logical Table Name>, <Database Connection>, <Selection Predicate>)
```
Logical table name is the name of the new federated table. In our configuration, we always used the same name as the original table. Database connection is the cid of the database connection. Selection predicate can be advanced, but in our configuration we simply federate the entire table.
Thus, an example of using this API call could be:
```
call setltforrdbtable("segtnan", "MYSQL-CON", "segtnan")
```
Gaian will automatically determine the required table structure to create the logical table. 
This will result in the following configuration:
```
SEGTNAN_CONSTANTS=
SEGTNAN_DS0_CONNECTION=MYSQL-CON segtnan
SEGTNAN_DEF=UUID CHAR(64), ZGROUP INTEGER, GROUP_ID CHAR(64), ZSTATUS BIT, DATE_OF_TEST TIMESTAMP, DATE_OF>
SEGTNAN_DS0_OPTIONS=MAP_COLUMNS_BY_POSITION
```
For the patient table, the configuration looks like this:
```
PATIENT_DEF=UUID VARCHAR(128), JSON VARCHAR(32672)
PATIENT_CONSTANTS=
PATIENT_DS0_CONNECTION=MYSQL-CON patient
PATIENT_DS0_OPTIONS=MAP_COLUMNS_BY_POSITION
```



