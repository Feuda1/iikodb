[](#tag/Discounts-and-promotions/paths/~1api~11~1loyalty~1iiko~1calculate/post)Calculate checkin.
-------------------------------------------------------------------------------------------------

Calculate discounts and other loyalty items for an order.

> Restriction group: `Loyalty: order calculate`.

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

order

required

object

Order details.

coupon

string

Number of applied coupon. Can be null.

referrerId

string <uuid> Nullable

Referrer id.

terminalGroupId

string <uuid> Nullable

Identifier of a target terminal. Should be used only when auto distribution is off and no call center operator is available.

availablePaymentMarketingCampaignIds

Array of strings <uuid>

List of identifiers of applied campaigns. Should be empty if no payment method is used.

applicableManualConditions

Array of strings <uuid>

List of manually applied to order conditions.

dynamicDiscounts

Array of objects ( )

Applicable manual discounts.

isLoyaltyTraceEnabled

boolean

Loyalty trace is enabled.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

loyaltyProgramResults

Array of objects ( )

Loyalty program results.

availablePayments

Array of objects ( )

Marketing campaigns with available payments.

validationWarnings

Array of strings

Warnings about errors, not blocking loyalty calculation.

Warnings

Array of objects ( )

Warnings about errors, not blocking loyalty calculation.

loyaltyTrace

string

Loyalty trace. Can be null.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/calculate

https://api-ru.iiko.services/api/1/loyalty/iiko/calculate

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "order":          {          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",              *   "externalNumber": "string",              *   "completeBefore": "2019-08-24 14:15:22.123",              *   "phone": "stringst",              *   "phoneExtension": "string",              *   "orderTypeId": "c21c7b56-cdb7-4141-bc14-77df36146699",              *   "orderServiceType": "DeliveryByCourier",              *   "deliveryPoint":                  {                  *   "coordinates":                          {                          *   "latitude": 0,                              *   "longitude": 0                                           },                      *   "address":                          {                          *   "type": "string"                                           },                      *   "externalCartographyId": "string",                      *   "comment": "string"                               },              *   "comment": "string",              *   "customer":                  {                  *   "type": "string"                               },              *   "guests":                  {                  *   "count": 0,                      *   "splitBetweenPersons": true                               },              *   "marketingSourceId": "1a99aa80-99e1-4c2a-a8ab-de5af5e04338",              *   "operatorId": "373c4133-3dda-4217-938b-a5730b9cc41a",              *   "deliveryDuration": 0,              *   "deliveryZone": "string",              *   "priceCategoryId": "e658c457-170e-4909-a4a8-49eeaee12035",              *   "items":                  [                  *   {                          *   "type": "string",                              *   "amount": 0,                              *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                              *   "comboInformation":                                  {                                  *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                                      *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                                      *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                                      *   "comboGroupName": "string"                                                       },                              *   "comment": "string"                                           }                               ],              *   "combos":                  [                  *   {                          *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                              *   "name": "string",                              *   "amount": 0,                              *   "price": 0,                              *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                              *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                              *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658"                                           }                               ],              *   "payments":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "tips":                  [                  *   {                          *   "paymentTypeKind": "string",                              *   "tipsTypeId": "e8b7f419-5ea5-4f5b-b897-d30febf1d59c",                              *   "sum": 0,                              *   "paymentTypeId": "a681b746-24d1-4f1c-aa71-6af3f1e19567",                              *   "isProcessedExternally": true,                              *   "paymentAdditionalData":                                  {                                  *   "type": "string"                                                       },                              *   "isFiscalizedExternally": true,                              *   "isPrepay": true                                           }                               ],              *   "sourceKey": "string",              *   "discountsInfo":                  {                  *   "card":                          {                          *   "track": "string"                                           },                      *   "discounts":                          [                          *   {                                  *   "type": "string"                                                       }                                           ],                      *   "fixedLoyaltyDiscounts": true                               },              *   "loyaltyInfo":                  {                  *   "coupon": "string",                      *   "applicableManualConditions":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "dynamicDiscounts":                          [                          *   {                                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                                      *   "sum": 0                                                       }                                           ]                               },              *   "chequeAdditionalInfo":                  {                  *   "needReceipt": true,                      *   "email": "string",                      *   "settlementPlace": "string",                      *   "phone": "stringst",                      *   "retailAddress": "string",                      *   "isInternetPayment": true                               },              *   "externalData":                  [                  *   {                          *   "key": "string",                              *   "value": "string",                              *   "isPublic": true                                           }                               ]                   },      *   "coupon": "string",      *   "referrerId": "23ef66d0-7f25-4763-b652-182b2f24d19f",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "availablePaymentMarketingCampaignIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "applicableManualConditions":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "dynamicDiscounts":          [          *   {                  *   "manualConditionId": "a998fc1e-67e4-4f5e-84a2-1eb4586505a3",                      *   "Sum": 0                               }                   ],      *   "isLoyaltyTraceEnabled": true,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "loyaltyProgramResults":          [          *   {                  *   "marketingCampaignId": "036d269d-6aeb-4d28-85ba-5b4cac8d3195",                      *   "name": "string",                      *   "discounts":                          [                          *   {                                  *   "code": 0,                                      *   "orderItemId": "33207bce-c741-4896-a76b-8afcf6e4179a",                                      *   "positionId": "da3402dc-13f8-45f9-83a6-bde06dd8eb35",                                      *   "discountSum": 0,                                      *   "amount": 0,                                      *   "comment": "string"                                                       }                                           ],                      *   "upsales":                          [                          *   {                                  *   "sourceActionId": "dbec69f1-f4e2-424c-ada3-e033c731a538",                                      *   "suggestionText": "string",                                      *   "descriptionForUser": "string",                                      *   "productCodes":                                          [                                          *   "string"                                                                   ],                                      *   "products":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "code": "string"                                                                               }                                                                   ]                                                       }                                           ],                      *   "freeProducts":                          [                          *   {                                  *   "sourceActionId": "dbec69f1-f4e2-424c-ada3-e033c731a538",                                      *   "descriptionForUser": "string",                                      *   "products":                                          [                                          *   {                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                      *   "code": "string",                                                      *   "size":                                                          [                                                          *   "string"                                                                                           ],                                                      *   "sizes":                                                          [                                                          *   {                                                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                                                      *   "name": "string"                                                                                                       }                                                                                           ]                                                                               }                                                                   ]                                                       }                                           ],                      *   "availableComboSpecifications":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "availableCombos":                          [                          *   {                                  *   "specificationId": "df380d59-2906-4417-bec3-4ac4567b1960",                                      *   "groupMapping":                                          [                                          *   {                                                  *   "groupId": "eb54e96e-21b8-4f54-9cd4-80fccbd06f55",                                                      *   "itemId": "f11b669d-7201-4c21-88af-d85092f0c005"                                                                               }                                                                   ]                                                       }                                           ],                      *   "needToActivateCertificate": true                               }                   ],      *   "availablePayments":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "maxSum": 0,                      *   "order": 0,                      *   "walletInfos":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "maxSum": 0,                                      *   "canHoldMoney": true                                                       }                                           ]                               }                   ],      *   "validationWarnings":          [          *   "string"                   ],      *   "Warnings":          [          *   {                  *   "Code": "string",                      *   "ErrorCode": "string",                      *   "Message": "string"                               }                   ],      *   "loyaltyTrace": "string"       }`
