# Overview
OpenMRS can be connected to the Adapter as a FHIR client directly. On this page you can find the steps that are required to establish the connection. **This approach may not be suitable for environments with a high load or may require additional hardware in such a case for processing the data.**

# Setup of DHIS2 FHIR Adapter
The DHIS2 FHIR Adapter receives a request from OpenMRS that indicates that a FHIR resource should be synchronized. This request causes that the DHIS2 FHIR Adapter retrieves the corresponding FHIR resource from OpenMRS and queues it for synchronization. It may be required to enrich (e.g. managing organization of Patient) the DHIS2 resource that is retrieved from OpenMRS.

Import must have been enabled in the configuration file of the DHIS2 FHIR Adapter. The snippet below contains the relevant settings.

```yaml
spring:
  # Settings of the Artemis message queueing system. For a non-clustered
  # installation the embedded client can be used where the data is stored
  # on the local file system.
  artemis:
    # Settings for the embedded client, that can be used for a non-clustered
    # installation.
    embedded:
      # Specifies of the embedded client should be enabled. If the adapter
      # runs in a clustered environment the embedded client must not be enabled
      # and host, port, username and password for the Artemis broker must be
      # specified.
      enabled: true

management:
  health:
    jms:
      # JMS health check can be enabled when Artemis queue is available.
      enabled: false

dhis2.fhir-adapter:
  # Specifies if the automatic import of FHIR resources to DHIS2 is enabled.
  import-enabled: true
```

**Important Note:** Before doing this configuration the initial setup for the mapping of the FHIR Patient to the DHIS 2 Tracked Entity Type Person should have been completed.

## Setup of Enrichment
The enrichment of the managing organization of FHIR Patient is done by a JavaScript, that needs to be configured. The following commands used predefined IDs when creating new configuration data.

### Create Script
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scripts/b281aed3-a397-4731-b704-cff5ef8e194c -d '{
  "name": "OpenMRS: Transforms Resources",
  "description": "OpenMRS FHIR Resource transformation.",
  "code": "OPENMRS_TRANSFORM",
  "scriptType": "TRANSFORM_FHIR",
  "returnType": "BOOLEAN",
  "variables": [
    "UTILS",
    "RESOURCE"
  ]
}'
```

### Assign Script Source to Script
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scriptSources/4fdff9cb-431b-46e3-bfb3-b439e605f9ba -d $'{
  "sourceText": "var organizationSystem = utils.getResourceSystem(\'Organization\');\\nif ((organizationSystem != null) && (organizationSystem.getDefaultValue() != null))\\n{\\n  var organization = utils.createResource(\'Organization\');\\n  organization.addIdentifier().setSystem(organizationSystem.getSystem()).setValue(organizationSystem.getDefaultValue());\\n  resource.setManagingOrganization(null);\\n  resource.getManagingOrganization().setResource(organization);\\n}\\ntrue",
  "sourceType": "JAVASCRIPT",
  "fhirVersions": [
    "DSTU3",
    "R4"
  ],
  "script": "http://localhost:8081/api/scripts/b281aed3-a397-4731-b704-cff5ef8e194c"
}'
```

### Create Executable Script
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/executableScripts/ea9400a8-d1f0-4150-9d17-6f00fe9b86b7 -d '{
  "name": "OpenMRS: Transforms the Resource",
  "code": "OPENMRS_TRANSFORM",
  "script": "http://localhost:8081/api/scripts/b281aed3-a397-4731-b704-cff5ef8e194c"
}'
```

## Register Identifier Systems
### Register OpenMRS Patient Identifier System
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/systems/92989ff0-44b9-4c43-ac02-4f7135a0a582 -d '{
  "name": "OpenMRS Patient ID",
  "code": "OPENMRS_PATIENT_ID",
  "systemUri": "OpenMRS ID",
  "fhirDisplayName": "Patient ID"
}'
```

