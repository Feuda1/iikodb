[](#tag/Deprecated/paths/~1api~11~1deliveries~1update_order_payments/post)Update order payment details. Deprecated
------------------------------------------------------------------------------------------------------------------

> Deprecated, use `api/1/deliveries/change_payments` method instead.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Deprecated`.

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

organizationId

required

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

orderId

required

string <uuid>

Order ID.

paymentItems

Array of objects ( )

Payment details.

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

post/api/1/deliveries/update\_order\_payments

https://api-ru.iiko.services/api/1/deliveries/update\_order\_payments

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5",      *   "paymentItems":          [          *   {                  *   "sum": 0,                      *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                      *   "isProcessedExternally": true                               }                   ]       }`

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
