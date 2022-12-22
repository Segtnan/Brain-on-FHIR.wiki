The SegtnanQuestionnaireResponseResourceProvider implements read and update operations for the SegtnanQuestionnaireResponse resource. This class was implemented in the first iteration of development, and thus doesn't use all the helper functions implemented in FederatedDbHandler and DbConnection.

## Read

The read method is annotated by @Read() and receives the parameters theRequestDetails, which contains the tenant ID, and theId, which is the ID that is being requested.

First, a new SegtnanQuestionnaireResponse object is initialized.

```java
SegtnanQuestionnaireResponse retVal = new SegtnanQuestionnaireResponse();
```
A query is then sent to the federation to retrieve all objects with the given ID.
```java
String query = String.format("select * from new com.ibm.db2j.GaianTable('segtnan', 'with_provenance') T where uuid='%s'",
                 theId.getIdPart());

ResultSet rs = connect.createStatement().executeQuery(query);
```




