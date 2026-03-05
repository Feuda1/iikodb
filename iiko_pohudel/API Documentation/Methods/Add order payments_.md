[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1add_payments/post)Add order payments.
---------------------------------------------------------------------------------------

Available only for banquets.

> Allowed from version `8.2.6`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Order payments: changing`.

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

reserveId

required

string <uuid>

Reserve ID.

organizationId

required

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

payments

required

Array of objects ( )

Order payments.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/reserve/add\_payments

https://api-ru.iiko.services/api/1/reserve/add\_payments

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "reserveId": "94045588-99d8-432a-bfb0-b4c7ebdf8d30",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "payments":          [          *   {                  *   "paymentTypeKind": "string",                      *   "sum": 0,                      *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                      *   "isProcessedExternally": true,                      *   "paymentAdditionalData":                          {                          *   "type": "string"                                           },                      *   "isFiscalizedExternally": true,                      *   "isPrepay": true                               }                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c"       }`
