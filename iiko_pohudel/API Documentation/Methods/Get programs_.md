[](#tag/Discounts-and-promotions/paths/~1api~11~1loyalty~1iiko~1program/post)Get programs.
------------------------------------------------------------------------------------------

Get all loyalty programs for organization.

> Restriction group: `Loyalty: dictionaries`.

##### header Parameters

Authorization

required

string

Example: Bearer nRzIn0dJu1LpbGMbVfnCFDjKM4iwPhDV8tMlh7X5eWBR64iw

Authorization token.

Timeout

integer

Default: 15

Example: 10

Timeout in seconds.

##### Request Body schema: application/json

withoutMarketingCampaigns

boolean Nullable

Determines if marketing campaigns not required.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

Programs

Array of objects ( )

Programs.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/program

https://api-ru.iiko.services/api/1/loyalty/iiko/program

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "withoutMarketingCampaigns": true,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

### Response samples

*   200
*   400
*   401
*   408
*   500

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "Programs":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "description": "string",                      *   "serviceFrom": "2019-08-24 14:15:22.123",                      *   "serviceTo": "2019-08-24 14:15:22.123",                      *   "notifyAboutBalanceChanges": true,                      *   "programType": 0,                      *   "isActive": true,                      *   "walletId": "0ecad4a2-3549-43fb-807e-9ff033247480",                      *   "marketingCampaigns":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                                      *   "name": "string",                                      *   "description": "string",                                      *   "isActive": true,                                      *   "periodFrom": "2019-08-24 14:15:22.123",                                      *   "periodTo": "2019-08-24 14:15:22.123",                                      *   "orderActionConditionBindings":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "stopFurtherExecution": true,                                                      *   "actions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ],                                                      *   "conditions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ]                                                                               }                                                                   ],                                      *   "periodicActionConditionBindings":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "stopFurtherExecution": true,                                                      *   "actions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ],                                                      *   "conditions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ]                                                                               }                                                                   ],                                      *   "overdraftActionConditionBindings":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "stopFurtherExecution": true,                                                      *   "actions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ],                                                      *   "conditions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ]                                                                               }                                                                   ],                                      *   "guestRegistrationActionConditionBindings":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "stopFurtherExecution": true,                                                      *   "actions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ],                                                      *   "conditions":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "settings": "string",                                                                      *   "typeName": "string",                                                                      *   "checkSum": "string"                                                                                                       }                                                                                           ]                                                                               }                                                                   ]                                                       }                                           ],                      *   "appliedOrganizations":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "templateType": 0,                      *   "isExchangeRateEnabled": true,                      *   "refillType": 0                               }                   ]       }`
