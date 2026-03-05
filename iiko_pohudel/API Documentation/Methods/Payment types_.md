[](#tag/Dictionaries/paths/~1api~11~1payment_types/post)Payment types.
----------------------------------------------------------------------

> Restriction group: `Data: dictionaries`.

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

organizationIds

required

Array of strings <uuid>

Organizations IDs which payment types have to be returned.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

paymentTypes

required

Array of objects ( )

List of payment types and terminal groups where they are available.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/payment\_types

https://api-ru.iiko.services/api/1/payment\_types

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "paymentTypes":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "code": "string",                      *   "name": "string",                      *   "comment": "string",                      *   "combinable": true,                      *   "externalRevision": 0,                      *   "applicableMarketingCampaigns":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "isDeleted": true,                      *   "printCheque": true,                      *   "paymentProcessingType": "External",                      *   "paymentTypeKind": "Unknown",                      *   "terminalGroups":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                                      *   "name": "string",                                      *   "address": "string",                                      *   "timeZone": "string",                                      *   "externalData":                                          [                                          *   {                                                  *   "key": "string",                                                      *   "value": "string"                                                                               }                                                                   ],                                      *   "posVersion": "string"                                                       }                                           ]                               }                   ]       }`
