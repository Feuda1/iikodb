[](#tag/Orders/paths/~1api~11~1order~1by_table/post)Retrieve orders by tables.
------------------------------------------------------------------------------

> Allowed from version `7.4.6`.

> Restriction group: `Orders: receiving`.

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

sourceKeys

Array of strings Nullable

Source keys.

organizationIds

required

Array of strings <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

tableIds

required

Array of strings <uuid>

Table IDs.

Can be obtained by `/api/1/reserve/available_restaurant_sections` operation.

statuses

Array of strings ( ) Nullable

Items Enum: "New" "Bill" "Closed" "Deleted"

Order statuses.

dateFrom

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Order creation date (terminal time zone). Lower limit.

Order details are stored for 90 days.

dateTo

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Order creation date (terminal time zone). Upper limit.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

orders

required

Array of objects ( )

Orders.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/order/by\_table

https://api-ru.iiko.services/api/1/order/by\_table

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "sourceKeys":          [          *   "string"                   ],      *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "tableIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "statuses":          [          *   "New"                   ],      *   "dateFrom": "2019-08-24 14:15:22.123",      *   "dateTo": "2019-08-24 14:15:22.123"       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "orders":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "posId": "7f542382-3a91-4db8-938e-e9f86b88057c",                      *   "externalNumber": "string",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "timestamp": 0,                      *   "creationStatus": "Success",                      *   "errorInfo":                          {                          *   "code": "Common",                              *   "message": "string",                              *   "description": "string",                              *   "additionalData": null,                              *   "errorReason": "string"                                           },                      *   "order":                          {                          *   "tableIds":                                  [                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                       ],                              *   "customer":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "surname": "string",                                      *   "comment": "string",                                      *   "gender": "NotSpecified",                                      *   "inBlacklist": true,                                      *   "blacklistReason": "string",                                      *   "birthdate": "2019-08-24 14:15:22.123",                                      *   "type": "string"                                                       },                              *   "phone": "string",                              *   "status": "New",                              *   "whenCreated": "2019-08-24 14:15:22.123",                              *   "waiter":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "phone": "string"                                                       },                              *   "tabName": "string",                              *   "splitOrderBetweenCashRegisters": "Disabled",                              *   "menuId": "string",                              *   "priceCategory":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string"                                                       },                              *   "sum": 0,                              *   "number": 0,                              *   "sourceKey": "string",                              *   "whenBillPrinted": "2019-08-24 14:15:22.123",                              *   "whenClosed": "2019-08-24 14:15:22.123",                              *   "conception":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "code": "string"                                                       },                              *   "guestsInfo":                                  {                                  *   "count": 0,                                      *   "splitBetweenPersons": true                                                       },                              *   "items":                                  [                                  *   {                                          *   "type": "string",                                              *   "status": "Added",                                              *   "deleted":                                                  {                                                  *   "deletionMethod":                                                          {                                                          *   "id": "string",                                                              *   "comment": "string",                                                              *   "removalType":                                                                  {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "name": "string"                                                                                                       }                                                                                           }                                                                               },                                              *   "amount": 0,                                              *   "comment": "string",                                              *   "whenPrinted": "2019-08-24 14:15:22.123",                                              *   "size":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string"                                                                               },                                              *   "comboInformation":                                                  {                                                  *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                                      *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                                      *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                                                      *   "groupName": "string"                                                                               }                                                                   }                                                       ],                              *   "combos":                                  [                                  *   {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "amount": 0,                                              *   "price": 0,                                              *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                                              *   "size":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string"                                                                               }                                                                   }                                                       ],                              *   "payments":                                  [                                  *   {                                          *   "paymentType":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string",                                                      *   "kind": "Unknown"                                                                               },                                              *   "sum": 0,                                              *   "isPreliminary": true,                                              *   "isExternal": true,                                              *   "isProcessedExternally": true,                                              *   "isFiscalizedExternally": true,                                              *   "isPrepay": true                                                                   }                                                       ],                              *   "tips":                                  [                                  *   {                                          *   "tipsType":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string"                                                                               },                                              *   "paymentType":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string",                                                      *   "kind": "Unknown"                                                                               },                                              *   "sum": 0,                                              *   "isPreliminary": true,                                              *   "isExternal": true,                                              *   "isProcessedExternally": true,                                              *   "isFiscalizedExternally": true,                                              *   "isPrepay": true                                                                   }                                                       ],                              *   "discounts":                                  [                                  *   {                                          *   "discountType":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string"                                                                               },                                              *   "sum": 0,                                              *   "selectivePositions":                                                  [                                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                               ],                                              *   "selectivePositionsWithSum":                                                  [                                                  *   {                                                          *   "positionId": "da3402dc-13f8-45f9-83a6-bde06dd8eb35",                                                              *   "sum": 0                                                                                           }                                                                               ]                                                                   }                                                       ],                              *   "orderType":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "orderServiceType": "Common"                                                       },                              *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                              *   "processedPaymentsSum": 0,                              *   "loyaltyInfo":                                  {                                  *   "coupon": "string",                                      *   "appliedManualConditions":                                          [                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                   ],                                      *   "dynamicDiscounts":                                          [                                          *   {                                                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                                      *   "sum": 0                                                                               }                                                                   ]                                                       },                              *   "externalData":                                  [                                  *   {                                          *   "key": "string",                                              *   "value": "string"                                                                   }                                                       ]                                           }                               }                   ]       }`
