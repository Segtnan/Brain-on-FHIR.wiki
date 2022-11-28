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