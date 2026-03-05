[](#tag/Addresses/paths/~1api~11~1streets~1by_city/post)Streets by city.
------------------------------------------------------------------------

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

organizationId

required

string <uuid>

Organization ID details of which have to be returned.

Can be obtained by `/api/1/organizations` operation.

cityId

required

string <uuid>

City ID.

includeDeleted

boolean

Include deleted streets in response.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

streets

required

Array of objects ( )

List of streets.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/streets/by\_city

https://api-ru.iiko.services/api/1/streets/by\_city

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "cityId": "c903c051-7337-48de-bbe0-bca96fcde3f4",      *   "includeDeleted": false       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "streets":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "externalRevision": 0,                      *   "classifierId": "string",                      *   "isDeleted": true                               }                   ]       }`
