[](#tag/Menu/paths/~1api~11~1combo~1calculate/post)Calculate combo price
------------------------------------------------------------------------

Make combo price calculation.

> Restriction group: `Loyalty: order calculate`.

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

items

required

Array of objects ( )

Items with modifiers included in combo.

organizationId

required

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

price

number <double>

Calculated price of combo item.

incorrectlyFilledGroups

Array of strings <uuid>

Ids of incorrectly filled groups. If not empty - price will be 0.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/combo/calculate

https://api-ru.iiko.services/api/1/combo/calculate

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "items":          [          *   {                  *   "type": "string",                      *   "amount": 0,                      *   "productSizeId": "b4513563-032a-4dbc-8894-4b05c402f7de",                      *   "comboInformation":                          {                          *   "comboId": "1fa22bdf-8ea5-4d3f-a6cf-3abb16e9aa74",                              *   "comboSourceId": "dd3c663c-f4a0-4960-be17-31d91758b3a4",                              *   "comboGroupId": "2cb9710d-2ed9-4514-8333-275a9727b4dd",                              *   "comboGroupName": "string"                                           },                      *   "comment": "string"                               }                   ],      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "price": 0,      *   "incorrectlyFilledGroups":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ]       }`
