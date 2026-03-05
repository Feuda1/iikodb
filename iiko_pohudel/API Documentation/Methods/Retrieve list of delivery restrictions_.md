[](#tag/Delivery-restrictions/paths/~1api~11~1delivery_restrictions/post)Retrieve list of delivery restrictions.
----------------------------------------------------------------------------------------------------------------

> Allowed from version `6.4.16`.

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

##### Request Body schema: application/json

organizationIds

required

Array of strings <uuid>

Organizations IDs which delivery restrictions have to be returned.

Can be obtained by `/api/1/organizations` operation.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

deliveryRestrictions

required

Array of objects ( )

Delivery restrictions.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/delivery\_restrictions

https://api-ru.iiko.services/api/1/delivery\_restrictions

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "deliveryRestrictions":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "deliveryGeocodeServiceType": 1,                      *   "deliveryRegionsMapUrl": "string",                      *   "defaultDeliveryDurationInMinutes": 0,                      *   "defaultSelfServiceDurationInMinutes": 0,                      *   "useSameDeliveryDuration": true,                      *   "useSameMinSum": true,                      *   "defaultMinSum": 0,                      *   "useSameWorkTimeInterval": true,                      *   "defaultFrom": 0,                      *   "defaultTo": 0,                      *   "useSameRestrictionsOnAllWeek": true,                      *   "restrictions":                          [                          *   {                                  *   "minSum": 0,                                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                                      *   "zone": "string",                                      *   "weekMap": 0,                                      *   "from": 0,                                      *   "to": 0,                                      *   "priority": 0,                                      *   "deliveryDurationInMinutes": 0,                                      *   "deliveryServiceProductId": "bec293df-bc69-4f86-be1b-fcd5fad92dfb"                                                       }                                           ],                      *   "deliveryZones":                          [                          *   {                                  *   "name": "string",                                      *   "coordinates":                                          [                                          *   {                                                  *   "latitude": 0,                                                      *   "longitude": 0                                                                               }                                                                   ],                                      *   "addresses":                                          [                                          *   {                                                  *   "streetId": "16db97c5-c378-48d9-96c7-4c412955c014",                                                      *   "postcode": "string",                                                      *   "houses":                                                          {                                                          *   "type": 0,                                                              *   "startingNumber": 0,                                                              *   "maxNumber": 0,                                                              *   "isUnlimitedRange": true,                                                              *   "specificNumbers":                                                                  [                                                                  *   "string"                                                                                                       ]                                                                                           }                                                                               }                                                                   ]                                                       }                                           ],                      *   "rejectOnGeocodingError": true,                      *   "addDeliveryServiceCost": true,                      *   "useSameDeliveryServiceProduct": true,                      *   "defaultDeliveryServiceProductId": "cc625c75-d360-4132-b4bc-0280116f2a3f",                      *   "useExternalAssignationService": true,                      *   "frontTrustsCallCenterCheck": true,                      *   "externalAssignationServiceUrl": "string",                      *   "requireExactAddressForGeocoding": true,                      *   "zonesMode": 0,                      *   "autoAssignExternalDeliveries": true,                      *   "actionOnValidationRejection": 1                               }                   ]       }`
