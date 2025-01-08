## Warning: This document is machine translated and preliminary

[OpenAPI contract](https://github.com/suva-ch/risk-api/blob/main/berufscode-api.yaml)

[Swagger UI](https://suva-ch.github.io/risk-api-docs/ui/berufscode-api.html)

## Scope

This document describes the interfaces offered by Suva to an ERP system for maintaining customer-specific occupation codes

## Design Goals

- The interface should be as simple as possible to integrate into any ERP system
- All communication originates from the ERP system (no connection establishment from Suva to the ERP system)
- Confidentiality and integrity are ensured
- The interfaces must allow coexistence with manual management in the Suva customer portal
- Interfaces must be stable in the long term - i.e. the interfaces are versioned on the Suva side

## Business Data Model

The following diagram in [Martin notation](https://en.wikipedia.org/wiki/Martin_notation) shows the business objects. For simplification, the time dimension was omitted in the representation

![model](https://github.com/suva-ch/risk-api-docs/assets/162690293/738f98d2-e3a7-4af2-bda8-dc9f0a99add9)

## Object Definitions

| Name                   | Description                                                                                                 | Business Example (illustrative)                             | Key                       | Type    | Remark                                                                                                                                                                                                                             |
|------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|---------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ISCO Occupations       | 5-digit occupations from the Swiss occupational nomenclature                                                | 73113 (for micromechanic)                                    | ISCO_Occupations          | integer | The objects are managed by the FSO, certain occupations are not assigned by Suva (e.g. "chief")                                                                                                                                    |
| Standard Occupation Code | Industry-standard designation of an activity (level 6-digit occupation code from Swiss occupational nomenclature; entries can be supplemented by Suva) and its assignment to the ISCO occupation | "Watchmaker Industry" belongs to ISCO occupation 73113      | Standard_Occupation_Code  | uuid    | The object contains the designations in several languages and gender forms                                                                                                                                                          |
| Occupation Code Usage  | Data record that maps the status for the use of an occupation code text per customer                         | "Employee watch production" is in use at customer XXX and was assigned to ISCO occupation 73113 | Occupation_Code_Usage     | uuid    | The object contains all texts like "Standard Occupation Code". If there are changes to a linked standard occupation code, the texts are not automatically adjusted. Example: Standard occupation code "Stewardess" is changed to "Flight attendant" |
| Event                  |                                                                                                             |                                                             | Event_ID                  | uuid    |                                                                                                                                                                                                                                    |

## Attribute (Group) Descriptions

This table describes individual or related attributes of a group

| Name                   | Description                                                                                                 | Type                  | Example                              |
|------------------------|-------------------------------------------------------------------------------------------------------------|-----------------------|--------------------------------------|
| Occupation Code Texts  | Texts in the languages de,fr,it,en each in the masculine/feminine/gender-neutral spelling                    | strings with maximum 255 characters | "Micromechanic"                     |
| Premium Year           | The year under consideration: minimum = calendar year-1 maximum calendar year + 1 i.e. in 2024 : 2023, 2024, 2025 | Integer               | 2025                                 |
| OU_Letter              | Identification of the operating unit. An operating unit groups employees within the insured company with identical risk | exactly 1 character   | L                                    |
| UKT                    | Fine-grained risk class see also [here](https://www.suva.ch/en-ch/download/document/premium-tariff-of-suva-2024/2024--2925-24.D) | String                | 70CAL                                |
| OU Designation         | Designation of the operating unit, can be multilingual if necessary                                         | String                | Temporary employment professional sports |
| Premium Rates          | Gross premium rate for BUV and NBUV respectively                                                             | Two decimal numbers with 4 decimal places | 4.2165                                |
| OCCUPATION_CODE_NRx    | Customer-specific key for identifying the occupation code - not used on Suva side                           | String with maximum 40 characters | 999                                  |
| Status_Occupation_Code_Usage | Maps the status of a submitted occupation code: submitted → recorded by the customer and sent to Suva assigned → if standard occupation code this is set automatically, otherwise only after assignment on Suva side cancelled → in status submitted the process was cancelled (manually on Suva side or via function "Deactivate Activated Occupation Code") | Enumeration type - values see left | assigned                             |
| Leading_Language       | When submitting, a leading language can be specified. The language signals in which language the multilingual texts are certainly technically correct. Example: leading language: de Occupation_Code_DE_M=Zuegelmann Occupation_Code_FR_M=Zuegelmann => for the technical assessment on the Suva side, the designations in "Occupation_Code_DE_X" are relevant, the contents in other languages are informative and if not set, are provided by Suva | String with maximum 2 characters, allowed: de,fr,it,en | de                                   |

## Function Catalog

The following table describes the individual interface operations. They are the basis for a technical interface modeling in the form of an OpenAPI contract at a later point in time.

| Function                            | Business Purpose                                                                                                      | Input                                             | Output                                                                                                    | Idempotency | Error Situations | Remark |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------|------------------|--------|
| Query Standard Occupation Codes     | Provides all industry-standard occupation codes (texts) provided by Suva with the assignment to the ISCO occupations  | nothing                                           | List of: - Standard_Occupation_Code - ISCO_Occupation - Occupation Code Texts The list has no defined order | read-only   | none             | The response of the interface is not personalized, i.e. the same for all customers |
| Query ISCO Occupations and Assigned Risk Classes | The interface provides all ISCO occupations supported on the Suva side                                                | Premium Year                                      | List of: - ISCO_Occupation - OU_Letter (standard letter, may potentially differ for the specific company in the future) - UKT The list is sorted in ascending order by ISCO_Occupation | read-only   | - Premium Year < 2024 or Premium Year > Calendar Year (potentially no data available yet) | The response of the interface is not personalized, i.e. the same for all customers. Changes to the assignment between ISCO_Occupation and UKT do not occur during the year. The assignment to the premium rates must be made via the UKT (see following interface) |
| Query OU Situation                  | The interface provides for all operating units (possibly also operating units that do not perform temporary employment activities) | Premium Year                                      | List of: - OU_Letter - List of: - Date Range (within Premium Year) - UKT - OU Designation - Premium Rates (can be null) - List of: ISCO_Occupation (sorted in ascending order) The list is sorted in ascending order by OU_Letter. Within an OU_Letter the date ranges are | read-only   | - as above       | The interface provides information for all operating units known in that year. The lifetime of the operating units is potentially not given over the entire year (e.g. in case of mid-year company acquisitions) or there may be changes to the premium rate within a year. In the case that a future premium rate is not yet determined, "null" is sent. |
| Query Current Occupation Code List  | Provides all occupation code texts (individual and standard)                                                           | nothing                                           | List of: - Occupation_Code_Usage - OCCUPATION_CODE_NR1 + OCCUPATION_CODE_NR2 - ISCO_Occupation (can also be "null" if not yet assigned) - Standard_Occupation_Code (if set, original standard occupation code) - Active Yes/No - Status_Occupation_Code_Usage The list has no defined order | read-only   |                  |        |
| Activate Standard Occupation Code   | Customer can activate an occupation code from the standard occupation code list for themselves without manual interaction on the Suva side | - Standard_Occupation_Code - OCCUPATION_CODE_NR1 + OCCUPATION_CODE_NR2 | Occupation_Code_Usage | if an entry already exists on the Suva side for the combination OCCUPATION_CODE_NR1 + OCCUPATION_CODE_NR2, this is activated with the passed Standard_Occupation_Code and its Occupation_Code_Usage is returned as response | - unknown Standard_Occupation_Code |        |
| Submit Individual Occupation Code   | Customer wants to submit an individual occupation code text (e.g. "Production Employee")                               | - OCCUPATION_CODE_NR1 + OCCUPATION_CODE_NR2 - Leading_Language - Occupation Code Texts | - Occupation_Code_Usage => ID under which the occupation code will be provided in the future under "Query Current Occupation Code List" - Event_ID => ID of the future event via which the status will be reported | if an entry already exists for all input attributes, the operation behaves idempotently. If an entry with different data exists for the combination of OCCUPATION_CODE_NR1 + OCCUPATION_CODE_NR2, this leads to an error. |        |
| Retrieve Open Events                | Query of all unacknowledged events (see paragraph below)                                                               | nothing                                           | List of: - Event_ID - Event Date (Timestamp) - Details depending on the event type - ... The list is sorted by event date, i.e. the oldest event comes first | read-only   |                  |        |

# Events

The interface "Retrieve Open Events" provides the following event types

| Event Type | Description | Attributes |
| --- | --- | --- |
| Result "Submit Individual Occupation Code" | The process on the Suva side for submitting an individual occupation code is completed | Occupation\_Code\_Usage(all details via the interface "Current Occupation Code List") |
| Change ISCO Occupation to Risk | An ISCO\_Occupation active for the customer was assigned to a new risk (UKT) on the Suva side. Activities with the changed risk potentially receive different premium rates. | * Premium Year<br>* ISCO\_Occupation<br>(all details via the interface "Query ISCO Occupation and Assigned Risk Classes") |
| New Premium Rates | New premium rates have been decreed by Suva for an operating unit. Note: In rare cases, there may also be changes during the year and/or retroactive changes (e.g. due to a retroactive takeover, the premium rate changes retroactively to 01.10.Calendar Year-1 to XYZ). | * Premium Year<br>* OU\_Letter<br>(all details via the interface "Query OU Situation") |

## Note on polling

* The interface is deliberately designed so that the caller has to "poll" - this does not create any additional requirements on the ERP system that it must be accessible via the Internet.
* The caller should not make a call more frequently than 1x / hour on its own (automatic job in the ERP); if possible, automatic calls not on the full hour; manual calls are possible more frequently.
* The "Retrieve Open Events" interface may contain a [Retry-After header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After) in the response. If possible with reasonable effort on the ERP side - the Retry-After information should be considered for the subsequent automatic call.
* On the Suva side there are precautions against excessive interface calls: calls from the ERP system must expect to fall under this. If an HTTP request does not deliver a response within 60 seconds, there is a technical error.

## Stability of the Interfaces

* The rules of <https://semver.org/> apply.
* The initial version of Suva will be "1".
* It is permissible on the Suva side without version change:
  - Provision of new operations
  - Provision of additional attributes in responses
  - Acceptance of additional optional attributes in requests
* All other changes lead to a breaking change and a new major version.
* The organizational process for communicating changes on the Suva side is not yet defined.

## Confidentiality and Integrity

* The ERP system must authenticate itself to the Suva interface endpoint with an API key. This API key is issued specifically for the insured temporary employment company and must be treated confidentially.
* The exact process for issuing/managing the API keys on the Suva side is not yet defined, potentially these will be managed via the mySuva customer portal in a self-service manner. For access to the customer portal, if not already done, a verification (letter with activation code) is necessary.
* All communication originates from the ERP system, communication is always via https, the ERP system must ensure that the certificates offered by the Suva side are valid.

## Partial Implementation

* The customer has the option to view the status of the occupation code management within the Suva customer portal.
* Open events are notified by e-mail, are visible in an activity management and can be manually confirmed.
* The ERP system is free to connect only a part of the offered functions (e.g. waiver of "submit individual occupation code").
``` &#8203;:citation[oaicite:0]{index=0}&#8203;
