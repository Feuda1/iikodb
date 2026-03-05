[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1restaurant_sections_workload/post)Returns all banquets/reserves for passed restaurant sections.
-------------------------------------------------------------------------------------------------------------------------------------------------

> Allowed from version `7.1.5`.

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

restaurantSectionIds

required

Array of strings <uuid>

Collection of restaurant section ID.

Can be obtained by `/api/1/reserve/available_restaurant_sections` operation.

dateFrom

required

string <yyyy-MM-dd HH:mm:ss.fff>

Estimated start time (Local for the terminal). Lower limit.

Order details are stored for 90 days.

dateTo

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Estimated start time (Local for the terminal). Upper limit.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

reserves

required

Array of objects ( )

Banquets/reserves.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/reserve/restaurant\_sections\_workload

https://api-ru.iiko.services/api/1/reserve/restaurant\_sections\_workload

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "restaurantSectionIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "dateFrom": "2019-08-24 14:15:22.123",      *   "dateTo": "2019-08-24 14:15:22.123"       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "reserves":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "tableIds":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "estimatedStartTime": "2019-08-24 14:15:22.123",                      *   "durationInMinutes": 0,                      *   "guestsCount": 0                               }                   ]       }`
