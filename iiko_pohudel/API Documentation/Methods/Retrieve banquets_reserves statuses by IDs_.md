[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1status_by_id/post)Retrieve banquets/reserves statuses by IDs.
---------------------------------------------------------------------------------------------------------------

> Allowed from version `7.1.5`.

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

organizationId

required

string <uuid>

Organization ID for which an order search will be performed.

Can be obtained by `/api/1/organizations` operation.

reserveIds

required

Array of strings <uuid>

IDs of banquets/reserves information on which is required.

sourceKeys

Array of strings Nullable

Source keys.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

reserves

required

Array of objects ( )

Banquets/reserves.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/reserve/status\_by\_id

https://api-ru.iiko.services/api/1/reserve/status\_by\_id

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "reserveIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "sourceKeys":          [          *   "string"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "reserves":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "externalNumber": "string",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "timestamp": 0,                      *   "creationStatus": "Success",                      *   "errorInfo":                          {                          *   "code": "Common",                              *   "message": "string",                              *   "description": "string",                              *   "additionalData": null,                              *   "errorReason": "string"                                           },                      *   "isDeleted": true,                      *   "reserve":                          {                          *   "customer":                                  {                                  *   "type": "string"                                                       },                              *   "guestsCount": 0,                              *   "comment": "string",                              *   "durationInMinutes": 0,                              *   "shouldRemind": true,                              *   "status": "New",                              *   "cancelReason": "ClientNotAppeared",                              *   "tableIds":                                  [                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                       ],                              *   "estimatedStartTime": "2019-08-24 14:15:22.123",                              *   "guestsComingTime": "2019-08-24 14:15:22.123",                              *   "phone": "string",                              *   "eventType": "string",                              *   "order":                                  {                                  *   "menuId": "string",                                      *   "sum": 0,                                      *   "number": 0,                                      *   "sourceKey": "string",                                      *   "whenBillPrinted": "2019-08-24 14:15:22.123",                                      *   "whenClosed": "2019-08-24 14:15:22.123",                                      *   "conception":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "code": "string"                                                                   },                                      *   "guestsInfo":                                          {                                          *   "count": 0,                                              *   "splitBetweenPersons": true                                                                   },                                      *   "items":                                          [                                          *   {                                                  *   "type": "string",                                                      *   "status": "Added",                                                      *   "deleted":                                                          {                                                          *   "deletionMethod":                                                                  {                                                                  *   "id": "string",                                                                      *   "comment": "string",                                                                      *   "removalType":                                                                          {                                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                              *   "name": "string"                                                                                                                   }                                                                                                       }                                                                                           },                                                      *   "amount": 0,                                                      *   "comment": "string",                                                      *   "whenPrinted": "2019-08-24 14:15:22.123",                                                      *   "size":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           },                                                      *   "comboInformation":                                                          {                                                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                                              *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                                                              *   "groupName": "string"                                                                                           }                                                                               }                                                                   ],                                      *   "combos":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string",                                                      *   "amount": 0,                                                      *   "price": 0,                                                      *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                                                      *   "size":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           }                                                                               }                                                                   ],                                      *   "payments":                                          [                                          *   {                                                  *   "paymentType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string",                                                              *   "kind": "Unknown"                                                                                           },                                                      *   "sum": 0,                                                      *   "isPreliminary": true,                                                      *   "isExternal": true,                                                      *   "isProcessedExternally": true,                                                      *   "isFiscalizedExternally": true,                                                      *   "isPrepay": true                                                                               }                                                                   ],                                      *   "tips":                                          [                                          *   {                                                  *   "tipsType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           },                                                      *   "paymentType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string",                                                              *   "kind": "Unknown"                                                                                           },                                                      *   "sum": 0,                                                      *   "isPreliminary": true,                                                      *   "isExternal": true,                                                      *   "isProcessedExternally": true,                                                      *   "isFiscalizedExternally": true,                                                      *   "isPrepay": true                                                                               }                                                                   ],                                      *   "discounts":                                          [                                          *   {                                                  *   "discountType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           },                                                      *   "sum": 0,                                                      *   "selectivePositions":                                                          [                                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                                           ],                                                      *   "selectivePositionsWithSum":                                                          [                                                          *   {                                                                  *   "positionId": "da3402dc-13f8-45f9-83a6-bde06dd8eb35",                                                                      *   "sum": 0                                                                                                       }                                                                                           ]                                                                               }                                                                   ],                                      *   "orderType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "orderServiceType": "Common"                                                                   },                                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                                      *   "processedPaymentsSum": 0,                                      *   "loyaltyInfo":                                          {                                          *   "coupon": "string",                                              *   "appliedManualConditions":                                                  [                                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                               ],                                              *   "dynamicDiscounts":                                                  [                                                  *   {                                                          *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                                              *   "sum": 0                                                                                           }                                                                               ]                                                                   },                                      *   "externalData":                                          [                                          *   {                                                  *   "key": "string",                                                      *   "value": "string"                                                                               }                                                                   ]                                                       }                                           }                               }                   ]       }`
