[](#tag/Customers/paths/~1api~11~1loyalty~1iiko~1customer~1info/post)Get customer info.
---------------------------------------------------------------------------------------

Get customer info by specified criterion.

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

phone

string

Customer phone number.

type

required

string

phone

phone

cardTrack

cardNumber

email

id

organizationId

string <uuid>

Organization id.

### Responses

**200**

Success

##### Response Schema: application/json

id

string <uuid>

Guest id.

referrerId

string <uuid> Nullable

Guest referrer id.

name

string

Guest name. Can be null.

surname

string

Guest surname. Can be null.

middleName

string

Guest middle name. Can be null.

comment

string

Guest comment. Can be null.

phone

string

Main customer's phone. Can be null.

cultureName

string

Guest culture name. Can be null.

birthday

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Guest birthday.

email

string

Guest email. Can be null.

sex

integer <int32>

Enum: 0 1 2

Sex.  
0 - not specified,  
1 - male,  
2 - female.

consentStatus

integer <int32>

Enum: 0 1 2

Guest consent status.  
0 - unknown,  
1 - given,  
2 - revoked.

anonymized

boolean

Guest anonymized.

cards

Array of objects ( )

Customer's cards.

categories

Array of objects ( )

Customer categories.

walletBalances

Array of objects ( )

Customer's user wallets. Contains bonus balances of different loyalty programs.

userData

string

Technical user data, customizable by restaurateur. Can be null.

shouldReceivePromoActionsInfo

boolean Nullable

Customer get promo messages (email, sms). If null - unknown.

shouldReceiveLoyaltyInfo

boolean Nullable

Guest should receive loyalty info.

shouldReceiveOrderStatusInfo

boolean Nullable

Guest should receive order status info.

personalDataConsentFrom

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Guest personal data consent from.

personalDataConsentTo

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Guest personal data consent to.

personalDataProcessingFrom

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Guest personal data processing from.

personalDataProcessingTo

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Guest personal data processing to.

isDeleted

boolean Nullable

Customer marked as deleted.

whenRegistered

string <yyyy-MM-dd HH:mm:ss.fff>

Registration date.

lastProcessedOrderDate

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

Last order date.

firstOrderDate

string <yyyy-MM-dd HH:mm:ss.fff> Nullable

First order date.

lastVisitedOrganizationId

string <uuid> Nullable

Guest last visited organization id.

registrationOrganizationId

string <uuid> Nullable

Guest registration organization id.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/loyalty/iiko/customer/info

https://api-ru.iiko.services/api/1/loyalty/iiko/customer/info

### Request samples

*   Payload

Content type

application/json

Example

phone

phone

cardTrack

cardNumber

email

id

Copy

Expand all Collapse all

`  {  *   "phone": "string",      *   "type": "phone",      *   "organizationId": "7bc05553-4b68-44e8-b7bc-37be63c6d9e9"       }`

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

`  {  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",      *   "referrerId": "23ef66d0-7f25-4763-b652-182b2f24d19f",      *   "name": "string",      *   "surname": "string",      *   "middleName": "string",      *   "comment": "string",      *   "phone": "string",      *   "cultureName": "string",      *   "birthday": "2019-08-24 14:15:22.123",      *   "email": "string",      *   "sex": 0,      *   "consentStatus": 0,      *   "anonymized": true,      *   "cards":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "track": "string",                      *   "number": "string",                      *   "validToDate": "2019-08-24 14:15:22.123"                               }                   ],      *   "categories":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "isActive": true,                      *   "isDefaultForNewGuests": true                               }                   ],      *   "walletBalances":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "name": "string",                      *   "type": 0,                      *   "balance": 0                               }                   ],      *   "userData": "string",      *   "shouldReceivePromoActionsInfo": true,      *   "shouldReceiveLoyaltyInfo": true,      *   "shouldReceiveOrderStatusInfo": true,      *   "personalDataConsentFrom": "2019-08-24 14:15:22.123",      *   "personalDataConsentTo": "2019-08-24 14:15:22.123",      *   "personalDataProcessingFrom": "2019-08-24 14:15:22.123",      *   "personalDataProcessingTo": "2019-08-24 14:15:22.123",      *   "isDeleted": true,      *   "whenRegistered": "2019-08-24 14:15:22.123",      *   "lastProcessedOrderDate": "2019-08-24 14:15:22.123",      *   "firstOrderDate": "2019-08-24 14:15:22.123",      *   "lastVisitedOrganizationId": "ea58d5c1-9014-4261-8735-b9b08b542d62",      *   "registrationOrganizationId": "b31c5287-4d9e-40fb-9285-c2ddbee807ae"       }`
