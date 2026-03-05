[](#tag/Menu/paths/~1api~11~1stop_lists~1check/post)Check items in out-of-stock list.
-------------------------------------------------------------------------------------

> Restriction group: `Orders: creating`.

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

Front group ID the order must be sent to.

Can be obtained by `/api/1/terminal_groups` operation.

items

required

Array of objects ( )

Order items.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

rejectedItems

Array of objects ( ) Nullable

Set of items in out-of-stock list.

If null, none of requested items are in out-of-stock list.

> Present in response only if **not null**.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/stop\_lists/check

https://api-ru.iiko.services/api/1/stop\_lists/check

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "items":          [          *   {                  *   "type": "string",                      *   "amount": 0,                      *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                      *   "comboInformation":                          {                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                              *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                              *   "comboGroupName": "string"                                           },                      *   "comment": "string"                               }                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "rejectedItems":          [          *   {                  *   "balance": 0,                      *   "productId": "dcd53ddb-8104-4e48-8cc0-5df1088c6113",                      *   "sizeId": null,                      *   "sku": "string",                      *   "dateAdd": "2019-08-24 14:15:22.123"                               }                   ]       }`
