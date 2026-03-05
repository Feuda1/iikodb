[](#tag/Employees/paths/~1api~11~1employees~1shift~1clockin/post)Open personal session.
---------------------------------------------------------------------------------------

> This method is a command. Use `api/1/commands/status` method to get the progress status.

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

organizationId

required

string <uuid>

Organization ID.

Can be obtained by `/api/1/organizations` operation.

terminalGroupId

required

string <uuid>

Delivery group ID.

Can be obtained by `/api/1/terminal_groups` operation.

employeeId

required

string <uuid>

Employee ID.

roleId

string <uuid> Nullable

Employee role ID.

Must be null if the restaurant doesn't use roles, otherwise not-null role must be specified.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

error

string Nullable

Error details.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/employees/shift/clockin

https://api-ru.iiko.services/api/1/employees/shift/clockin

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",      *   "employeeId": "b0e78c8f-8c8b-4410-8293-9239e39d9e17",      *   "roleId": "7382d58e-652a-4905-b7c9-bcca1e0e5391"       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "error": "string"       }`
