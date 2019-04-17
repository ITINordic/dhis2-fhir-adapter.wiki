The current versions has the limitations that are detailed in the following sections. 

### FHIR REST Interfaces
The *current* purpose of the FHIR REST interfaces is not to replace the existing DHIS 2 interfaces. The FHIR REST interfaces that are provided by the Adapter should allow systems to access DHIS 2 Tracker using FHIR.

The conformance statement may not contain the final fields that are available for filtering of FHIR resources. These depend on the mapping of the FHIR resources and information is not yet included in the conformance statement. Additionally, the conformance statement may contain more FHIR resources and operations on them than the definitions of the configured mappings.

### Import to DHIS 2 with FHIR Subscriptions
The Adapter supports REST Hook based FHIR Subscriptions with and without payload. Other subscription types are not yet supported.

### Export from DHIS 2 to a FHIR Server
The data to be exported from DHIS 2 is retrieved from DHIS 2 by polling for recently changed or updated items. The interval for the polling can be configured. To reduce load on DHIS 2 servers, the polling interval should not be too low.


