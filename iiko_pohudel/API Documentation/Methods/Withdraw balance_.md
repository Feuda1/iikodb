[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1wallet~1chargeoff/post)Withdraw balance.
---------------------------------------------------------------------------------------------------

Withdraw customer balance.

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

customerId

string <uuid>

Customer id.

walletId

string <uuid>

Wallet id.

sum

number <double>

Sum of balance change. Must be possible.

comment

string

Comment. Can be null.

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

post/api/1/loyalty/iiko/customer/wallet/chargeoff

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/wallet/chargeoff

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "customerId": "87d8e330-2878-4742-a86f-dbbb3bf522ac",      *   "walletId": "0ecad4a2-3549-43fb-807e-9ff033247480",      *   "sum": 0,      *   "comment": "string",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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
