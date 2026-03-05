[](#tag/Terminal-groups/paths/~1api~11~1terminal_groups~1awake/post)Awake terminal groups from sleep mode.
----------------------------------------------------------------------------------------------------------

> Restriction group: `Organizations: settings`.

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

successfullyProcessed

Array of strings <uuid> Nullable

Identifiers of successfully processed terminal groups.

failedProcessed

Array of strings <uuid> Nullable

Identifiers of terminal groups whose processing failed.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/terminal\_groups/awake

https://api-ru.iiko.services/api/1/terminal\_groups/awake

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "terminalGroupIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "successfullyProcessed":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "failedProcessed":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`
