In order to connect a new FHIR server, the following resources must be setup:

- one FHIR Server
- one or more FHIR Server Resource
- one or more FHIR Server System

For a detailed description of all fields, please check the REST API documentation for administration and configuration.

## Setup of Resource FHIR Server
For one physical FHIR Server exactly one resource FHIR Server must be created. The resource FHIR Server has no link to any other resource. The FHIR Server is used for reading and writing FHIR resources. In order to import data from DHIS 2, FHIR Subscriptions are used. Each time the FHIR Server has new or updated FHIR resources it notifies the DHIS 2 FHIR Adapter about these changed or updated FHIR resources.

```json
{
  "name": "HAPI FHIR JPA Server",
  "code": "SAMPLE",
  "enabled": true,
  "locked": false,
  "expEnabled": true,
  "useAdapterIdentifier": true,
  "description": "HAPI FHIR JPA Server with sample data.",
  "fhirVersion": "DSTU3",
  "toleranceMillis": 60000,
  "dhisEndpoint": {
    "authenticationMethod": "BASIC",
    "username": "fhir",
    "password": "fhir"
  },
  "fhirEndpoint": {
    "baseUrl": "http://localhost:8080/fhir-server/baseDstu3",
    "logging": false,
    "verboseLogging": false,
    "headers": [
        {
            "name": "Authorization",
            "value": "Bearer mshdj9SJd93jSjjfjfhSJdhjshd",
            "secure": true
        }
    ]
  },
  "adapterEndpoint": {
    "baseUrl": "http://localhost:8080/fhir-adapter",
    "authorizationHeader": "Bearer jhsj832jDShf8ehShdu7ejhDhsilwmdsgs",
    "subscriptionType": "REST_HOOK_WITH_JSON_PAYLOAD"
  }
}
```

The most important setting is the FHIR version that is supported by the FHIR server and that should be used for any communication with that specific FHIR server. 

For writing data to DHIS 2 that is originated from this FHIR Server and reading data from DHIS 2 that should be stored on this FHIR server a specific DHIS 2 account will be used. This account should not be used for any other purpose than synchronizing this FHIR server. Data on DHIS 2 that has been modified by this DHIS 2 user will not be synchronized to this FHIR server anymore.

In order to read and write data from and to the FHIR server, the corresponding FHIR endpoint that supports the specified FHIR version must be added. Headers can be added as needed. If the header contains a secure value (e.g. a password or an authentication token), field secure should be set to true. In this case the value will not be returned as part of the JSON payload when reading the FHIR Server resource. Skipping the value when updating the FHIR resource again does not reset the value in this case.

The adapter endpoint defines the base URL of the DHIS 2 FHIR Adapter as it is used for the registration of FHIR Subscriptions. Even if FHIR subscriptions are not used (e.g. the Adapter just writes data). A Bearer token can be defined that the FHIR Server can use as value of the Authorization header to authenticate its request on the Adapter. This Authorization header must be specified when creating the Subscription on the FHIR Server.

## Setup of Resource FHIR Server Resource
For every FHIR Resource that is read or written by the Adapter from and to the FHIR Server, an items must be created. Also when FHIR Resources are just represented as contained resources (have no FHIR Resource ID and are stored inside another FHIR Resource), an item must be created. Such resources are handled as virtual resources by the Adapter in this case.

```json
{
  "fhirResourceType": "PATIENT",
  "fhirCriteriaParameters": "_format=json",
  "description": "Subscription for all Patients.",
  "virtual": false,
  "expOnly": false,
  "fhirServer": "https://demos.dhis2.org/fhir-adapter/api/fhirServers/73cd99c5-0ca8-42ad-a53b-1891fccce08f"  
}
```

The subscriptions on the FHIR Server can be created manually. The following code snippet contains an example how to create such a subscription for FHIR Patient resources. The endpoint is the URL of the DHIS 2 FHIR Adapter plus two UUIDs. The first UUID (73cd99c5-0ca8-42ad-a53b-1891fccce08f in the example below) is the ID of the FHIR Server (created when creating the corresponding resource in the previous section) and the second UUID (667bfa41-867c-4796-86b6-eb9f9ed4dc94 in the example below) is the ID of the FHIR Server Resource (created when creating the corresponding resource above). The authorization header must be specified as defined in the previous section. This authenticates the FHIR Server on the DHIS 2 FHIR Adapter.

If your FHIR Server does not support re-deliveries in case of a failed subscription notification (DHIS 2 FHIR Adapter cannot be reached or any dependent system component is unavailable), then it is recommended not to use subscriptions with payloads. If your FHIR Server is able to handle re-deliveries, then the subscription registration below that contains the payload field should be used.

```json
curl -XPOST http://localhost:8080/fhir-server/baseDstu3/Subscription -i -H 'Content-Type: application/json' -d \
  '{
      "resourceType": "Subscription",
      "criteria": "Patient?",
      "channel": {
        "type": "rest-hook",
        "endpoint": "http://localhost:8080/fhir-adapter/73cd99c5-0ca8-42ad-a53b-1891fccce08f/667bfa41-867c-4796-86b6-eb9f9ed4dc94",
        "header": "Authorization: Bearer jhsj832jDShf8ehShdu7ejhDhsilwmdsgs"
      }, 
      "status": "requested"
  }'
```

If there are any technical issues on the FHIR Server with subscriptions that do not contain any payload, also subscriptions with payload can be added as shown below. The additional field payload must be added in this case.

```json
curl -XPOST http://localhost:8080/fhir-server/baseDstu3/Subscription -i -H 'Content-Type: application/json' -d \
  '{
      "resourceType": "Subscription",
      "criteria": "Patient?",
      "channel": {
        "type": "rest-hook",
        "endpoint": "http://localhost:8080/fhir-adapter/73cd99c5-0ca8-42ad-a53b-1891fccce08f/667bfa41-867c-4796-86b6-eb9f9ed4dc94",
        "header": "Authorization: Bearer jhsj832jDShf8ehShdu7ejhDhsilwmdsgs",
        "payload": "application/fhir+json"
      }, 
      "status": "requested"
  }'
```

## Setup of Resource FHIR Server System
For every FHIR Resource that is retrieved from the FHIR Server and that contains a unique business identifier that can be used for any kind of mapping (e.g. National Patient ID) a FHIR Server System item must be created.

```json
{
  "createdAt": "2019-01-03T17:58:17.593Z",
  "lastUpdatedBy": null,
  "lastUpdatedAt": "2019-01-03T17:58:17.593Z",
  "fhirResourceType": "PATIENT",
  "codePrefix": null,
  "system": "https://demos.dhis2.org/fhir-adapter/api/systems/ff842c76-a529-4563-972d-216b887a3573",
  "fhirServer": "https://demos.dhis2.org/fhir-adapter/api/fhirServers/73cd99c5-0ca8-42ad-a53b-1891fccce08f"
}
```

The example above references the system with the URI `http://example.sl/patients`. This is used to extract the National Patient ID from the FHIR Resource Patient. The following snippet contains such an identifier part. The National Patient ID in this case is 32218.

```json
"identifier": [
  {
    "system": "http://example.sl/patients",
    "value": "32218"
  }
],
```

If every connected FHIR Server is used in one region of a country only and the country does not use global patient identifiers every region of the country must use a distinct system URI for the Regional Patient ID.
