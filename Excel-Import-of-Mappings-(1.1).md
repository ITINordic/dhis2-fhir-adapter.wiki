The Adapter provides a **preliminary** tool for importing mappings from an Excel Workbook. Please note, this tool has only limited support to configure mappings. All advanced mappings must be done by using the [REST API for Administration and Mapping](https://github.com/dhis2/dhis2-fhir-adapter/wiki/REST-API-for-Administration-and-Mapping-(1.1)). This kind of import may be replaced by a UI and may not be supported in upcoming versions.

The import can be accessed on `http://localhost:8081/app/metadata-sheet`. A user that can modify codes and mappings must be used to authenticate.

An example Excel Workbook for the Immunization Tracker Program is available [IMMUNISATION - FHIR Adapter Tracker Program Mapping](https://drive.google.com/open?id=1bGmnyd9r18W9o8YmGdn14DVe0ElVWEiRtQhs3yItGP4).