[](#tag/Terminal-groups/paths/~1api~11~1terminal_groups~1is_alive/post)Returns information on availability of group of terminals.
---------------------------------------------------------------------------------------------------------------------------------

> Restriction group: `POS: availability`.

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

string <uuid> Nullable

Deprecated

Organization ID. Deprecated, use "organizationIds".

organizationIds

Array of strings <uuid>

Organization IDs.

Can be obtained by `/api/1/organizations` operation.

terminalGroupIds

required

Array of strings <uuid>

List of terminal groups IDs.

Can be obtained by `/api/1/terminal_groups` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

isAliveStatus

required

Array of objects ( )

Availability attribute of each requested terminal.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/terminal\_groups/is\_alive

https://api-ru.iiko.services/api/1/terminal\_groups/is\_alive

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "terminalGroupIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "isAliveStatus":          [          *   {                  *   "isAlive": true,                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"                               }                   ]       }`
