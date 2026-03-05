[](#tag/Addresses/paths/~1api~11~1cities/post)Cities.
-----------------------------------------------------

> Restriction group: `Data: geo`.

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

IDs of organizations that require data return.

Can be obtained by `/api/1/organizations` operation.

includeDeleted

boolean

Include deleted cities in response.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

cities

required

Array of objects ( )

List of cities.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/cities

https://api-ru.iiko.services/api/1/cities

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "includeDeleted": false       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "cities":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "name": "string",                                      *   "externalRevision": 0,                                      *   "isDeleted": true,                                      *   "classifierId": "string",                                      *   "additionalInfo": "string"                                                       }                                           ]                               }                   ]       }`
