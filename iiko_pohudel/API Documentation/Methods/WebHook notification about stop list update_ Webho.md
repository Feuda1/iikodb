[](#tag/Webhooks/paths/iikoTransport.PublicApi.Contracts.WebHooks.StopListUpdateWebHookEventInfo/post)WebHook notification about stop list update. Webhook
----------------------------------------------------------------------------------------------------------------------------------------------------------

This notification is sent when a stop list is updated.

##### Request Body schema: application/json

Array ()

eventType

constant string 'StopListUpdate'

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

`  [  *   {          *   "eventType": "StopListUpdate",              *   "eventTime": "2019-08-24 14:15:22.123",              *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",              *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",              *   "eventInfo":                  {                  *   "terminalGroupsStopListsUpdates":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "isFull": true                                                       }                                           ]                               }                   }       ]`
