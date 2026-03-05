[](#tag/Menu/paths/~1api~11~1stop_lists/post)Out-of-stock items.
----------------------------------------------------------------

> Restriction group: `Data: stoplists`.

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

Organizations for which out-of-stock lists will be requested.

Can be obtained by `/api/1/organizations` operation.

returnSize

boolean

Flag indicating the need to return the sizes of the dish.

terminalGroupsIds

Array of strings <uuid> Nullable

List of terminal groups for which you need to get out-of-stock lists.

Can be obtained by `/api/1/terminal_groups` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

terminalGroupStopLists

required

Array of objects ( )

Set of out-of-stock lists

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/stop\_lists

https://api-ru.iiko.services/api/1/stop\_lists

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "returnSize": false,      *   "terminalGroupsIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "terminalGroupStopLists":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                                      *   "items":                                          [                                          *   {                                                  *   "balance": 0,                                                      *   "productId": "dcd53ddb-8104-4e48-8cc0-5df1088c6113",                                                      *   "sizeId": null,                                                      *   "sku": "string",                                                      *   "dateAdd": "2019-08-24 14:15:22.123"                                                                               }                                                                   ]                                                       }                                           ]                               }                   ]       }`
