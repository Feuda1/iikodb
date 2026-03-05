[](#tag/Report/paths/~1api~11~1loyalty~1iiko~1customer~1transactions~1by_date/post)Get transaction report by period.
--------------------------------------------------------------------------------------------------------------------

Get transaction report for specified customer by provided date range.

> Restriction group: `Guests: info`.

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

dateFrom

required

string <yyyy-MM-dd HH:mm:ss.fff>

Report since date in UTC. Included.

dateTo

required

string <yyyy-MM-dd HH:mm:ss.fff>

Report till date in UTC. Included.

pageNumber

required

integer <int32>

Page number. Zero based. Previous pages will be skipped.

pageSize

required

integer <int32>

Page size. Ignored if more than max page size on server.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

transactions

Array of objects ( )

Transactions.

pageSize

integer <int32>

Page size.

pageNumber

integer <int32>

Page number. Zero based.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer/transactions/by\_date

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/transactions/by\_date

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "customerId": "87d8e330-2878-4742-a86f-dbbb3bf522ac",      *   "dateFrom": "2019-08-24 14:15:22.123",      *   "dateTo": "2019-08-24 14:15:22.123",      *   "pageNumber": 0,      *   "pageSize": 0,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "transactions":          [          *   {                  *   "apiClientLogin": "string",                      *   "balanceAfter": 0,                      *   "balanceBefore": 0,                      *   "blockReason": "string",                      *   "certificate":                          {                          *   "number": "string",                              *   "series": "string",                              *   "statusName": "string",                              *   "typeName": "string"                                           },                      *   "comment": "string",                      *   "counteragent": "string",                      *   "counteragentType": 0,                      *   "counteragentTypeName": "string",                      *   "coupon":                          {                          *   "number": "string",                              *   "series": "string"                                           },                      *   "emitentName": "string",                      *   "loyaltyUser": "string",                      *   "marketingCampaignId": "036d269d-6aeb-4d28-85ba-5b4cac8d3195",                      *   "nominal": 0,                      *   "orderNumber": 0,                      *   "orderSum": 0,                      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9",                      *   "posBalanceBefore": 0,                      *   "programId": "bc59f66b-913a-48ec-ae2b-7ee29d7bcfbb",                      *   "sum": 0,                      *   "type": 0,                      *   "typeName": "string",                      *   "walletId": "0ecad4a2-3549-43fb-807e-9ff033247480",                      *   "whenCreated": "2019-08-24T14:15:22Z",                      *   "whenCreatedOrder": "2019-08-24T14:15:22Z",                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "isDelivery": true,                      *   "isIgnored": true,                      *   "posOrderId": "86cbd116-857f-422c-82a5-e25519f9ed3d",                      *   "revision": 0,                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b"                               }                   ],      *   "pageSize": 0,      *   "pageNumber": 0       }`

Redoc.init('/api-docs/docs', JSON.parse('{"untrustedSpec":false,"hideHostname":false,"hideDownloadButton":false,"expandResponses":"200","requiredPropsFirst":false,"noAutoAuth":false,"pathInMiddlePanel":false,"hideLoading":false,"nativeScrollbars":false,"disableSearch":false,"onlyRequiredInSamples":false,"sortPropsAlphabetically":false}'), document.getElementById('redoc-container'))