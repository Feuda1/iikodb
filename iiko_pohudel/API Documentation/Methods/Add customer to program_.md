[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1program~1add/post)Add customer to program.
-----------------------------------------------------------------------------------------------------

Add new customer for program.

> Restriction group: `Guests: changing`.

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

customerId

string <uuid>

Customer id.

programId

string <uuid>

Program id.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

userWalletId

string <uuid>

User wallet id.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer/program/add

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/program/add

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "customerId": "87d8e330-2878-4742-a86f-dbbb3bf522ac",      *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "userWalletId": "b86f7cb1-314b-4d0f-a913-b80afb34c689"       }`
