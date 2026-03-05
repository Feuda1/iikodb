[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1get_counters/post)Get counters.
--------------------------------------------------------------------------------

Get customer orders count and sum for different period.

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

guestIds

Array of strings <uuid>

Guest ids.

periods

Array of integers <int32> ( )

Items Enum: 0 1 2 3 4 5 6 7 8 9 10 11 12

Periods.

metrics

Array of integers <int32> ( )

Items Enum: 0 1 2 3

Metrics.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

counters

Array of objects ( )

Counters.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/get\_counters

https://api-ru.iiko.services/api/1/loyalty/iiko/get\_counters

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "guestIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "periods":          [          *   0                   ],      *   "metrics":          [          *   0                   ],      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "counters":          [          *   {                  *   "guestId": "db7efe8f-f9c5-48b1-ba1e-30c39617b97d",                      *   "period": 0,                      *   "metric": 0,                      *   "value": 0                               }                   ]       }`
