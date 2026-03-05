[](#tag/Dictionaries/paths/~1api~11~1removal_types/post)Removal types (reasons for deletion).
---------------------------------------------------------------------------------------------

> Allowed from version `7.5.3`.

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

Organizations ids which removal types needs to be returned.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

removalTypes

required

Array of objects ( )

List of removal types.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/removal\_types

https://api-ru.iiko.services/api/1/removal\_types

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "removalTypes":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "comment": "string",                      *   "canWriteoffToCafe": true,                      *   "canWriteoffToWaiter": true,                      *   "canWriteoffToUser": true,                      *   "reasonRequired": true,                      *   "manual": true,                      *   "isDeleted": true                               }                   ]       }`
