[](#tag/Orders/paths/~1api~11~1order~1add_customer/post)Add customer to order.
------------------------------------------------------------------------------

> Allowed from version `7.7.1`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Orders: changing`.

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

customer

required

object

Guest info.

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

post/api/1/order/add\_customer

https://api-ru.iiko.services/api/1/order/add\_customer

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5",      *   "customer":          {          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "name": "string",              *   "surname": "string",              *   "comment": "string",              *   "birthdate": "2019-08-24 14:15:22.123",              *   "email": "string",              *   "shouldReceiveOrderStatusNotifications": true,              *   "gender": "NotSpecified",              *   "phone": "string"                   }       }`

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
