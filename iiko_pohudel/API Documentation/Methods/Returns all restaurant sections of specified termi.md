[](#tag/Banquetsreserves/paths/~1api~11~1reserve~1available_restaurant_sections/post)Returns all restaurant sections of specified terminal groups, for which banquet/reserve booking are available.
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> Allowed from version `7.1.5`.

> Restriction group: `Orders: preparing`.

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

terminalGroupIds

required

Array of strings <uuid>

Collection of terminal group ID.

Can be obtained by `/api/1/terminal_groups` operation.

returnSchema

boolean

Indicates whether table layout information should be returned...

revision

integer <int64> Nullable

Last modified time after.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

restaurantSections

required

Array of objects ( )

Restaurant sections.

revision

required

integer <int64>

Items list revision.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/reserve/available\_restaurant\_sections

https://api-ru.iiko.services/api/1/reserve/available\_restaurant\_sections

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "terminalGroupIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "returnSchema": true,      *   "revision": 0       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "restaurantSections":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "terminalGroupId": "4fab19a5-203c-4bf5-94eb-f572aa8b117b",                      *   "name": "string",                      *   "tables":                          [                          *   {                                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                                      *   "number": 0,                                      *   "name": "string",                                      *   "seatingCapacity": 0,                                      *   "revision": 0,                                      *   "isDeleted": true,                                      *   "posId": "7f542382-3a91-4db8-938e-e9f86b88057c"                                                       }                                           ],                      *   "schema":                          {                          *   "width": 0,                              *   "height": 0,                              *   "markElements":                                  [                                  *   {                                          *   "text": "string",                                              *   "font":                                                  {                                                  *   "fontFamily": "string",                                                      *   "size": 0,                                                      *   "fontStyle": "Regular"                                                                               },                                              *   "color":                                                  {                                                  *   "a": 0,                                                      *   "r": 0,                                                      *   "g": 0,                                                      *   "b": 0                                                                               },                                              *   "x": 0,                                              *   "y": 0,                                              *   "z": 0,                                              *   "angle": 0,                                              *   "width": 0,                                              *   "height": 0                                                                   }                                                       ],                              *   "tableElements":                                  [                                  *   {                                          *   "tableId": "073fbfcb-cd05-4203-be18-a1ce6f8e4d2d",                                              *   "x": 0,                                              *   "y": 0,                                              *   "z": 0,                                              *   "angle": 0,                                              *   "width": 0,                                              *   "height": 0                                                                   }                                                       ],                              *   "rectangleElements":                                  [                                  *   {                                          *   "color":                                                  {                                                  *   "a": 0,                                                      *   "r": 0,                                                      *   "g": 0,                                                      *   "b": 0                                                                               },                                              *   "x": 0,                                              *   "y": 0,                                              *   "z": 0,                                              *   "angle": 0,                                              *   "width": 0,                                              *   "height": 0                                                                   }                                                       ],                              *   "ellipseElements":                                  [                                  *   {                                          *   "color":                                                  {                                                  *   "a": 0,                                                      *   "r": 0,                                                      *   "g": 0,                                                      *   "b": 0                                                                               },                                              *   "x": 0,                                              *   "y": 0,                                              *   "z": 0,                                              *   "angle": 0,                                              *   "width": 0,                                              *   "height": 0                                                                   }                                                       ],                              *   "revision": 0,                              *   "isDeleted": true                                           }                               }                   ],      *   "revision": 0       }`
