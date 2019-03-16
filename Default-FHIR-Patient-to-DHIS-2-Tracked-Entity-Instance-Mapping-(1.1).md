The adapter has two pre-configured rules for the transformation of FHIR resource Patient and FHIR resource RelatedPerson that perform the transformation of the included data to the DHIS 2 tracked entity type Person. The FHIR resource RelatedPerson (has no ID and exists just within the FHIR resource Patient) may be a contained resource of the FHIR resource Patient.

The two rules have the following unique names:

| Transformation | Rule Name |
|----------------|-----------|
| FHIR Patient transformation | FHIR Patient to Person |
| FHIR RelatedPerson transformation | FHIR Related Person to Person |

The rule configuration for the transformation of FHIR Patient can be retrieved by executing the following command:

```bash
curl -i -u admin:district 'http://localhost:8081/api/rules?name=FHIR+Patient+to+Person'
```

The rule references the transformation import (from FHIR to DHIS 2) and transformation export (DHIS 2 to FHIR) script. If the transformations must be adjusted, the executable script and its override arguments can be updated.
