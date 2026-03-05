[](#tag/Notifications/paths/~1api~11~1notifications~1send/post)Send notification to external systems.
-----------------------------------------------------------------------------------------------------

> Restriction group: `Notifications`.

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

orderSource

required

string

Order source.

orderId

required

string <uuid>

Order ID.

additionalInfo

required

string

Additional info about the problem.

messageType

required

string

order\_attention

order\_attention

organizationId

required

string <uuid>

Organization UOC Id.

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

post/api/1/notifications/send

https://api-ru.iiko.services/api/1/notifications/send

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "orderSource": "string",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5",      *   "additionalInfo": "string",      *   "messageType": "order_attention",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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
