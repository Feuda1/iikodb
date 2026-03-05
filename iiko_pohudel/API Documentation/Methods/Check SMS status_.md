[](#tag/Messages/paths/~1api~11~1loyalty~1iiko~1check_sms_status/post)Check SMS status.
---------------------------------------------------------------------------------------

Check the status of sending SMS messages.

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

smsIds

required

Array of strings <uuid>

Sms IDs for checking.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

statuses

required

Array of objects ( )

Information about the status of sending SMS.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/check\_sms\_status

https://api-ru.iiko.services/api/1/loyalty/iiko/check\_sms\_status

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "smsIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "statuses":          [          *   {                  *   "smsId": "1459deed-8153-487b-a230-9528d5e2bb88",                      *   "status": 0,                      *   "internalError": "string"                               }                   ]       }`
