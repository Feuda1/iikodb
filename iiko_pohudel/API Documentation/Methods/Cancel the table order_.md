[](#tag/Orders/paths/~1api~11~1order~1cancel/post)Cancel the table order.
-------------------------------------------------------------------------

> Allowed from version `9.0.5`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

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

removalTypeId

string <uuid> Nullable

Removal type (used during deletion of printed order items).

removalComment

string \[ 0 .. 255 \] characters Nullable

Comment to the charge-off.

userIdForWriteoff

string <uuid> Nullable

User for writeoff (used during deletion of printed order items).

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

post/api/1/order/cancel

https://api-ru.iiko.services/api/1/order/cancel

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5",      *   "removalTypeId": "2dc86194-d279-4846-905a-011e7a3ccf84",      *   "removalComment": "string",      *   "userIdForWriteoff": "a6034758-9dec-455e-9b47-12cb676b45d8"       }`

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
