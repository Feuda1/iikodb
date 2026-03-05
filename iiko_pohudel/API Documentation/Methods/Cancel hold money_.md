[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1wallet~1cancel_hold/post)Cancel hold money.
------------------------------------------------------------------------------------------------------

Cancel holding transaction that created earlier.

> Restriction group: `Loyalty: wallets`.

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

transactionId

required

string <uuid>

Transaction id.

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

post/api/1/loyalty/iiko/customer/wallet/cancel\_hold

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/wallet/cancel\_hold

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "transactionId": "75906707-8c31-479c-b354-aa805c4cefbc",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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
