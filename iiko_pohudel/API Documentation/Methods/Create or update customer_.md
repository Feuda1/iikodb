[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1create_or_update/post)Create or update customer.
-----------------------------------------------------------------------------------------------------------

Create or update customer info by id or phone or card track.

> Restriction group: `Guests: creating`.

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

id

string <uuid> Nullable

Customer id.

phone

string

Customer phone. Can be null.

cardTrack

string

Card track. Required if cardNumber set. Can be null.

cardNumber

string

Card number. Required if cardTrack set. Can be null.

name

string

Customer name. Can be null.

middleName

string

Customer middle name. Can be null.

surName

string

Customer surname. Can be null.

birthday

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Customer birthday.

email

string

Customer email. Can be null.

sex

integer <int32>

Enum: 0 1 2

Customer sex.  
0 - not specified,  
1 - male,  
2 - female.

consentStatus

integer <int32>

Enum: 0 1 2

Customer consent status.  
0 - unknown,  
1 - given,  
2 - revoked.

shouldReceiveLoyaltyInfo

boolean Nullable

Customer get loyalty messages (email, sms). If the parameter is not specified for new customers, the value 'true' is used.

shouldReceivePromoActionsInfo

boolean Nullable

Customer get promo messages (email, sms). If the parameter is not specified for new customers, the value 'true' is used.

referrerId

string

Id for referrer guest. Null for old integrations, Guid.Empty - for referrer deletion. Can be null.

userData

string

Customer user data. Can be null.

isDeleted

boolean Nullable

Customer logical deletion flag.

organizationId

required

string <uuid>

Customer organization id.

### Responses

**200**

Success

##### Response Schema: application/json

id

string <uuid>

Customer id.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer/create\_or\_update

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/create\_or\_update

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",      *   "phone": "string",      *   "cardTrack": "string",      *   "cardNumber": "string",      *   "name": "string",      *   "middleName": "string",      *   "surName": "string",      *   "birthday": "2019-08-24 14:15:22.123",      *   "email": "string",      *   "sex": 0,      *   "consentStatus": 0,      *   "shouldReceiveLoyaltyInfo": true,      *   "shouldReceivePromoActionsInfo": true,      *   "referrerId": "string",      *   "userData": "string",      *   "isDeleted": true,      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"       }`
