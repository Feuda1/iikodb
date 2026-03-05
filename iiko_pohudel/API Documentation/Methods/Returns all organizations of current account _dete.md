[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1available_organizations/post)Returns all organizations of current account (determined by Authorization request header) for which banquet/reserve booking are available.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> Allowed from version `7.1.5`.

> Restriction group: `Orders: preparing`.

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

Array of strings <uuid> Nullable

Organizations IDs which have to be returned. By default - all organizations from apiLogin.

Can be obtained by `/api/1/organizations` operation.

returnAdditionalInfo

boolean

A sign whether additional information about the organization should be returned (RMS version, country, restaurantAddress, etc.), or only minimal information should be returned (id and name).

includeDisabled

boolean

Attribute that shows that response contains disabled organizations.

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

post/api/1/reserve/available\_organizations

https://api-ru.iiko.services/api/1/reserve/available\_organizations

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "returnAdditionalInfo": true,      *   "includeDisabled": true,      *   "returnExternalData":          [          *   "string"                   ]       }`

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
