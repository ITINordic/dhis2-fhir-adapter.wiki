# Overview
The following description contains the setup to export DHIS 2 Tracked Entity Instances to FHIR Patients on a FHIR Server (in this example a HAPI FHIR JPA Server is used). 

# Setup of DHIS2 FHIR Adapter
Export must have been enabled in the configuration file of the DHIS2 FHIR Adapter. The snippet below contains the relevant settings. Please note, the system authentication user for DHIS 2 must not be `admin`. A specific user must be created for the Adapter with appropriate permissions. In the example below DHIS 2 user named `fhir` is used.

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
  # Specifies if the automatic export of DHIS2 resources to FHIR resources is enabled.
  # Since the data is polled from DHIS2 currently the polling should not be done too
  # often to save resources on DHIS2.
  export-enabled: true
  # Specifies if the FHIR interfaces should be enabled.
  fhir-rest-interfaces:
    # Specifies if DSTU3 FHIR interfaces should be enabled.
    dstu3-enabled: false
    # Specifies if R4 FHIR interfaces should be enabled.
    r4-enabled: false
```

In order to enable just the export of DHIS 2 Tracked Entity Instances, the following adjustment should be made. The resource type  `PROGRAM_STAGE_EVENT` should be commented out. The resource type `ORGANIZATION_UNIT` may be commented out if DHIS 2 Organisation Units should not be synchronized by default. If the configuration of the Adapter requires that FHIR Patients reference FHIR Organizations, the Adapter will create those missing FHIR Organisations according to the defined rules automatically. Missing FHIR Organizations slow down the export of DHIS 2 Tracked Entity Instances.

```yaml
dhis2.fhir-adapter:
  sync:
    processor:
      enabled: true
      request-rate-millis: 60000
      # DHIS 2 resource types that will be synchronized.
      resource-types:
      # - ORGANIZATION_UNIT
      - TRACKED_ENTITY
      # - PROGRAM_STAGE_EVENT
```

The initial setup of the Adapter can be used to configure the DHIS 2 Tracked Entity Type.

## Register Identifier Systems
### Register Organization Identifier System
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/systems/c4e9ac6a-cc8f-4c73-aab6-0fa6775c0ca3 -d '{
  "name": "Sierra Leone Organization ID",
  "code": "SL_ORGANIZATION_ID",
  "systemUri": "http://example.sl/organizations",
  "fhirDisplayName": "Sierra Leone Organization ID"
}'
```

### Register Patient Identifier System
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/systems/ff842c76-a529-4563-972d-216b887a3573 -d '{
  "name": "Sierra Leone Patient ID",
  "code": "SL_PATIENT_ID",
  "systemUri": "http://example.sl/patients",
  "fhirDisplayName": "Sierra Leone Patient ID"
}'
```

## FHIR Client for FHIR Server
### Create FHIR Client
The FHIR Endpoint contains no authorization header for the FHIR Server. This can be configured as needed. The adapter endpoint contains the authorization header that must be sent when polling for the created and updated FHIR resources. This must be set, but is not used for export only use cases.

The encoding of username and password to a basic authorization header can be done for example on the following web site (no security critical data should be entered there): https://www.blitter.se/utils/basic-authentication-header-generator/

For the connection to DHIS 2 a specific user that is only user by the Adapter must be created.

```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClients/73cd99c5-0ca8-42ad-a53b-1891fccce08f -d '{
  "name": "FHIR Server",
  "code": "FHIR_SERVER",
  "description": "HAPI FHIR JPA Server.",
  "fhirVersion": "DSTU3",
  "expEnabled": true,
  "dhisEndpoint": {
    "authenticationMethod": "BASIC",
    "username": "fhir",
    "password": "Fhir_123"
  },
  "fhirEndpoint": {
    "baseUrl": "http://localhost:8082/hapi-fhir-jpaserver-example/baseDstu3",
    "useRemote": true
  },
  "adapterEndpoint": {
    "baseUrl": "http://localhost:8081",
    "authorizationHeader": "Bearer jhsj832jDShf8ehShdu7ejhDhsilwmdsgs",
    "subscriptionType": "REST_HOOK"
  }
}'
```

### Create FHIR Client Resources
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources/5af512d5-df99-4f0c-b938-d5810931470b -d '{
  "fhirResourceType": "ORGANIZATION",
  "fhirClient": "http://localhost:8081/api/fhirClients/73cd99c5-0ca8-42ad-a53b-1891fccce08f",
  "exportOnly": true
}'
```

```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientResources/667bfa41-867c-4796-86b6-eb9f9ed4dc94 -d '{
  "fhirResourceType": "PATIENT",
  "fhirClient": "http://localhost:8081/api/fhirClients/73cd99c5-0ca8-42ad-a53b-1891fccce08f",
  "exportOnly": true
}'
```

### Create FHIR Client Systems
```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientSystems -d '{
  "fhirResourceType": "ORGANIZATION",
  "fhirClient": "http://localhost:8081/api/fhirClients/73cd99c5-0ca8-42ad-a53b-1891fccce08f",
  "system": "http://localhost:8081/api/systems/c4e9ac6a-cc8f-4c73-aab6-0fa6775c0ca3"
}'
```

```bash
curl -XPOST -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/fhirClientSystems -d '{
  "fhirResourceType": "PATIENT",
  "fhirClient": "http://localhost:8081/api/fhirClients/73cd99c5-0ca8-42ad-a53b-1891fccce08f",
  "system": "http://localhost:8081/api/systems/ff842c76-a529-4563-972d-216b887a3573"
}'
```

## Enable FHIR Update and FHIR Delete for FHIR Organisations and Patients
```bash
curl -XPATCH -i -u admin:district -H 'Content-Type: application/merge-patch+json' http://localhost:8081/api/rules/d0e1472a-05e6-47c9-b36b-ff1f06fec352 -d '{
  "fhirUpdateEnabled": true,
  "fhirDeleteEnabled": true
}'
```

```bash
curl -XPATCH -i -u admin:district -H 'Content-Type: application/merge-patch+json' http://localhost:8081/api/rules/5f9ebdc9-852e-4c83-87ca-795946aabc35 -d '{
  "fhirUpdateEnabled": true,
  "fhirDeleteEnabled": true
}'
```

```bash
curl -XPATCH -i -u admin:district -H 'Content-Type: application/merge-patch+json' http://localhost:8081/api/trackedEntities/4203754d-2177-4a44-86aa-2de31ee4c8ee -d '{
  "fhirUpdateEnabled": true
}'
```

# Setup of HAPI FHIR JPA Server
The FHIR Server must use the FHIR version as specified when creating the FHIR client of the Adapter.

# Enable Export of all existing DHIS 2 Tracked Entity Instances
Resetting the last updated timestamp for the synchronization from DHIS 2 cannot be done by invoking a REST service. In order to do this, connect to the DHIS 2 FHIR Adapter database:

```bash
sudo -u postgres psql dhis2-fhir
```

Afterwards issue the following SQL command:

```sql
UPDATE fhir_dhis_sync_group_update SET last_updated='2000-01-01 00:00:00' WHERE id='22204dd4-05d9-4cdd-96a8-ed742087d469';
```

This triggers the full synchronization of the DHIS 2 Tracked Entity Instances to the FHIR Server.
