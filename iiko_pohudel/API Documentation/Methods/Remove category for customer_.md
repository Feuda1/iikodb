[](#tag/Customer-categories/paths/~1api~11~1loyalty~1iiko~1customer_category~1remove/post)Remove category for customer.
-----------------------------------------------------------------------------------------------------------------------

Remove specified category for customer.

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

required

string <uuid>

Customer id.

categoryId

required

string <uuid>

Guest category id.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer\_category/remove

https://api-ru.iiko.services/api/1/loyalty/iiko/customer\_category/remove

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "customerId": "87d8e330-2878-4742-a86f-dbbb3bf522ac",      *   "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`{ }`
