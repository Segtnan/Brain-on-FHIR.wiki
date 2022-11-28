Hapi FHIR is based on the idea of resource providers. The resource providers implements the functionality for all CRUD operations, that is create, read, update, delete. When the webservlet receives requests for these operations, they are forwarded to the responsible resource provider, and the appropriate method is called, e.g. read for a read request.

## Read
The read method receives are parameters `theRequestDetails`, which contains the tenant ID, and `theId`, which is the ID that is being requested.
First we try to find the appropriate connection by calling the 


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

    DbConnection dbConn;
    if(theRequestDetails.getTenantId().equals("all")){
        dbConn = (DbConnection) dbHandler.getSourceMap().values().toArray()[0];
    } else {
        dbConn = dbHandler.getSourceMap().get(theRequestDetails.getTenantId());
    }

    Patient patient = ctx.newJsonParser().parseResource(Patient.class, dbConn.getResult().get("JSON"));
    Meta meta = new Meta().setSource(dbConn.sourceList);
    if(dbConnections.size()>1){
        meta = meta.addTag("http://terminology.hl7.org/CodeSystem/common-tags","actionable","Actionable");
    }
    patient.setMeta(meta);
    return patient;
}
```