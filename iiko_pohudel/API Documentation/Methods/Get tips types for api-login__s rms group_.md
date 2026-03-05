[](#tag/Dictionaries/paths/~1api~11~1tips_types/post)Get tips types for api-login\`s rms group.
-----------------------------------------------------------------------------------------------

> Allowed from version `7.7.4`.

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

tipsTypes

required

Array of objects ( )

List of tips types for rms group.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/tips\_types

https://api-ru.iiko.services/api/1/tips\_types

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "tipsTypes":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "organizationIds":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "orderServiceTypes":                          [                          *   "Common"                                           ],                      *   "paymentTypesIds":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ]                               }                   ]       }`
