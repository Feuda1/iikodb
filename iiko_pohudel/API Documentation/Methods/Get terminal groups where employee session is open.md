[](#tag/Employees/paths/~1api~11~1employees~1shifts~1by_courier/post)Get terminal groups where employee session is opened.
--------------------------------------------------------------------------------------------------------------------------

> Restriction group: `Employees: shifts`.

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

employeeId

required

string <uuid>

### Responses

**200**

Success

##### Response Schema: application/json

terminalGroupIds

required

Array of strings <uuid>

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/employees/shifts/by\_courier

https://api-ru.iiko.services/api/1/employees/shifts/by\_courier

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "employeeId": "b0e78c8f-8c8b-4410-8293-9239e39d9e17"       }`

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

`  {  *   "terminalGroupIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`
