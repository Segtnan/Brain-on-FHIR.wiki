The SegtnanRestfulServer class extends the javax restful server and initializes the webservlet. It has only one method called initialize.
```java
protected void initialize() throws ServletException {
	// Create a context for the appropriate version
	FhirContext ctx = FhirContext.forR4();
	setFhirContext(ctx);
	setTenantIdentificationStrategy(new UrlBaseTenantIdentificationStrategy());
	FederatedDbHandler dbHandler = new FederatedDbHandler();
	// Register resource providers
	registerProvider(new SegtnanQuestionnaireResponseResourceProvider(ctx, dbHandler));
	registerProvider(new PatientResourceProvider(ctx, dbHandler));

	// Format the responses in nice HTML
	registerInterceptor(new ResponseHighlighterInterceptor());
} 
```

The initialize method establishes the FHIR context used by this server, the data multi tenancy strategy, creates the Federated DB handler, and registers the resource providers.
