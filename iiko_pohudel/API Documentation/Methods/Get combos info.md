[](#tag/Menu/paths/~1api~11~1combo/post)Get combos info
-------------------------------------------------------

Get all organization's combos.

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

extraData

boolean

Extra data.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

comboSpecifications

Array of objects ( )

Full combo's specifications.

comboCategories

Array of objects ( )

Combo's categories.

Warnings

Array of objects ( )

Warnings about errors, not blocking loyalty calculation.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/combo

https://api-ru.iiko.services/api/1/combo

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "extraData": true,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "comboSpecifications":          [          *   {                  *   "sourceActionId": "dbec69f1-f4e2-424c-ada3-e033c731a538",                      *   "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",                      *   "name": "string",                      *   "priceModificationType": 0,                      *   "priceModification": 0,                      *   "isActive": true,                      *   "startDate": "2019-08-24 14:15:22.123",                      *   "expirationDate": "2019-08-24 14:15:22.123",                      *   "lackingGroupsToSuggest": 0,                      *   "includeModifiers": true,                      *   "groups":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "isMainGroup": true,                                      *   "products":                                          [                                          *   {                                                  *   "productId": "dcd53ddb-8104-4e48-8cc0-5df1088c6113",                                                      *   "sizeName": "string",                                                      *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658",                                                      *   "forbiddenModifiers":                                                          [                                                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                                                           ],                                                      *   "priceModificationAmount": 0                                                                               }                                                                   ]                                                       }                                           ]                               }                   ],      *   "comboCategories":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string"                               }                   ],      *   "Warnings":          [          *   {                  *   "Code": "string",                      *   "ErrorCode": "string",                      *   "Message": "string"                               }                   ]       }`
