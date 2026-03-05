[](#tag/Customer-categories/paths/~1api~11~1loyalty~1iiko~1customer_category/post)Get customer categories.
----------------------------------------------------------------------------------------------------------

Get all organization's customer categories.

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

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

guestCategories

Array of objects ( )

Guest categories for organization.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer\_category

https://api-ru.iiko.services/api/1/loyalty/iiko/customer\_category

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

`  {  *   "guestCategories":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "isActive": true,                      *   "isDefaultForNewGuests": true                               }                   ]       }`
