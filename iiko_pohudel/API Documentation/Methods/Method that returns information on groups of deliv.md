[](#tag/Terminal-groups/paths/~1api~11~1terminal_groups/post)Method that returns information on groups of delivery terminals.
-----------------------------------------------------------------------------------------------------------------------------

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

Organizations IDs for which information is requested.

Can be obtained by `/api/1/organizations` operation.

includeDisabled

boolean Nullable

Attribute that shows that response contains disabled terminal groups.

returnExternalData

Array of strings Nullable

External data keys that have to be returned.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

terminalGroups

required

Array of objects ( )

List of terminal groups broken down by organizations.

terminalGroupsInSleep

required

Array of objects ( )

Terminal groups are in sleep mode because they are not active.

Can be awakened by `/api/1/terminal_groups/awake` operation.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/terminal\_groups

https://api-ru.iiko.services/api/1/terminal\_groups

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "includeDisabled": true,      *   "returnExternalData":          [          *   "string"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "terminalGroups":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                                      *   "name": "string",                                      *   "address": "string",                                      *   "timeZone": "string",                                      *   "externalData":                                          [                                          *   {                                                  *   "key": "string",                                                      *   "value": "string"                                                                               }                                                                   ],                                      *   "posVersion": "string"                                                       }                                           ]                               }                   ],      *   "terminalGroupsInSleep":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                                      *   "name": "string",                                      *   "address": "string",                                      *   "timeZone": "string",                                      *   "externalData":                                          [                                          *   {                                                  *   "key": "string",                                                      *   "value": "string"                                                                               }                                                                   ],                                      *   "posVersion": "string"                                                       }                                           ]                               }                   ]       }`