### Register Placeholder Identifier System for Organization
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/systems/32fe0862-f0e2-458f-b17d-698a808f44ed -d '{
  "name": "OpenMRS Organization ID",
  "code": "OPENMRS_ORGANIZATION_ID",
  "systemUri": "OpenMRS Organization ID",
  "fhirDisplayName": "Organization ID"
}'
```

### Register Placeholder Identifier System for Location
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/systems/c20356ed-f0cd-4511-b500-fff567995eb9 -d '{
  "name": "OpenMRS Location ID",
  "code": "OPENMRS_LOCATION_ID",
  "systemUri": "OpenMRS Location ID",
  "fhirDisplayName": "Location ID"
}'
```

## FHIR Client for OpenMRS
### Create FHIR Client
The FHIR Endpoint contains the basic authentication of OpenMRS. This example contains username `admin` and password `Admin123`. The adapter endpoint contains the username `openmrs` and the password `openmrs_1` that must be entered in the OpenMRS Sync2 module configuration.

The encoding of username and password to a basic authorization header can be done for example on the following web site (no security critical data should be entered there): https://www.blitter.se/utils/basic-authentication-header-generator/

```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474 -d '{
  "name": "OpenMRS",
  "code": "OPENMRS",
  "description": "OpenMRS instance.",
  "fhirVersion": "DSTU3",
  "remoteSyncEnabled": true,
  "dhisEndpoint": {
    "authenticationMethod": "BASIC",
    "username": "admin",
    "password": "district"
  },
  "fhirEndpoint": {
    "baseUrl": "http://localhost:8090/openmrs/ws/fhir",
    "useRemote": true,
    "headers": [
      {
        "name": "Authorization",
        "value": "Basic YWRtaW46QWRtaW4xMjM=",
        "secure": true
      }
    ]
  },
  "adapterEndpoint": {
    "baseUrl": "http://localhost:8081",
    "authorizationHeader": "Basic b3Blbm1yczpvcGVubXJzXzE=",
    "subscriptionType": "REST_HOOK_WITH_JSON_PAYLOAD"
  }
}'
```

### Create FHIR Client Resources
```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources -d '{
  "fhirResourceType": "ORGANIZATION",
  "description": "Subscription for all Organizations.",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474"
}'
```

The location will be enriched with the managing organization by the specified import transformation script.
```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources -d '{
  "fhirResourceType": "LOCATION",
  "description": "Subscription for all Locations.",
  "impTransformScript": "http://localhost:8081/api/executableScripts/ea9400a8-d1f0-4150-9d17-6f00fe9b86b7",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474"
}'
```

The patient will be enriched with the managing organization by the specified import transformation script.
```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources -d '{
  "fhirResourceType": "PATIENT",
  "description": "Subscription for all Patients.",
  "impTransformScript": "http://localhost:8081/api/executableScripts/ea9400a8-d1f0-4150-9d17-6f00fe9b86b7",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474"
}'
```

```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources -d '{
  "fhirResourceType": "OBSERVATION",
  "description": "Subscription for all Observations.",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474"
}'
```

### Create FHIR Client Systems
FHIR organizations use a default value of `OU_278320`, which is the organization unit code of Connaught Hospital in Sierra Leone demo database. All data of the connected OpenMRS instance will be assigned with this configuration to this facility.

```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientSystems -d '{
  "fhirResourceType": "ORGANIZATION",
  "defaultValue": "OU_278320",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474",
  "system": "http://localhost:8081/api/systems/32fe0862-f0e2-458f-b17d-698a808f44ed"
}'
```

```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientSystems -d '{
  "fhirResourceType": "LOCATION",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474",
  "system": "http://localhost:8081/api/systems/c20356ed-f0cd-4511-b500-fff567995eb9"
}'
```

For patients that are imported from OpenMRS the national identifier will be prefixed by `OMRS-`.
```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientSystems -d '{
  "fhirResourceType": "PATIENT",
  "codePrefix": "OMRS-",
  "fhirClient": "http://localhost:8081/api/fhirClients/2fdefe73-7345-485f-b289-36ebcb1c5474",
  "system": "http://localhost:8081/api/systems/92989ff0-44b9-4c43-ac02-4f7135a0a582"
}'
```

# Setup of OpenMRS

