[](#tag/Discounts-and-promotions/paths/~1api~11~1loyalty~1iiko~1coupons~1by_series/post)Get non-activated coupons
-----------------------------------------------------------------------------------------------------------------

Get list of non-activated coupons.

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

series

required

string

Series. Can be null.

pageSize

integer <int32>

Page size.

page

integer <int32>

Page.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

notActivatedCoupon

Array of objects ( )

Not activated coupon.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/coupons/by\_series

https://api-ru.iiko.services/api/1/loyalty/iiko/coupons/by\_series

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "series": "string",      *   "pageSize": 0,      *   "page": 0,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "notActivatedCoupon":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "number": "string",                      *   "seriesName": "string",                      *   "seriesId": "9a4d45ee-59e9-44a5-8e84-1878a49320e7"                               }                   ]       }`
