[](#tag/Deliveries:-Create-and-update/paths/~1api~11~1deliveries~1change_service_type/post)Change order's delivery type.
------------------------------------------------------------------------------------------------------------------------

> Allowed from version `7.5.4`.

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

deliveryPoint

required

object

Address of delivery.

newServiceType

required

string

DeliveryByCourier

DeliveryByCourier

DeliveryByClient

organizationId

required

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

orderId

required

string <uuid>

Order ID.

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

post/api/1/deliveries/change\_service\_type

https://api-ru.iiko.services/api/1/deliveries/change\_service\_type

### Request samples

*   Payload

Content type

application/json

Example

DeliveryByCourier

DeliveryByCourier

DeliveryByClient

Copy

Expand all Collapse all

`  {  *   "deliveryPoint":          {          *   "coordinates":                  {                  *   "latitude": 0,                      *   "longitude": 0                               },              *   "address":                  {                  *   "type": "string"                               },              *   "externalCartographyId": "string",              *   "comment": "string"                   },      *   "newServiceType": "DeliveryByCourier",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5"       }`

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
