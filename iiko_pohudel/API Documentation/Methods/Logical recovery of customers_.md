[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1restore_customers/post)Logical recovery of customers.
------------------------------------------------------------------------------------------------------

Removing deletion flags for customers.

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

customerIds

required

Array of strings <uuid>

Customer IDs to recover.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

total

integer <int32>

Number of unique customer IDs.

restored

integer <int32>

Number of restored customers.

notFound

integer <int32>

Number of unfound customers.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/restore\_customers

https://api-ru.iiko.services/api/1/loyalty/iiko/restore\_customers

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "customerIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "total": 0,      *   "restored": 0,      *   "notFound": 0       }`
