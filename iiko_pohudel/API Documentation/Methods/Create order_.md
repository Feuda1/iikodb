[](#tag/Orders/paths/~1api~11~1order~1create/post)Create order.
---------------------------------------------------------------

> Allowed from version `7.4.6`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Orders: creating`.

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

terminalGroupId

required

string <uuid>

Front group ID an order must be sent to.

Can be obtained by `/api/1/terminal_groups` operation.

order

object

Order.

createOrderSettings

object Nullable

Order creation parameters.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

orderInfo

required

object

Order.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/order/create

https://api-ru.iiko.services/api/1/order/create

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "order":          {          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "externalNumber": "string",              *   "tableIds":                  [                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                               ],              *   "customer":                  {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "surname": "string",                      *   "comment": "string",                      *   "birthdate": "2019-08-24 14:15:22.123",                      *   "email": "string",                      *   "shouldReceivePromoActionsInfo": true,                      *   "shouldReceiveOrderStatusNotifications": true,                      *   "gender": "NotSpecified",                      *   "type": "string"                               },              *   "phone": "string",              *   "guestCount": 0,              *   "guests":                  {                  *   "count": 0                               },              *   "tabName": "string",              *   "menuId": null,              *   "priceCategoryId": "e658c457-170e-4909-a4a8-49eeaee12035",              *   "items":                  [                  *   {                          *   "type": "string",                              *   "amount": 0,                              *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                              *   "comboInformation":                                  {                                  *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                      *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                      *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                                      *   "comboGroupName": "string"                                                       },                              *   "comment": "string"                                           }                               ],              *   "combos":                  [                  *   {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "amount": 0,                              *   "price": 0,                              *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                              *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                              *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658"                                           }                               ],              *   "payments":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "tips":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "tipsTypeId": "e8b7f419-5ea5-4f5b-b897-d30febf1d59c",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "sourceKey": "string",              *   "discountsInfo":                  {                  *   "card":                          {                          *   "track": "string"                                           },                      *   "discounts":                          [                          *   {                                  *   "type": "string"                                                       }                                           ],                      *   "fixedLoyaltyDiscounts": true                               },              *   "loyaltyInfo":                  {                  *   "coupon": "string",                      *   "applicableManualConditions":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "dynamicDiscounts":                          [                          *   {                                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                      *   "sum": 0                                                       }                                           ]                               },              *   "orderTypeId": "c21c7b56-cdb7-4141-bc14-77df36146699",              *   "chequeAdditionalInfo":                  {                  *   "needReceipt": true,                      *   "email": "string",                      *   "settlementPlace": "string",                      *   "phone": "stringst",                      *   "retailAddress": "string",                      *   "isInternetPayment": true                               },              *   "externalData":                  [                  *   {                          *   "key": "string",                              *   "value": "string",                              *   "isPublic": true                                           }                               ]                   },      *   "createOrderSettings":          {          *   "servicePrint": false,              *   "transportToFrontTimeout": 0,              *   "checkStopList": false                   }       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "orderInfo":          {          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "posId": "7f542382-3a91-4db8-938e-e9f86b88057c",              *   "externalNumber": "string",              *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",              *   "timestamp": 0,              *   "creationStatus": "Success",              *   "errorInfo":                  {                  *   "code": "Common",                      *   "message": "string",                      *   "description": "string",                      *   "additionalData": null,                      *   "errorReason": "string"                               },              *   "order":                  {                  *   "tableIds":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "customer":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "surname": "string",                              *   "comment": "string",                              *   "gender": "NotSpecified",                              *   "inBlacklist": true,                              *   "blacklistReason": "string",                              *   "birthdate": "2019-08-24 14:15:22.123",                              *   "type": "string"                                           },                      *   "phone": "string",                      *   "status": "New",                      *   "whenCreated": "2019-08-24 14:15:22.123",                      *   "waiter":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "phone": "string"                                           },                      *   "tabName": "string",                      *   "splitOrderBetweenCashRegisters": "Disabled",                      *   "menuId": "string",                      *   "priceCategory":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string"                                           },                      *   "sum": 0,                      *   "number": 0,                      *   "sourceKey": "string",                      *   "whenBillPrinted": "2019-08-24 14:15:22.123",                      *   "whenClosed": "2019-08-24 14:15:22.123",                      *   "conception":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "code": "string"                                           },                      *   "guestsInfo":                          {                          *   "count": 0,                              *   "splitBetweenPersons": true                                           },                      *   "items":                          [                          *   {                                  *   "type": "string",                                      *   "status": "Added",                                      *   "deleted":                                          {                                          *   "deletionMethod":                                                  {                                                  *   "id": "string",                                                      *   "comment": "string",                                                      *   "removalType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           }                                                                               }                                                                   },                                      *   "amount": 0,                                      *   "comment": "string",                                      *   "whenPrinted": "2019-08-24 14:15:22.123",                                      *   "size":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "comboInformation":                                          {                                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                              *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                                              *   "groupName": "string"                                                                   }                                                       }                                           ],                      *   "combos":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "amount": 0,                                      *   "price": 0,                                      *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                                      *   "size":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   }                                                       }                                           ],                      *   "payments":                          [                          *   {                                  *   "paymentType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "kind": "Unknown"                                                                   },                                      *   "sum": 0,                                      *   "isPreliminary": true,                                      *   "isExternal": true,                                      *   "isProcessedExternally": true,                                      *   "isFiscalizedExternally": true,                                      *   "isPrepay": true                                                       }                                           ],                      *   "tips":                          [                          *   {                                  *   "tipsType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "paymentType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "kind": "Unknown"                                                                   },                                      *   "sum": 0,                                      *   "isPreliminary": true,                                      *   "isExternal": true,                                      *   "isProcessedExternally": true,                                      *   "isFiscalizedExternally": true,                                      *   "isPrepay": true                                                       }                                           ],                      *   "discounts":                          [                          *   {                                  *   "discountType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "sum": 0,                                      *   "selectivePositions":                                          [                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                   ],                                      *   "selectivePositionsWithSum":                                          [                                          *   {                                                  *   "positionId": "da3402dc-13f8-45f9-83a6-bde06dd8eb35",                                                      *   "sum": 0                                                                               }                                                                   ]                                                       }                                           ],                      *   "orderType":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "orderServiceType": "Common"                                           },                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "processedPaymentsSum": 0,                      *   "loyaltyInfo":                          {                          *   "coupon": "string",                              *   "appliedManualConditions":                                  [                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                       ],                              *   "dynamicDiscounts":                                  [                                  *   {                                          *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                              *   "sum": 0                                                                   }                                                       ]                                           },                      *   "externalData":                          [                          *   {                                  *   "key": "string",                                      *   "value": "string"                                                       }                                           ]                               }                   }       }`
