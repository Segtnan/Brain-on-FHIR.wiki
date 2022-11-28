Hapi FHIR is based on the idea of resource providers. The resource providers implements the functionality for all CRUD operations, that is create, read, update, delete. When the webservlet receives requests for these operations, they are forwarded to the responsible resource provider, and the appropriate method is called, e.g. read for a read request.

## Read
The read method is annotated by `@Read()` and receives the parameters `theRequestDetails`, which contains the tenant ID, and `theId`, which is the ID that is being requested.

The first step is to find the UUID in the Gaian network. During this search, we also save the result, so we can use it later.
```java
ArrayList<DbConnection> dbConnections = this.dbHandler.findConnection(theId.getIdPart(), FederatedDbHandler.ResourceType.PATIENT, theRequestDetails.getTenantId(),true);
```

Next, we do some simple error handling. In the case that a specific tenant ID has been specified and multiple matches are still found, we return an UnprocessableEntityException. The underlying assumption here is that while ID collisions can happen across the Gaian network, within a specific database, no such ID collisions must exist. The next step is to verify that a resource with the given ID was found. If this is not the case, a ResourceNotFoundException is thrown.
```java
if(!theRequestDetails.getTenantId().equals("all") && dbConnections.size() > 1){
    throw new UnprocessableEntityException();
}
if(dbConnections.size() == 0){
    throw new ResourceNotFoundException(theId);
}
```
The saved result in the DbConnection is retrieved and parsed. It is only possible to return a single object, so the first hit is picked.
```java
DbConnection dbConn = dbConnections.get(0);
Patient patient = ctx.newJsonParser().parseResource(Patient.class, dbConn.getResult().get("JSON"));
```

Finally, the meta tag is set. Here the source is set to the sourcelist from the DbConnection, which corresponds to the tenant ID. Furthermore, in case multiple matches were found, the Actionable flag is raised, indicating the user should seek further information, as an ID collision was found. Lastly, the patient is returned.
```java
Meta meta = new Meta().setSource(dbConn.sourceList);
if(dbConnections.size()>1){
    meta = meta.addTag("http://terminology.hl7.org/CodeSystem/common-tags","actionable","Actionable");
}
patient.setMeta(meta);
return patient;
```


```java
@Read()
public Patient read(RequestDetails theRequestDetails, @IdParam IdType theId) {
    ArrayList<DbConnection> dbConnections = this.dbHandler.findConnection(theId.getIdPart(), FederatedDbHandler.ResourceType.PATIENT, theRequestDetails.getTenantId(),true);
    if(!theRequestDetails.getTenantId().equals("all") && dbConnections.size() > 1){
        throw new UnprocessableEntityException();
    }
    if(dbConnections.size() == 0){
        throw new ResourceNotFoundException(theId);
    }

    DbConnection dbConn = dbConnections.get(0);
    Patient patient = ctx.newJsonParser().parseResource(Patient.class, dbConn.getResult().get("JSON"));

    Meta meta = new Meta().setSource(dbConn.sourceList);
    if(dbConnections.size()>1){
        meta = meta.addTag("http://terminology.hl7.org/CodeSystem/common-tags","actionable","Actionable");
    }
    patient.setMeta(meta);
    return patient;
}
```

## Update
The update method is annotated by `@Update`. It also takes `theRequestDetails` and `theId` as parameters like the read method, but in addition, it also takes `theRawBody`, which is the raw json string of the updated object in the request, as well as `theEncodingEnum` that signifies which encoding is used for the raw json string.
Again, the first step is error handling and locating the ID in the Gaian network. Using the keyword `all` is forbidden for updates, as it is important to specify the exact location to update. After checking for this, if multiple matches (i.e. internal ID collision) were found internally in a specific database, an UnproccessableEntityException is thrown. The last check is whether or not the ID was actually found.
```java
if(theRequestDetails.getTenantId().equals("all")){
    throw new UnprocessableEntityException("Invalid tenant id");
}
ArrayList<DbConnection> dbConnections = dbHandler.findConnection(theId.getIdPart(), FederatedDbHandler.ResourceType.PATIENT, theRequestDetails.getTenantId());
if(dbConnections.size()>1){
    throw new UnprocessableEntityException();
}
if(dbConnections.size() == 0){
    throw new ResourceNotFoundException(theId);
}
```

