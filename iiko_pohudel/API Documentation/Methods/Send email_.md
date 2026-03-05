[](#tag/Messages/paths/~1api~11~1loyalty~1iiko~1message~1send_email/post)Send email.
------------------------------------------------------------------------------------

Send email message to specified email address. Sending proceed according iikoCard organization's settings.

> Restriction group: `Loyalty: messages`.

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

receiver

required

string

Email address. Can be null.

subject

required

string

Message subject. Can be null.

body

required

string

Message body. Can be null.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/message/send\_email

https://api-ru.iiko.services/api/1/loyalty/iiko/message/send\_email

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "receiver": "string",      *   "subject": "string",      *   "body": "string",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`{ }`
