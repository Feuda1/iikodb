[](#tag/Deprecated/paths/~1api~11~1organizations/get)Returns organizations available to api-login user. Deprecated
------------------------------------------------------------------------------------------------------------------

> Deprecated, use `POST api/1/organizations`.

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

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

organizations

required

Array of objects ( )

List of organizations.

Can be obtained by `/api/1/organizations` operation.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

get/api/1/organizations

https://api-ru.iiko.services/api/1/organizations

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "organizations":          [          *   {                  *   "responseType": "string",                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "code": "string",                      *   "externalData":                          [                          *   {                                  *   "key": "string",                                      *   "value": "string"                                                       }                                           ]                               }                   ]       }`
