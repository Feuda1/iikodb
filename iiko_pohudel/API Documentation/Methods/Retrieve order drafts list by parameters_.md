[](#tag/Drafts/paths/~1api~11~1deliveries~1drafts~1by_filter/post)Retrieve order drafts list by parameters.
-----------------------------------------------------------------------------------------------------------

> Restriction group: `Drafts: receiving`.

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

organizationIds

required

Array of strings <uuid>

Organization ID for which the order drafts search will be performed.

Can be obtained by `/api/1/organizations` operation.

dateFrom

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Draft creation time (UTC). Lower limit.

dateTo

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Draft creation time (UTC). Upper limit.

phone

string Nullable

Phone number.

limit

integer <int32> Nullable

Desirable size of result set (50 by default).

offset

integer <int32> Nullable

Offset from the beginning of full result set for paging.

sourceKeys

Array of strings Nullable

Delivery sources (DeliveryClub, PH and etc.)

terminalGroupIds

Array of strings <uuid> Nullable

List of terminal groups IDs.

searchText

string Nullable

Value for search. Used for prefix search.

sortProperty

string Nullable

Enum: "CompleteBefore" "Customer"

Sorting property.

sortDirection

string Nullable

Enum: "Ascending" "Descending"

Sorting direction.

operatorIds

Array of strings <uuid> Nullable

List of drafts operator IDs.

orderTypeIds

Array of strings <uuid> Nullable

List of drafts order type IDs.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

drafts

required

Array of objects ( )

Order drafts list.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/deliveries/drafts/by\_filter

https://api-ru.iiko.services/api/1/deliveries/drafts/by\_filter

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "dateFrom": "2019-08-24 14:15:22.123",      *   "dateTo": "2019-08-24 14:15:22.123",      *   "phone": "string",      *   "limit": 0,      *   "offset": 0,      *   "sourceKeys":          [          *   "string"                   ],      *   "terminalGroupIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "searchText": "string",      *   "sortProperty": "CompleteBefore",      *   "sortDirection": "Ascending",      *   "operatorIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "orderTypeIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "drafts":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "lockedByUser": "63fb9d56-7840-4dd0-b9f2-3d1363fb5465",                      *   "lockedAt": "2019-08-24 14:15:22.123",                      *   "order":                          {                          *   "menuId": "string",                              *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "externalNumber": "string",                              *   "completeBefore": "2019-08-24 14:15:22.123",                              *   "phone": "stringst",                              *   "phoneExtension": "string",                              *   "orderTypeId": "c21c7b56-cdb7-4141-bc14-77df36146699",                              *   "orderServiceType": "DeliveryByCourier",                              *   "deliveryPoint":                                  {                                  *   "coordinates":                                          {                                          *   "latitude": 0,                                              *   "longitude": 0                                                                   },                                      *   "address":                                          {                                          *   "type": "string"                                                                   },                                      *   "externalCartographyId": "string",                                      *   "comment": "string"                                                       },                              *   "comment": "string",                              *   "customer":                                  {                                  *   "type": "string"                                                       },                              *   "guests":                                  {                                  *   "count": 0,                                      *   "splitBetweenPersons": true                                                       },                              *   "marketingSourceId": "1a99aa80-99e1-4c2a-a8ab-de5af5e04338",                              *   "operatorId": "373c4133-3dda-4217-938b-a5730b9cc41a",                              *   "deliveryDuration": 0,                              *   "deliveryZone": "string",                              *   "priceCategoryId": "e658c457-170e-4909-a4a8-49eeaee12035",                              *   "items":                                  [                                  *   {                                          *   "type": "string",                                              *   "amount": 0,                                              *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                                              *   "comboInformation":                                                  {                                                  *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                                      *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                                      *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                                                      *   "comboGroupName": "string"                                                                               },                                              *   "comment": "string"                                                                   }                                                       ],                              *   "combos":                                  [                                  *   {                                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                              *   "name": "string",                                              *   "amount": 0,                                              *   "price": 0,                                              *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                                              *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                                              *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658"                                                                   }                                                       ],                              *   "payments":                                  [                                  *   {                                          *   "paymentTypeKind": "string",                                              *   "sum": 0,                                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                                              *   "isProcessedExternally": true,                                              *   "paymentAdditionalData":                                                  {                                                  *   "type": "string"                                                                               },                                              *   "isFiscalizedExternally": true,                                              *   "isPrepay": true                                                                   }                                                       ],                              *   "tips":                                  [                                  *   {                                          *   "paymentTypeKind": "string",                                              *   "tipsTypeId": "e8b7f419-5ea5-4f5b-b897-d30febf1d59c",                                              *   "sum": 0,                                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                                              *   "isProcessedExternally": true,                                              *   "paymentAdditionalData":                                                  {                                                  *   "type": "string"                                                                               },                                              *   "isFiscalizedExternally": true,                                              *   "isPrepay": true                                                                   }                                                       ],                              *   "sourceKey": "string",                              *   "discountsInfo":                                  {                                  *   "card":                                          {                                          *   "track": "string"                                                                   },                                      *   "discounts":                                          [                                          *   {                                                  *   "type": "string"                                                                               }                                                                   ],                                      *   "fixedLoyaltyDiscounts": true                                                       },                              *   "loyaltyInfo":                                  {                                  *   "coupon": "string",                                      *   "applicableManualConditions":                                          [                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                   ],                                      *   "dynamicDiscounts":                                          [                                          *   {                                                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                                      *   "sum": 0                                                                               }                                                                   ]                                                       },                              *   "chequeAdditionalInfo":                                  {                                  *   "needReceipt": true,                                      *   "email": "string",                                      *   "settlementPlace": "string",                                      *   "phone": "stringst",                                      *   "retailAddress": "string",                                      *   "isInternetPayment": true                                                       },                              *   "externalData":                                  [                                  *   {                                          *   "key": "string",                                              *   "value": "string",                                              *   "isPublic": true                                                                   }                                                       ]                                           },                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "createdAt": "2019-08-24 14:15:22.123"                               }                   ]       }`
