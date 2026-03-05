[](#tag/Discounts-and-promotions/paths/~1api~11~1loyalty~1iiko~1coupons~1info/post)Get coupon info.
---------------------------------------------------------------------------------------------------

Get information about the specified coupon.

> Restriction group: `Loyalty: coupons`.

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

number

required

string

Number. Can be null.

series

string

Series. Can be null.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

couponInfo

Array of objects ( )

Coupon info.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/coupons/info

https://api-ru.iiko.services/api/1/loyalty/iiko/coupons/info

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "number": "string",      *   "series": "string",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "couponInfo":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "number": "string",                      *   "seriesName": "string",                      *   "seriesId": "9a4d45ee-59e9-44a5-8e84-1878a49320e7",                      *   "whenActivated": "2019-08-24 14:15:22.123",                      *   "isDeleted": true                               }                   ]       }`
