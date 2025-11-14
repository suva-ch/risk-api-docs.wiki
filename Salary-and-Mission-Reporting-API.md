## Preface

This page serves as an essential overview of the Salary and Mission Reporting API. It focuses on the core concepts required for successful integration and provides a high-level understanding of the system's domain logic.

**We encourage you reading the following chapters carefully.**

These sections detail the most important business logic that defines the API’s behavior. Understanding these concepts will support your development and ensure correct implementation. Further details can be found in the complete API specification, which is available at the [end of this page](https://github.com/suva-ch/risk-api-docs/wiki/Salary-and-Mission-Reporting-API#api-specification---documents-and-definitions), provided in German, English, and French.

Should you require further clarification regarding these concepts, please reach out to your contact person at Suva.

## Important Links
* [OpenAPI contract](https://github.com/suva-ch/risk-api/blob/main/lohnmeldung-api.yaml)
* [Swagger UI](https://suva-ch.github.io/risk-api-docs/ui/lohnmeldung-api.html)
* [Stability of the Interfaces](https://github.com/suva-ch/risk-api-docs/wiki/Tariff-classification-API#stability-of-the-interfaces) _- identical to the Tariff classification API_
* [Confidentiality and Integrity](https://github.com/suva-ch/risk-api-docs/wiki/Tariff-classification-API#confidentiality-and-integrity) _- identical to the Tariff classification API_

## Overview Data Model
The following data model shows the data objects that are reported to Suva by the temporary work agency. 
* It is an overview, details are deliberately omitted. 
* The relationships and cardinalities are represented in [Martin notation](https://de.wikipedia.org/wiki/Martin-Notation). 
* The API model was built based on the ELM 5.4 specification. See [ELM Standard](https://www.swissdec.ch/elm) for further details.
* The DTO names are in English and therefore correspond to the designations of the ELM specification.

![data model API](https://github.com/user-attachments/assets/92e1dd23-b9f0-45a4-b454-2db5f8861d45)

## Tariffing Context
* The **occupation code** (German term: individueller Berufscode) is used by the temporary work agency to assign the insurance solutions to its staff, as well as to manage missions and claims. These occupations are defined in a granular manner according to the Swiss Standard Classification of Occupation CH-ISCO-19. It is a 10-digit code defined by Suva. This sixth level of CH-ISCO-19 is only available in the [Tariff classification API](https://github.com/suva-ch/risk-api-docs/wiki/Tariff-classification-API), not in _this_ Salary and Mission Reporting API. In the Salary and Mission Reporting API, only the description of the occupation code is reported as string (not as code). This description is defined by the temporary work agency (_occupationDescription_) or the respective mission contract (_contractualJobTitle_). 
> * technical name:  _occupationDescription_ (as well as _occupationCode_ in the Tariff classification API)
> * example: allrounder, building construction

* The **ISCO occupation type** (German term: ISCO-Berufsart) is the fifth level according to CH-ISCO-19 and comprises about 670 different occupations. Each ISCO occupation type is assigned by Suva to one of the eight company parts and thus receives a specific premium rate. 
> * technical name: _iscoOccupationType_
> * example: 93130

* The **company part** (German term: Betriebsteil BT) represents a specific premium rate for occupational and non-occupational accident insurance (in German: BUV / NBUV). These premium rates are individual per temporary work agency and depend on the bonus-malus / experience classification rating system. 
> * technical name: _companyPartCode_
> * example: G

![tariff context](https://github.com/user-attachments/assets/cb05b0ca-ec89-4f8c-a0a5-c1e99df6ddc4)

## Message Paradigm
The core principle of our data exchange is **full cumulative reporting**. Periodic declarations throughout the year (typically monthly) must always declare the accumulated data for the entire year to date.

**key mechanism**
* initial report (e.g., January): Declares Salary and Mission data for January.
* subsequent reports (e.g., February): Declares Salary and Mission data for January and February combined.
* continuous replacement: Every declaration in subsequent months must contain all previous months' cases in their entirety.

**handling corrections**

This cumulative approach simplifies correction handling: Corrections made to previous months' payroll runs (e.g., a change in January's data detected in March) are automatically included and transmitted with the current month's full cumulative report. Suva processes these corrections by replacing the entire dataset for the period, ensuring all updates are captured simultaneously.

**year-end corrections**

Once the **_annual definitive_** SalaryDeclaration is accepted, any further necessary changes must be submitted via message type **_annual replacement_**. This must also be a complete, full-year declaration, including all corrections.

![message paradigm](https://github.com/user-attachments/assets/d2ba586c-95c7-4158-b5cf-0294f7123965)


## State Diagram: Declaration Workflow
The following state diagram illustrates the lifecycle of the SalaryDeclaration, tracing the process from initial creation through submission and final acceptance by Suva.

The report transitions through the following major statuses (see diagram below):

* **open:** In this initial state, the temporary work agency can create, modify, or delete any number of Data Transfer Objects (DTOs) related to the declaration.
* **transmitted:** The temporary work agency sets this status to indicate to Suva that the SalaryDeclaration is complete and ready for review and validation.
* **processing:** The declaration is currently being processed and validated by Suva's system. For full details, please refer to the complete API specification.
* **accepted:** Suva has reviewed the SalaryDeclaration and formally accepted it. The report is free of errors (it may contain warnings).
* **refused:** Suva has reviewed and rejected the SalaryDeclaration due to underlying errors. 

![state diagram](https://github.com/user-attachments/assets/2e96a4a9-810b-4c92-a2b5-6dbda3fbd4d3)

The statuses for completion are described in the complete API specification.

## Acceptance and Rejection of Reports
When a SalaryDeclaration is set to transmitted, it immediately undergoes mandatory technical and domain validation. Large reports that require asynchronous processing will transition to the processing state.

Validation determines the final status:
* refused: If one or more errors are detected, the declaration is refused. The full validation result, including details on affected cases, is returned  to the temporary work agency in the Messages DTO.
* accepted: If no errors are present (warnings are permitted), Suva formally accepts the declaration. Warnings are returned and shall be addressed in the next regular reporting.

## Correction Workflow
Rejected cases must be corrected in the agency's ERP system. The corrected SalaryDeclaration can be resubmitted via two distinct options:

**1) New Declaration:**
* An entirely new, complete SalaryDeclaration is generated and transmitted.
* The system at Suva handles the archiving/deletion of the previous refused declaration (if necessary).

**2) Patching/Update (Reopen):**
* The existing SalaryDeclaration is reverted to open using the reopen operation.
* The specific cases (e.g., an individual employee record) are corrected and updated within the existing declaration.
* The declaration is set back to transmitted.

Regardless of the chosen method, the corrected declaration returns to the transmitted status for a full re-validation cycle.

## API Specification - documents and definitions
The following documents are provided in German, English, and French. The German version is the original document, and the translations were performed with machine assistance. In case of doubt, the German version's definition shall prevail.

### Main Document
* German: [Spezifikation_Lohn-_und_Einsatzmeldung_API_v1.3.pdf](https://github.com/user-attachments/files/23529056/Spezifikation_Lohn-_und_Einsatzmeldung_API_v1.3.pdf)
* English: [Specification_Salary_and_Mission_Reporting_API_v1.3.pdf](https://github.com/user-attachments/files/23529062/Specification_Salary_and_Mission_Reporting_API_v1.3.pdf)
* French: [Spécification_de_la_déclaration_des_salaires_et_des_engagements_API_v1.3.pdf](https://github.com/user-attachments/files/23529071/Specification_de_la_declaration_des_salaires_et_des_engagements_API_v1.3.pdf)

### List of Validations
* German: [LEM-API_Eingangsprüfungen_v1.3.pdf](https://github.com/user-attachments/files/23530206/LEM-API_Eingangsprufungen_v1.3.pdf)
* English: [LEM-API_List_of_Validations_v1.3.pdf](https://github.com/user-attachments/files/23530213/LEM-API_List_of_Validations_v1.3.pdf)
* French: [LEM-API_Liste_des_validations_v1.3.pdf](https://github.com/user-attachments/files/23530223/LEM-API_Liste_des_validations_v1.3.pdf)

### Maximum Salary Applicability and Distribution
These Excel calculation files support the topic of maximum UVG salary determination, as detailed in Chapter 4 of the main specification.
* German: [Höchstlohn_Anwendbarkeit_v1.3.xlsx](https://github.com/user-attachments/files/23528737/Hochstlohn_Anwendbarkeit_v1.3.xlsx) & [Höchstlohn_Verteilung_Beispiele_v1.3.xlsx](https://github.com/user-attachments/files/23528740/Hochstlohn_Verteilung_Beispiele_v1.3.xlsx)
* English: [Maximum_Salary_Applicability_v1.3.xlsx](https://github.com/user-attachments/files/23528769/Maximum_Salary_Applicability_v1.3.xlsx) & 
[Maximum_Salary_Distribution_Examples_v1.3.xlsx](https://github.com/user-attachments/files/23528772/Maximum_Salary_Distribution_Examples_v1.3.xlsx)
* French: [Salaire_maximal_applicabilité_v1.3.xlsx](https://github.com/user-attachments/files/23528788/Salaire_maximal_applicabilite_v1.3.xlsx) & 
[Salaire_maximum_exemples_de_répartition_v1.3.xlsx](https://github.com/user-attachments/files/23528791/Salaire_maximum_exemples_de_repartition_v1.3.xlsx)