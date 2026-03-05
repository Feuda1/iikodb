[](#tag/Discounts-and-promotions/paths/~1api~11~1loyalty~1iiko~1manual_condition/post)Get manual conditions.
------------------------------------------------------------------------------------------------------------

Get all organization's manual conditions.

> Restriction group: `Loyalty: dictionaries`.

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

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

manualConditions

Array of objects ( )

Info about manual conditions.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/manual\_condition

https://api-ru.iiko.services/api/1/loyalty/iiko/manual\_condition

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "manualConditions":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "caption": "string",                      *   "isDynamicDiscount": true,                      *   "isApplicableOnCashierScreen": true                               }                   ]       }`
