[](#tag/Menu/paths/~1api~11~1nomenclature/post)Menu.
----------------------------------------------------

> Sourced from RMS Data Exchange Export menu.

> Restriction group: `Data: menu`.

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

startRevision

integer <int64> Nullable

The revision (version) of the menu saved on the integration side. Use `0` for the first request for each organization. In every subsequent request, the `startRevision` field should contain the value of the `revision` field received in the response to the previous request.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

groups

required

Array of objects ( )

Stock list group.

productCategories

required

Array of objects ( )

Menu item category.

products

required

Array of objects ( )

Menu items and modifiers.

sizes

required

Array of objects ( )

Item sizes.

revision

required

integer <int64>

The revison (version) of the menu recevied in the response of the request. This value should be saved by the integration and passed in the `startRevision` field of the next menu request. If the values in `revision` and `startRevision` are the same, it means there have been no changes to the menu since the previous request. In this case, the `groups`, `productCategories`, `products` and `sizes` fields will not contain any data.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/nomenclature

https://api-ru.iiko.services/api/1/nomenclature

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "startRevision": "0 or value from previous request"       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "groups":          [          *   {                  *   "imageLinks":                          [                          *   "string"                                           ],                      *   "parentGroup": "258adf23-5b0c-4f5d-8998-e5cc7a8451dd",                      *   "order": 0,                      *   "isIncludedInMenu": true,                      *   "isGroupModifier": true,                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "code": "string",                      *   "name": "string",                      *   "description": "string",                      *   "additionalInfo": "string",                      *   "tags":                          [                          *   "string"                                           ],                      *   "isDeleted": true,                      *   "seoDescription": "string",                      *   "seoText": "string",                      *   "seoKeywords": "string",                      *   "seoTitle": "string"                               }                   ],      *   "productCategories":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "isDeleted": true                               }                   ],      *   "products":          [          *   {                  *   "fatAmount": 0,                      *   "proteinsAmount": 0,                      *   "carbohydratesAmount": 0,                      *   "energyAmount": 0,                      *   "fatFullAmount": 0,                      *   "proteinsFullAmount": 0,                      *   "carbohydratesFullAmount": 0,                      *   "energyFullAmount": 0,                      *   "weight": 0,                      *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                      *   "productCategoryId": "1e32231d-b8a1-4145-b539-820301c2af64",                      *   "type": "string",                      *   "orderItemType": "Product",                      *   "modifierSchemaId": "51a77930-ad82-4138-b68f-0d444ed97b5f",                      *   "modifierSchemaName": "string",                      *   "splittable": true,                      *   "measureUnit": "string",                      *   "sizePrices":                          [                          *   {                                  *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658",                                      *   "price":                                          {                                          *   "currentPrice": 0,                                              *   "isIncludedInMenu": true,                                              *   "nextPrice": 0,                                              *   "nextIncludedInMenu": true,                                              *   "nextDatePrice": "2019-08-24 14:15:22.123"                                                                   }                                                       }                                           ],                      *   "modifiers":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "defaultAmount": 0,                                      *   "minAmount": 0,                                      *   "maxAmount": 0,                                      *   "required": true,                                      *   "hideIfDefaultAmount": true,                                      *   "splittable": true,                                      *   "freeOfChargeAmount": 0                                                       }                                           ],                      *   "groupModifiers":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "minAmount": 0,                                      *   "maxAmount": 0,                                      *   "required": true,                                      *   "childModifiersHaveMinMaxRestrictions": true,                                      *   "childModifiers":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "defaultAmount": 0,                                                      *   "minAmount": 0,                                                      *   "maxAmount": 0,                                                      *   "required": true,                                                      *   "hideIfDefaultAmount": true,                                                      *   "splittable": true,                                                      *   "freeOfChargeAmount": 0                                                                               }                                                                   ],                                      *   "hideIfDefaultAmount": true,                                      *   "defaultAmount": 0,                                      *   "splittable": true,                                      *   "freeOfChargeAmount": 0                                                       }                                           ],                      *   "imageLinks":                          [                          *   "string"                                           ],                      *   "doNotPrintInCheque": true,                      *   "parentGroup": "258adf23-5b0c-4f5d-8998-e5cc7a8451dd",                      *   "order": 0,                      *   "fullNameEnglish": "string",                      *   "useBalanceForSell": true,                      *   "canSetOpenPrice": true,                      *   "paymentSubject": "string",                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "code": "string",                      *   "name": "string",                      *   "description": "string",                      *   "additionalInfo": "string",                      *   "tags":                          [                          *   "string"                                           ],                      *   "isDeleted": true,                      *   "seoDescription": "string",                      *   "seoText": "string",                      *   "seoKeywords": "string",                      *   "seoTitle": "string"                               }                   ],      *   "sizes":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "priority": 0,                      *   "isDefault": true                               }                   ],      *   "revision": 0       }`
