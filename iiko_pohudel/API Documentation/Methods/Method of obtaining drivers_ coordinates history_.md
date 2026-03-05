[](#tag/Employees/paths/~1api~11~1employees~1couriers~1locations~1by_time_offset/post)Method of obtaining drivers' coordinates history.
---------------------------------------------------------------------------------------------------------------------------------------

> Restriction group: `Drivers: location`.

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

List of organizations for drivers coordinates of which will be retrieved.

offsetInSeconds

integer <int32> Nullable

Interval in seconds from current server time. If driver coordinates were recorded in server storage within interval: ("current server time" - _OffsetInSeconds_, "current server time"\], driver and their coordinates will be retrieved.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

courierLocations

required

Array of objects ( )

List of drivers' coordinates broken down by organizations.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/employees/couriers/locations/by\_time\_offset

https://api-ru.iiko.services/api/1/employees/couriers/locations/by\_time\_offset

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "offsetInSeconds": 0       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "courierLocations":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "courierId": "4ef18856-d747-4217-97a8-4e86491a8e20",                                      *   "locations":                                          [                                          *   {                                                  *   "latitude": 0,                                                      *   "longitude": 0,                                                      *   "serverTimestamp": 0                                                                               }                                                                   ]                                                       }                                           ]                               }                   ]       }`
