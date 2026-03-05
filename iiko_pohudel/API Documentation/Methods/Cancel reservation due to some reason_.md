[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1cancel/post)Cancel reservation due to some reason.
----------------------------------------------------------------------------------------------------

Available only for reserves with status 'New'.

> Allowed from version `8.2.6`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Order status: changing`.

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

Organization ID of the reserve.

Can be obtained by `/api/1/organizations` operation.

reserveId

required

string <uuid>

Reserve ID to cancel.

cancelReason

required

string

Enum: "ClientNotAppeared" "ClientRefused" "Other"

Reason to cancel planned event.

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

post/api/1/reserve/cancel

https://api-ru.iiko.services/api/1/reserve/cancel

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "reserveId": "94045588-99d8-432a-bfb0-b4c7ebdf8d30",      *   "cancelReason": "ClientNotAppeared"       }`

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
