# Overview
The Adapter has some LOINC® codes included in its standard configuration. Because of the license restrictions of SNOMED CT codes, these codes are not included in the standard configuration. This guide shows how to add a SNOMED CT code for body weight, which has a LOINC code of `29463-7` and a SNOMED CT code of `27113001`.

# Add Code
The system for SNOMED CT is included in the standard configuration of the Adapter and does not need to be added. Also the system independent code is included in the standard configuration of the Adapter.

```bash
curl -XPUT -u admin:district -H "Content-Type: application/json" http://localhost:8081/api/systemCodes/0389a2de-3421-4163-aa65-3ddb91707b58 -d '{                
  "system": "http://localhost:8081/api/systems/20f6d869-a767-461e-8c68-aa46a76ec5c4",
  "code": "http://localhost:8081/api/codes/26bb2fe1-8c80-4f01-bfa2-ccca24ffabf7",
  "systemCode": "27113001",
  "displayName": "Body Weight",
  "enabled": true
}'
```

# Verification
The example with the [Tracker Program](https://github.com/dhis2/dhis2-fhir-adapter/wiki/Tracker-Program-with-Vital-Sign-(1.1)) can be used to verify the code. Instead of using the LOINC code, the SNOMED CT code can be used for the body weight after adding the definition above.

```bash
curl -i -u admin:district -XPOST -H 'Content-Type: application/fhir+json' http://localhost:8081/fhir/dstu3/Observation -d '{
  "resourceType": "Observation",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://hl7.org/fhir/observation-category",
          "code": "vital-signs",
          "display": "Vital Signs"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "27113001",
        "display": "Weight"
      }
    ]
  },
  "subject": {
    "reference": "Patient/te-zfYZ21jxHma-5f9ebdc9852e4c8387ca795946aabc35"
  },
  "effectiveDateTime": "2019-02-17",
  "valueQuantity": {
    "value": 3.010,
    "unit": "kg",
    "system": "http://unitsofmeasure.org",
    "code": "kg"
  }
}'
```