When the correct ID has been located, an update query is constructed and sent to the Gaian node. The query uses the SQL language from Gaian, which is required in order to use Gaian functions. `select * from new com.ibm.db2j.GaianQuery` constructs a Gaian query that is distributed to all nodes and their connected databases. However, using the `SOURCELIST` argument, we specify that this query should only be distributed to the database with the correct tenant ID.
```java
DbConnection dbConn = dbConnections.get(0);
String query = String.format("select * from new com.ibm.db2j.GaianQuery('update patient set json=''%s'' where uuid=''%s''', 'with_provenance', 'SOURCELIST=%s') Q",theRawBody,theId.getIdPart(),dbConn.sourceList);
try{
    dbConn.connection.createStatement().executeQuery(query);
} catch (SQLException e) {
    throw new ResourceNotFoundException(theId);
}
```
The return value is a blank MethodOutcome, which defaults to a HTTP response 200 ok.
```java
@Update
public MethodOutcome update(RequestDetails theRequestDetails, @IdParam IdType theId, @ResourceParam Patient sqr, @ResourceParam String theRawBody,
                            @ResourceParam EncodingEnum theEncodingEnum) {
    if(theRequestDetails.getTenantId().equals("all")){
        throw new UnprocessableEntityException("Invalid tenant id");
    }
    ArrayList<DbConnection> dbConnections = dbHandler.findConnection(theId.getIdPart(), FederatedDbHandler.ResourceType.PATIENT, theRequestDetails.getTenantId());
    if(dbConnections.size()>1){
        throw new UnprocessableEntityException();
    }
    if(dbConnections.size() == 0){
        throw new ResourceNotFoundException(theId);
    }
    DbConnection dbConn = dbConnections.get(0);
    String query = String.format("select * from new com.ibm.db2j.GaianQuery('update patient set json=''%s'' where uuid=''%s''', 'with_provenance', 'SOURCELIST=%s') Q",theRawBody,theId.getIdPart(),dbConn.sourceList);
    try{
        dbConn.connection.createStatement().executeQuery(query);
    } catch (SQLException e) {
        throw new ResourceNotFoundException(theId);
    }
    return new MethodOutcome();


}
```


## Create
The create method is annotated by `@Create` and uses the same parameters as the update method. Create is very simple. The only explicit validation here is to check that the tenant ID exists. This check inherently also checks that the tenant ID `all` isn't used. The object contained in the request is parsed to verify it's correctness, and then sent to the specified database.

The return value is a blank MethodOutcome, which defaults to a HTTP response 200 ok.
```java
@Create
public MethodOutcome createPatient(RequestDetails theRequestDetails, @ResourceParam Patient thePatient, @ResourceParam String theRawBody,
                                   @ResourceParam EncodingEnum theEncodingEnum) {
    DbConnection dbConn = this.dbHandler.getSourceMap().get(theRequestDetails.getTenantId());
    Patient patient = ctx.newJsonParser().parseResource(Patient.class, theRawBody);
    if(dbConn == null){
        throw new UnprocessableEntityException("Invalid tenant ID");
    }
    String query = String.format("select * from new com.ibm.db2j.GaianQuery('insert into patient values(''%s'',''%s'')', 'with_provenance', 'SOURCELIST=%s') Q", patient.getId().substring(8), theRawBody, dbConn.sourceList);
    try{
        dbConn.connection.createStatement().executeQuery(query);
    } catch (SQLException e) {
        throw new RuntimeException(e);

    }
    return new MethodOutcome();
}
```

## Delete
The delete method is annotated by `@Delete()`. It works very similarly to the create method, except instead of only locating the correct database using the tenant ID, it also verifies that the supplied resource ID exists. After this check, it creates the delete query and send it to the correct database.
```java
@Delete()
public void deletePatient(RequestDetails theRequestDetails, @IdParam IdType theId) {
    DbConnection dbConn = this.dbHandler.getSourceMap().get(theRequestDetails.getTenantId());
    if(dbConn == null){
        throw new UnprocessableEntityException("Invalid tenant ID");
    }
    String query = String.format("select * from new com.ibm.db2j.GaianQuery('delete from patient where uuid=''%s''', 'with_provenance', 'SOURCELIST=%s') Q", theId.getIdPart(), dbConn.sourceList);
    try{
        dbConn.connection.createStatement().executeQuery(query);
    } catch (SQLException e) {
        throw new ResourceNotFoundException(theId);
    }

}
```
