[](#tag/Dictionaries/paths/~1api~11~1discounts/post)Discounts / surcharges.
---------------------------------------------------------------------------

> Restriction group: `Data: dictionaries`.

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

Organization IDs that require discounts return.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

discounts

required

Array of objects ( )

List of discounts/surcharges.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/discounts

https://api-ru.iiko.services/api/1/discounts

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "discounts":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "percent": 0,                                      *   "isCategorisedDiscount": true,                                      *   "productCategoryDiscounts":                                          [                                          *   {                                                  *   "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",                                                      *   "categoryName": "string",                                                      *   "percent": 0                                                                               }                                                                   ],                                      *   "comment": "string",                                      *   "canBeAppliedSelectively": true,                                      *   "minOrderSum": 0,                                      *   "mode": "Percent",                                      *   "sum": 0,                                      *   "canApplyByCardNumber": true,                                      *   "isManual": true,                                      *   "isCard": true,                                      *   "isAutomatic": true,                                      *   "isDeleted": true                                                       }                                           ]                               }                   ]       }`
