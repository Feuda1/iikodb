[](#tag/Marketing-sources/paths/~1api~11~1marketing_sources/post)Marketing sources.
-----------------------------------------------------------------------------------

> Allowed from version `7.2.5`.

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

Organizations IDs which marketing sources have to be returned.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

marketingSources

required

Array of objects ( )

List of marketing sources.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/marketing\_sources

https://api-ru.iiko.services/api/1/marketing\_sources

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "marketingSources":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "name": "string",                      *   "externalRevision": 0,                      *   "isDeleted": true,                      *   "attachedSources":                          [                          *   "string"                                           ]                               }                   ]       }`
