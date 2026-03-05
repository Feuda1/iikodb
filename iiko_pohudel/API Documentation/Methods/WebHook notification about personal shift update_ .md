[](#tag/Webhooks/paths/iikoTransport.PublicApi.Contracts.WebHooks.PersonalShiftWebHookEventInfo/post)WebHook notification about personal shift update. Webhook
--------------------------------------------------------------------------------------------------------------------------------------------------------------

This notification is sent when a personal shift is updated.

##### Request Body schema: application/json

Array ()

eventType

constant string 'PersonalShift'

Event type.

eventTime

string <yyyy-MM-dd HH:mm:ss.fff>

Event date and time (UTC).

organizationId

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

correlationId

string <uuid>

Operation ID.

eventInfo

object

Event details.

### Responses

**200**

WebHook handler must return a 200 status to indicate that the data was received successfully

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  [  *   {          *   "eventType": "PersonalShift",              *   "eventTime": "2019-08-24 14:15:22.123",              *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",              *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",              *   "eventInfo":                  {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "roleId": "7382d58e-652a-4905-b7c9-bcca1e0e5391",                      *   "opened": true,                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b"                               }                   }       ]`
