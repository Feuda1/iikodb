[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1add_items/post)Add order items.
---------------------------------------------------------------------------------

Available only for banquets.

> Allowed from version `8.2.6`.

> This method is a command. Use `api/1/commands/status` method to get the progress status.

> Restriction group: `Orders: changing`.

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

reserveId

required

string <uuid>

Banquet ID.

organizationId

required

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

items

required

Array of objects ( )

Order items (may include ProductOrderItem or CompoundOrderItem).

combos

Array of objects ( ) Nullable

Combos.

> Allowed from version `7.6.1`.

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

post/api/1/reserve/add\_items

https://api-ru.iiko.services/api/1/reserve/add\_items

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "reserveId": "94045588-99d8-432a-bfb0-b4c7ebdf8d30",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "items":          [          *   {                  *   "type": "string",                      *   "amount": 0,                      *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                      *   "comboInformation":                          {                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                              *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                              *   "comboGroupName": "string"                                           },                      *   "comment": "string"                               }                   ],      *   "combos":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "amount": 0,                      *   "price": 0,                      *   "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",                      *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                      *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658"                               }                   ]       }`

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
