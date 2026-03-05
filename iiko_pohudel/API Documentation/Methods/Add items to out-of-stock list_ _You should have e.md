[](#tag/Menu/paths/~1api~11~1stop_lists~1add/post)Add items to out-of-stock list. (You should have extra rights to use this method).
------------------------------------------------------------------------------------------------------------------------------------

> Allowed from version `8.6.1`.

> Restriction group: `Data: changing stoplists`.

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

Terminal group ID.

Can be obtained by `/api/1/terminal_groups` operation.

items

required

Array of objects ( )

Items for adding to out-of-stock list.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/stop\_lists/add

https://api-ru.iiko.services/api/1/stop\_lists/add

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "items":          [          *   {                  *   "productId": "dcd53ddb-8104-4e48-8cc0-5df1088c6113",                      *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658",                      *   "balance": 0                               }                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c"       }`
