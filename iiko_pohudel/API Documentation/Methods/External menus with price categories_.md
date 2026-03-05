[](#tag/Menu/paths/~1api~12~1menu/post)External menus with price categories.
----------------------------------------------------------------------------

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

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

externalMenus

Array of objects ( ) Nullable

External menu.

priceCategories

Array of objects ( ) Nullable

Price category.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/2/menu

https://api-ru.iiko.services/api/2/menu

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "externalMenus":          [          *   {                  *   "id": "string",                      *   "name": "string"                               }                   ],      *   "priceCategories":          [          *   {                  *   "id": "string",                      *   "name": "string"                               }                   ]       }`
