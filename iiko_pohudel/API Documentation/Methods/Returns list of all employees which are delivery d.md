[](#tag/Employees/paths/~1api~11~1employees~1couriers~1by_role/post)Returns list of all employees which are delivery drivers in specified restaurants, and checks whether each employee has passed role.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> Restriction group: `Drivers: dictionaries`.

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

List of organizations.

Can be obtained by `/api/1/organizations` operation.

rolesToCheck

required

Array of strings

Employee's roles for check. The short name of employee's position.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

employeesWithCheckRoles

required

Array of objects ( )

List of drivers.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/employees/couriers/by\_role

https://api-ru.iiko.services/api/1/employees/couriers/by\_role

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "rolesToCheck":          [          *   "string"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "employeesWithCheckRoles":          [          *   {                  *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "items":                          [                          *   {                                  *   "checkRolesResult":                                          [                                          *   {                                                  *   "checkedRoleCode": "string",                                                      *   "employeeHasRole": true                                                                               }                                                                   ],                                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "firstName": "string",                                      *   "middleName": "string",                                      *   "lastName": "string",                                      *   "displayName": "string",                                      *   "code": "string",                                      *   "isDeleted": true                                                       }                                           ]                               }                   ]       }`
