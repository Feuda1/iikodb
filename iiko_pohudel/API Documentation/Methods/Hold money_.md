[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1wallet~1hold/post)Hold money.
----------------------------------------------------------------------------------------

Hold customer's money in loyalty program. Payment will be process on POS during processing of an order.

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

string <uuid> Nullable

Predefined transaction id. Random if empty.

customerId

required

string <uuid>

Customer id.

walletId

required

string <uuid>

Wallet id.

sum

required

number <double>

Sum.

comment

string

Additional information about holding. Can be null.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

transactionId

string <uuid>

Holding money transaction id.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer/wallet/hold

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/wallet/hold

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "transactionId": "75906707-8c31-479c-b354-aa805c4cefbc",      *   "customerId": "87d8e330-2878-4742-a86f-dbbb3bf522ac",      *   "walletId": "0ecad4a2-3549-43fb-807e-9ff033247480",      *   "sum": 0,      *   "comment": "string",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "transactionId": "75906707-8c31-479c-b354-aa805c4cefbc"       }`
