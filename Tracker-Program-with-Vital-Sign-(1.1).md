# Overview
This document describes how to configure a Tracker Program with two Program Stages and how to add or adjust a mapping and transformation for data that exists in two Program Stages. The Child Program that is included in Sierra Leone demo database is used for this example. 

# Setup of the Adapter
The Adapter must be installed with Sierra Leone demo database. The initial setup of the Adapter can be done with the simple setup user interface. The configuration can be made with or without a FHIR Server (FHIR interfaces only). As Tracked Entity setup the setup for Sierra Leone database can be selected.

# Rules, Mappings and Transformations
## Setup of Tracker Program
### Automatic Enrollment into Tracker Program
The Adapter can perform an auto enrollment of a DHIS 2 Tracked Entity Instance into a Tracker Program. If an automatic enrollment is applicable, must be decided by a script. The following steps show how to create the corresponding script.

First the script and its arguments must be created. The script has three arguments. The first argument is the reference to the tracked entity attribute that contains the birth date of the person, the second is the maximum age of the enrolled person and the third argument is the unit of the maximum age.
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scripts/3ddfc83e-0655-46db-8111-0a3370970125 -d '{
  "name" : "Child Programme Creation Applicable",
  "description" : "Checks if the enrollment into child programme is applicable. The enrollment is applicable if the person is younger than a defined amount time.",
  "code" : "CHILD_PROGRAMME_CREATION_APPLICABLE",
  "scriptType" : "EVALUATE",
  "returnType" : "BOOLEAN",
  "variables" : [ "TRACKED_ENTITY_INSTANCE", "DATE_TIME" ],
}'
```

Create the first argument, which is a reference (can be by ID, CODE or NAME) of the tracked entity attribute that contains the birth date of the person.
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scriptArgs/b06c9036-006b-4043-9c6f-57dd7286098b -d '{
  "name" : "birthDateAttribute",
  "dataType" : "TRACKED_ENTITY_ATTRIBUTE_REF",
  "mandatory" : true,
  "defaultValue" : "CODE:MMD_PER_DOB",
  "description" : "The reference of the tracked entity attribute that contains the birth date of the Person.",
  "script" : "http://localhost:8081/api/scripts/3ddfc83e-0655-46db-8111-0a3370970125"
}'
```

Create the second argument, which is the maximum age of the enrolled person.
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scriptArgs/8cddd857-d510-472c-835a-d9454ffe1d39 -d '{
  "name" : "age",
  "dataType" : "INTEGER",
  "mandatory" : true,  
  "defaultValue" : "1",
  "description" : "The person must be younger than the this amount of time (in specified units).",
  "script" : "http://localhost:8081/api/scripts/3ddfc83e-0655-46db-8111-0a3370970125"
}'
```

Creates the third script argument, which is the unit of the maximum age of the enrolled person.
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scriptArgs/331db7c9-edd8-4ff5-9e77-40c391aa789e -d '{
  "name" : "ageUnit",
  "dataType" : "DATE_UNIT",
  "mandatory" : true,
  "defaultValue" : "YEARS",
  "description" : "The person must be younger than the this amount of time (in specified units).",
  "script" : "http://localhost:8081/api/scripts/3ddfc83e-0655-46db-8111-0a3370970125"
}'
```

Create the script source code for FHIR version DSTU3 and R4.
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/scriptSources/1f9dc84d-29a5-4460-9192-eb03cea156d9 -d $'{
  "sourceText" : "dateTimeUtils.isYoungerThan(dateTime, trackedEntityInstance.getValue(args[\'birthDateAttribute\']), args[\'age\'], args[\'ageUnit\'])",
  "sourceType" : "JAVASCRIPT",
  "fhirVersions" : [ "DSTU3", "R4" ]
}'
```

Create the executable script for the script above (arguments can be changed for an executable script).
```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/executableScripts/dfb7f13c-ae21-4cfb-8815-6f1416ca8388 -d '{
  "name" : "Child Programme Creation Applicable",
  "code" : "CHILD_PROGRAMME_CREATION_APPLICABLE",
  "description" : "Checks if the enrollment of a person is applicable.",
  "script" : "http://localhost:8081/api/scripts/3ddfc83e-0655-46db-8111-0a3370970125"
}'
```

### Tracker Program Initialization

```bash
```

### Tracker Program Definition

```bash
curl -XPUT -u admin:district -H 'Content-Type: application/json' http://localhost:8081/api/trackerPrograms/45e61665-754d-4861-891e-a2064fc0ae7d -d '{
  "name": "Child Programme",
  "description": null,
  "programReference": {
    "value": "Child Programme",
     "type": "NAME"
  },
  "enabled": true,
  "creationEnabled": true,
  "enrollmentDateIsIncident": true,
  "expEnabled": true,
  "fhirCreateEnabled": true,
  "fhirUpdateEnabled": true,
  "fhirDeleteEnabled": true,
  "trackedEntityFhirResourceType": "PATIENT",
  "creationApplicableScript": "http://localhost:8081/api/executableScripts/dfb7f13c-ae21-4cfb-8815-6f1416ca8388",
  "creationScript": "http://localhost:8081/api/executableScripts/6836cbd1-93ba-4ab8-a4cb-69348ad9d099",
  "trackedEntityRule": "http://localhost:8081/api/trackedEntityRules/5f9ebdc9-852e-4c83-87ca-795946aabc35"
}'
```

