[](#tag/Authorization/paths/~1api~11~1access_token/post)Retrieve session key for API user.
------------------------------------------------------------------------------------------

##### header Parameters

Timeout

integer

Default: 15

Example: 10

Timeout in seconds.

##### Request Body schema: application/json

apiLogin

required

string

API key. It is set in iikoWeb.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

token

required

string

Authentication token. The standard token lifetime is 1 hour.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/access\_token

https://api-ru.iiko.services/api/1/access\_token

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "apiLogin": "string"       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "token": "string"       }`
