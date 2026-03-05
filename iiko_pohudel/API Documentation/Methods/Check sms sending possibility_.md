[](#tag/Messages/paths/~1api~11~1loyalty~1iiko~1check_sms_sending_possibility/post)Check sms sending possibility.
-----------------------------------------------------------------------------------------------------------------

Check sms sending possibility before send sms message.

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

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

status

integer <int32>

Enum: 0 1 2 3

Notification sending capability check status.

availableSmsCount

integer <int32> Nullable

Available sms count.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/check\_sms\_sending\_possibility

https://api-ru.iiko.services/api/1/loyalty/iiko/check\_sms\_sending\_possibility

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "status": 0,      *   "availableSmsCount": 0       }`
