Existing and new FHIR Resources are configured with a FHIR Resource Mapping. Every FHIR Resource Mapping for a FHIR Resource is assigned to FHIR Resource that is associated with the Tracked Entity Type in which context the transformation occurs.

The FHIR Resource Mapping defines various settings to set common things that are not related to a rule, for example:

* DHIS 2 Tracked Entity Instance
* Organisation Unit
* GEO Location
* Various Dates (e.g. enrollment date or effective date)

A list of examples and their script assignments can be retrieved by executing the following shell command. These are defined for the Tracked Entity Type that is related FHIR Resource Patient.

```bash
curl -u 'admin:district' 'http://localhost:8081/api/fhirResourceMappings'
```

The scripts that are reference by the FHIR Resource Mappings can be used an example for creating own FHIR Resource Mappings.
