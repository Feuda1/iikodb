[](#tag/Deliveries:-Create-and-update/paths/~1api~11~1deliveries~1create/post)Create delivery.
----------------------------------------------------------------------------------------------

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

Organization ID of the new order.

Can be obtained by `/api/1/organizations` operation.

terminalGroupId

string <uuid> Nullable

Front group ID the order must be sent to.

Can be obtained by `/api/1/terminal_groups` operation.

createOrderSettings

object Nullable

Order creation parameters.

order

required

object

Order.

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

Delivery order.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/deliveries/create

https://api-ru.iiko.services/api/1/deliveries/create

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "createOrderSettings":          {          *   "transportToFrontTimeout": 0,              *   "checkStopList": false                   },      *   "order":          {          *   "menuId": null,              *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "externalNumber": "string",              *   "completeBefore": "2019-08-24 14:15:22.123",              *   "phone": "stringst",              *   "phoneExtension": "string",              *   "orderTypeId": "c21c7b56-cdb7-4141-bc14-77df36146699",              *   "orderServiceType": "DeliveryByCourier",              *   "deliveryPoint":                  {                  *   "coordinates":                          {                          *   "latitude": 0,                              *   "longitude": 0                                           },                      *   "address":                          {                          *   "type": "string"                                           },                      *   "externalCartographyId": "string",                      *   "comment": "string"                               },              *   "comment": "string",              *   "customer":                  {                  *   "type": "string"                               },              *   "guests":                  {                  *   "count": 0,                      *   "splitBetweenPersons": true                               },              *   "marketingSourceId": "1a99aa80-99e1-4c2a-a8ab-de5af5e04338",              *   "operatorId": "373c4133-3dda-4217-938b-a5730b9cc41a",              *   "deliveryDuration": 0,              *   "deliveryZone": "string",              *   "priceCategoryId": "e658c457-170e-4909-a4a8-49eeaee12035",              *   "items":                  [                  *   {                          *   "type": "string",                              *   "amount": 0,                              *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                              *   "comboInformation":                                  {                                  *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                      *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                      *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                                      *   "comboGroupName": "string"                                                       },                              *   "comment": "string"                                           }                               ],              *   "combos":                  [                  *   {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "amount": 0,                              *   "price": 0,                              *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                              *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                              *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658"                                           }                               ],              *   "payments":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "tips":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "tipsTypeId": "e8b7f419-5ea5-4f5b-b897-d30febf1d59c",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "sourceKey": "string",              *   "discountsInfo":                  {                  *   "card":                          {                          *   "track": "string"                                           },                      *   "discounts":                          [                          *   {                                  *   "type": "string"                                                       }                                           ],                      *   "fixedLoyaltyDiscounts": true                               },              *   "loyaltyInfo":                  {                  *   "coupon": "string",                      *   "applicableManualConditions":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "dynamicDiscounts":                          [                          *   {                                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                      *   "sum": 0                                                       }                                           ]                               },              *   "chequeAdditionalInfo":                  {                  *   "needReceipt": true,                      *   "email": "string",                      *   "settlementPlace": "string",                      *   "phone": "stringst",                      *   "retailAddress": "string",                      *   "isInternetPayment": true                               },              *   "externalData":                  [                  *   {                          *   "key": "string",                              *   "value": "string",                              *   "isPublic": true                                           }                               ]                   }       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "orderInfo":          {          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "posId": "7f542382-3a91-4db8-938e-e9f86b88057c",              *   "externalNumber": "string",              *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",              *   "timestamp": 0,              *   "creationStatus": "Success",              *   "errorInfo":                  {                  *   "code": "Common",                      *   "message": "string",                      *   "description": "string",                      *   "additionalData": null,                      *   "errorReason": "string"                               },              *   "order":                  {                  *   "parentDeliveryId": "db9b33e3-eba7-4cd4-8ac2-13fc047bf200",                      *   "customer":                          {                          *   "type": "string"                                           },                      *   "phone": "string",                      *   "phoneExtension": "string",                      *   "deliveryPoint":                          {                          *   "coordinates":                                  {                                  *   "latitude": 0,                                      *   "longitude": 0                                                       },                              *   "address":                                  {                                  *   "street":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "city":                                                  {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "name": "string"                                                                               }                                                                   },                                      *   "index": "string",                                      *   "house": "string",                                      *   "building": "string",                                      *   "flat": "string",                                      *   "entrance": "string",                                      *   "floor": "string",                                      *   "doorphone": "string",                                      *   "region":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "line1": "string"                                                       },                              *   "externalCartographyId": "string",                              *   "comment": "string"                                           },                      *   "status": "Unconfirmed",                      *   "cancelInfo":                          {                          *   "whenCancelled": "2019-08-24 14:15:22.123",                              *   "cause":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string"                                                       },                              *   "comment": "string"                                           },                      *   "courierInfo":                          {                          *   "courier":                                  {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "phone": "string"                                                       },                              *   "isCourierSelectedManually": true                                           },                      *   "completeBefore": "2019-08-24 14:15:22.123",                      *   "whenCreated": "2019-08-24 14:15:22.123",                      *   "whenConfirmed": "2019-08-24 14:15:22.123",                      *   "whenPrinted": "2019-08-24 14:15:22.123",                      *   "whenCookingCompleted": "2019-08-24 14:15:22.123",                      *   "whenSended": "2019-08-24 14:15:22.123",                      *   "whenDelivered": "2019-08-24 14:15:22.123",                      *   "comment": "string",                      *   "problem":                          {                          *   "hasProblem": true,                              *   "description": "string"                                           },                      *   "operator":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "phone": "string"                                           },                      *   "marketingSource":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string"                                           },                      *   "deliveryDuration": 0,                      *   "indexInCourierRoute": 0,                      *   "cookingStartTime": "2019-08-24 14:15:22.123",                      *   "isDeleted": true,                      *   "whenReceivedByApi": "2019-08-24 14:15:22.123",                      *   "whenReceivedFromFront": "2019-08-24 14:15:22.123",                      *   "movedFromDeliveryId": "273ad8ec-ab18-47d9-a712-f6ca35be3094",                      *   "movedFromTerminalGroupId": "463b3eff-6708-4ac8-85de-4f0231b72cf7",                      *   "movedFromOrganizationId": "aeb1ecda-e875-4d29-8978-6f16fd24f077",                      *   "externalCourierService":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string"                                           },                      *   "movedToDeliveryId": "1d7b728a-c66c-4e94-8235-b8616f202e36",                      *   "movedToTerminalGroupId": "f4387f4f-e863-4a98-90ff-f23e8e44a8f1",                      *   "movedToOrganizationId": "6c1e8c92-2903-47ea-9462-cb58082b6abd",                      *   "menuId": "string",                      *   "deliveryZone": "string",                      *   "lockedAt": "2019-08-24 14:15:22.123",                      *   "estimatedTime": "2019-08-24 14:15:22.123",                      *   "isAsap": true,                      *   "whenPacked": "2019-08-24 14:15:22.123",                      *   "priceCategory":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string"                                           },                      *   "trackingLink": "string",                      *   "sum": 0,                      *   "number": 0,                      *   "sourceKey": "string",                      *   "whenBillPrinted": "2019-08-24 14:15:22.123",                      *   "whenClosed": "2019-08-24 14:15:22.123",                      *   "conception":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "code": "string"                                           },                      *   "guestsInfo":                          {                          *   "count": 0,                              *   "splitBetweenPersons": true                                           },                      *   "items":                          [                          *   {                                  *   "type": "string",                                      *   "status": "Added",                                      *   "deleted":                                          {                                          *   "deletionMethod":                                                  {                                                  *   "id": "string",                                                      *   "comment": "string",                                                      *   "removalType":                                                          {                                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                              *   "name": "string"                                                                                           }                                                                               }                                                                   },                                      *   "amount": 0,                                      *   "comment": "string",                                      *   "whenPrinted": "2019-08-24 14:15:22.123",                                      *   "size":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "comboInformation":                                          {                                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                              *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                                              *   "groupName": "string"                                                                   }                                                       }                                           ],                      *   "combos":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "amount": 0,                                      *   "price": 0,                                      *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                                      *   "size":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   }                                                       }                                           ],                      *   "payments":                          [                          *   {                                  *   "paymentType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "kind": "Unknown"                                                                   },                                      *   "sum": 0,                                      *   "isPreliminary": true,                                      *   "isExternal": true,                                      *   "isProcessedExternally": true,                                      *   "isFiscalizedExternally": true,                                      *   "isPrepay": true                                                       }                                           ],                      *   "tips":                          [                          *   {                                  *   "tipsType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "paymentType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "kind": "Unknown"                                                                   },                                      *   "sum": 0,                                      *   "isPreliminary": true,                                      *   "isExternal": true,                                      *   "isProcessedExternally": true,                                      *   "isFiscalizedExternally": true,                                      *   "isPrepay": true                                                       }                                           ],                      *   "discounts":                          [                          *   {                                  *   "discountType":                                          {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string"                                                                   },                                      *   "sum": 0,                                      *   "selectivePositions":                                          [                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                   ],                                      *   "selectivePositionsWithSum":                                          [                                          *   {                                                  *   "positionId": "da3402dc-13f8-45f9-83a6-bde06dd8eb35",                                                      *   "sum": 0                                                                               }                                                                   ]                                                       }                                           ],                      *   "orderType":                          {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "orderServiceType": "Common"                                           },                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "processedPaymentsSum": 0,                      *   "loyaltyInfo":                          {                          *   "coupon": "string",                              *   "appliedManualConditions":                                  [                                  *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                       ],                              *   "dynamicDiscounts":                                  [                                  *   {                                          *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                              *   "sum": 0                                                                   }                                                       ]                                           },                      *   "externalData":                          [                          *   {                                  *   "key": "string",                                      *   "value": "string"                                                       }                                           ]                               }                   }       }`