## Required Software
- OpenMRS Platform 2.1.4 WAR
- OpenMRS Reference Application 2.8.0 Addons
- OpenMRS FHIR Module 1.16.0
- OpenMRS Atomfeed Module 1.0.8
- OpenMRS Sync2 Module 1.4.0

## Atomfeed Module Configuration
Atomfeed is responsible to collect the IDs of created, updated and deleted entities in OpenMRS. It is required by the Sync2 module to determine which data needs to be synchronized.

The following configuration snippet contains only the feed configurations that must be enabled. The existing feed configuration should not be replaced. Just the specified feed configurations should be enabled.

```json
{
  "feedFilterBeans": [],
  "feedConfigurations": [
    {
      "openMrsClass": "org.openmrs.Obs",
      "enabled": true,
      "title": "Observation",
      "category": "observation",
      "linkTemplates": {
        "rest": "/ws/rest/v1/obs/{uuid}?v=full",
        "fhir": "/ws/fhir/Observation/{uuid}"
      },
      "feedWriter": null
    },
    {
      "openMrsClass": "org.openmrs.Encounter",
      "enabled": true,
      "title": "Encounter",
      "category": "encounter",
      "linkTemplates": {
        "rest": "/ws/rest/v1/encounter/{uuid}?v=full",
        "fhir": "/ws/fhir/Encounter/{uuid}"
      },
      "feedWriter": null
    },
    {
      "openMrsClass": "org.openmrs.Patient",
      "enabled": true,
      "title": "Patient",
      "category": "patient",
      "linkTemplates": {
        "rest": "/ws/rest/v1/patient/{uuid}?v=full",
        "fhir": "/ws/fhir/Patient/{uuid}"
      },
      "feedWriter": null
    },
    {
      "openMrsClass": "org.openmrs.Location",
      "enabled": true,
      "title": "Location",
      "category": "location",
      "linkTemplates": {
        "rest": "/ws/rest/v1/location/{uuid}?v=full",
        "fhir": "/ws/fhir/Location/{uuid}"
      },
      "feedWriter": null
    }
  ]
}
```

## Sync2 Module Configuration
First the following global property must be changed to the specified value. This should ensure that the content of the OpenMRS instance will not be overridden by the content of the FHIR server and no manual conflict resolution is required. The newest resource (will be the resource on OpenMRS instance) will override the older resource every time.

`sync2.mergeBehavior = sync2.newIsTheBestMergeBehaviour`

The following configuration assumes that the OpenMRS instance is available on port 8090 of localhost and the Sync2 to DHIS2 FHIR Adapter can be reached on port 8081 on localhost. The push is performed any 30 seconds (as long as there is changed data to push).

The FHIR client host address must end in the ID of the FHIR client resource that has been configured by the adapter.

