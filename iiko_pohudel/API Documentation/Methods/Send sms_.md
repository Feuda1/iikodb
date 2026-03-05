[](#tag/Messages/paths/~1api~11~1loyalty~1iiko~1message~1send_sms/post)Send sms.
--------------------------------------------------------------------------------

Send sms message to specified phone number. Sending proceed according iikoCard organization's settings.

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

phone

required

string

Customer's phone number. Can be null.

text

required

string

Message text. Can be null.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

smsId

string <uuid>

Sms id.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/message/send\_sms

https://api-ru.iiko.services/api/1/loyalty/iiko/message/send\_sms

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "phone": "string",      *   "text": "string",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "smsId": "1459deed-8153-487b-a230-9528d5e2bb88"       }`
