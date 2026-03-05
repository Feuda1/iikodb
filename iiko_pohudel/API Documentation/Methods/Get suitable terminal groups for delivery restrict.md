[](#tag/Delivery-restrictions/paths/~1api~11~1delivery_restrictions~1allowed/post)Get suitable terminal groups for delivery restrictions.
-----------------------------------------------------------------------------------------------------------------------------------------

> Allowed from version `6.4.16`.

> Restriction group: `Orders: preparing`.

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

string <uuid> Nullable

Deprecated

Organization ID. Deprecated, use "organizationIds".

organizationIds

Array of strings <uuid>

Organization IDs.

Can be obtained by `/api/1/organizations` operation.

deliveryAddress

object Nullable

Delivery address.

orderLocation

object Nullable

Order location.

orderItems

Array of objects ( )

Order list.

isCourierDelivery

required

boolean

Type of delivery service.

deliveryDate

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Delivery date (Local for delivery terminal).

deliverySum

number <double> Nullable

Sum.

discountSum

number <double> Nullable

Discounts sum.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

isAllowed

required

boolean

A sign of successful verification.

rejectCause

required

string Nullable

Deprecated

Reject cause.

addressExternalId

required

string Nullable

Delivery address ID in external mapping system.

location

required

object Nullable

Coordinates returned by geocoding service.

allowedItems

required

Array of objects ( )

Suitable terminal groups with a delivery duration for them.

rejectedItems

required

Array of objects ( )

Rejected items with cause.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/delivery\_restrictions/allowed

https://api-ru.iiko.services/api/1/delivery\_restrictions/allowed

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "deliveryAddress":          {          *   "city": "string",              *   "streetName": "string",              *   "streetId": "16db97c5-c378-48d9-96c7-4c412955c014",              *   "house": "string",              *   "building": "string",              *   "index": "string",              *   "line1": "string",              *   "entrance": "string"                   },      *   "orderLocation":          {          *   "latitude": 0,              *   "longitude": 0                   },      *   "orderItems":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "product": "string",                      *   "amount": 0,                      *   "modifiers":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "product": "string",                                      *   "amount": 0                                                       }                                           ]                               }                   ],      *   "isCourierDelivery": true,      *   "deliveryDate": "2019-08-24 14:15:22.123",      *   "deliverySum": 0,      *   "discountSum": 0       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "isAllowed": true,      *   "rejectCause": "string",      *   "addressExternalId": "string",      *   "location":          {          *   "latitude": 0,              *   "longitude": 0                   },      *   "allowedItems":          [          *   {                  *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "deliveryDurationInMinutes": 0,                      *   "zone": "string",                      *   "deliveryServiceProductId": "bec293df-bc69-4f86-be1b-fcd5fad92dfb"                               }                   ],      *   "rejectedItems":          [          *   {                  *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "zone": "string",                      *   "rejectCode": "Undefined",                      *   "rejectHint": "string",                      *   "rejectItemData":                          {                          *   "dateFrom": "string",                              *   "dateTo": "string",                              *   "allowedWeekDays":                                  [                                  *   "string"                                                       ],                              *   "minSum": 0                                           }                               }                   ]       }`