```json
{
  "general" : {
    "parentFeedLocation" : "http://localhost:8091/openmrs",
    "localFeedLocation" : "http://localhost:8090/openmrs",
    "localInstanceId" : "test",
    "persistSuccessAudit" : true,
    "persistFailureAudit" : true,
    "clients" : {
      "fhir" : {
        "hostAddress" : "http://localhost:8081/remote-fhir-sync/2fdefe73-7345-485f-b289-36ebcb1c5474",
        "login" : "openmrs",
        "password" : "openmrs_1"
      }
    }
  },
  "push" : {
    "enabled" : true,
    "schedule" : 30,
    "classes" : [ {
      "classTitle" : "Location",
      "category" : "location",
      "openMrsClass" : "org.openmrs.Location",
      "enabled" : false,
      "preferredClient" : "fhir"
    }, {
      "classTitle" : "Allergy",
      "category" : "allergy",
      "openMrsClass" : "org.openmrs.Allergy",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Observation",
      "category" : "observation",
      "openMrsClass" : "org.openmrs.Obs",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Encounter",
      "category" : "encounter",
      "openMrsClass" : "org.openmrs.Encounter",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Visit",
      "category" : "visit",
      "openMrsClass" : "org.openmrs.Visit",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Provider",
      "category" : "provider",
      "openMrsClass" : "org.openmrs.Provider",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Drug",
      "category" : "drug",
      "openMrsClass" : "org.openmrs.Drug",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Form",
      "category" : "form",
      "openMrsClass" : "org.openmrs.Form",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Order",
      "category" : "order",
      "openMrsClass" : "org.openmrs.Order",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Program Enrollment",
      "category" : "programenrollment",
      "openMrsClass" : "org.openmrs.PatientProgram",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Person",
      "category" : "person",
      "openMrsClass" : "org.openmrs.Person",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Patient",
      "category" : "patient",
      "openMrsClass" : "org.openmrs.Patient",
      "enabled" : true,
      "preferredClient" : "fhir"
    }, {
      "classTitle" : "Relationship",
      "category" : "relationship",
      "openMrsClass" : "org.openmrs.Relationship",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Cohort",
      "category" : "cohort",
      "openMrsClass" : "org.openmrs.Cohort",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Visit Type",
      "category" : "visittype",
      "openMrsClass" : "org.openmrs.VisitType",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Concept",
      "category" : "concept",
      "openMrsClass" : "org.openmrs.Concept",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "User",
      "category" : "user",
      "openMrsClass" : "org.openmrs.User",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Program",
      "category" : "program",
      "openMrsClass" : "org.openmrs.Program",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Privilege",
      "category" : "privilege",
      "openMrsClass" : "org.openmrs.Privilege",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "AuditMessage",
      "category" : "audit_message",
      "openMrsClass" : "org.openmrs.module.sync2.api.model.audit.AuditMessage",
      "enabled" : false,
      "preferredClient" : null
    } ]
  },
  "pull" : {
    "enabled" : false,
    "schedule" : 43200,
    "classes" : [ {
      "classTitle" : "Location",
      "category" : "location",
      "openMrsClass" : "org.openmrs.Location",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Allergy",
      "category" : "allergy",
      "openMrsClass" : "org.openmrs.Allergy",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Observation",
      "category" : "observation",
      "openMrsClass" : "org.openmrs.Obs",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Encounter",
      "category" : "encounter",
      "openMrsClass" : "org.openmrs.Encounter",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Visit",
      "category" : "visit",
      "openMrsClass" : "org.openmrs.Visit",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Provider",
      "category" : "provider",
      "openMrsClass" : "org.openmrs.Provider",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Drug",
      "category" : "drug",
      "openMrsClass" : "org.openmrs.Drug",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Form",
      "category" : "form",
      "openMrsClass" : "org.openmrs.Form",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Order",
      "category" : "order",
      "openMrsClass" : "org.openmrs.Order",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "DrugOrder",
      "category" : "drug_order",
      "openMrsClass" : "org.openmrs.DrugOrder",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "TestOrder",
      "category" : "test_order",
      "openMrsClass" : "org.openmrs.TestOrder",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Program Enrollment",
      "category" : "programenrollment",
      "openMrsClass" : "org.openmrs.PatientProgram",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Person",
      "category" : "person",
      "openMrsClass" : "org.openmrs.Person",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Patient",
      "category" : "patient",
      "openMrsClass" : "org.openmrs.Patient",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Relationship",
      "category" : "relationship",
      "openMrsClass" : "org.openmrs.Relationship",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Cohort",
      "category" : "cohort",
      "openMrsClass" : "org.openmrs.Cohort",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "Visit Type",
      "category" : "visittype",
      "openMrsClass" : "org.openmrs.VisitType",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Concept",
      "category" : "concept",
      "openMrsClass" : "org.openmrs.Concept",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "User",
      "category" : "user",
      "openMrsClass" : "org.openmrs.User",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Program",
      "category" : "program",
      "openMrsClass" : "org.openmrs.Program",
      "enabled" : false,
      "preferredClient" : null
    }, {
      "classTitle" : "Privilege",
      "category" : "privilege",
      "openMrsClass" : "org.openmrs.Privilege",
      "enabled" : true,
      "preferredClient" : null
    }, {
      "classTitle" : "AuditMessage",
      "category" : "audit_message",
      "openMrsClass" : "org.openmrs.module.sync2.api.model.audit.AuditMessage",
      "enabled" : true,
      "preferredClient" : null
    } ]
  },
  "whitelist" : {
    "enabled" : false,
    "instanceIds" : [ ]
  }
}
```

