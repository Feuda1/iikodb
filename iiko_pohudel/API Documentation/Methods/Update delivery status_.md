[](#tag/Deliveries:-Create-and-update/paths/~1api~11~1deliveries~1update_order_delivery_status/post)Update delivery status.
---------------------------------------------------------------------------------------------------------------------------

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

Organization ID.

Can be obtained by `/api/1/organizations` operation.

orderId

required

string <uuid>

Order ID.

deliveryStatus

required

string

Enum: "Waiting" "OnWay" "Delivered"

Delivery status. Can be only switched between these three statuses.

deliveryDate

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

The date and time when the order was received by the guest (Local for delivery terminal).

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

post/api/1/deliveries/update\_order\_delivery\_status

https://api-ru.iiko.services/api/1/deliveries/update\_order\_delivery\_status

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "orderId": "b3e1eced-f2bd-4d8c-9765-fbc9d1d222d5",      *   "deliveryStatus": "Waiting",      *   "deliveryDate": "2019-08-24 14:15:22.123"       }`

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
