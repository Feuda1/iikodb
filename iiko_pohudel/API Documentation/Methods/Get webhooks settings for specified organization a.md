[](#tag/Webhooks/paths/~1api~11~1webhooks~1settings/post)Get webhooks settings for specified organization and authorized API login.
-----------------------------------------------------------------------------------------------------------------------------------

> Restriction group: `Organizations: settings`.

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

Organization UOC Id.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

apiLoginName

required

string Nullable

Api login name.

webHooksUri

required

string Nullable

Webhook handler url.

authToken

string Nullable

Authorization token to pass to the webhook handler.

webHooksFilter

object Nullable

Webhooks filter.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/webhooks/settings

https://api-ru.iiko.services/api/1/webhooks/settings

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "apiLoginName": "string",      *   "webHooksUri": "string",      *   "authToken": "string",      *   "webHooksFilter":          {          *   "deliveryOrderFilter":                  {                  *   "orderStatuses":                          [                          *   "Unconfirmed"                                           ],                      *   "itemStatuses":                          [                          *   "Added"                                           ],                      *   "errors": true,                      *   "returnedExternalDataKeys":                          [                          *   "string"                                           ]                               },              *   "tableOrderFilter":                  {                  *   "orderStatuses":                          [                          *   "New"                                           ],                      *   "itemStatuses":                          [                          *   "Added"                                           ],                      *   "errors": true                               },              *   "reserveFilter":                  {                  *   "updates": true,                      *   "errors": true                               },              *   "stopListUpdateFilter":                  {                  *   "updates": true                               },              *   "personalShiftFilter":                  {                  *   "updates": true                               },              *   "nomenclatureUpdateFilter":                  {                  *   "updates": true                               },              *   "businessHoursAndMappingUpdateFilter":                  {                  *   "updates": true                               }                   }       }`
