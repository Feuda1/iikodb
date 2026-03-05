[](#tag/Organizations/paths/~1api~11~1organizations~1settings/post)Returns available to api-login user organizations specified settings.
----------------------------------------------------------------------------------------------------------------------------------------

> Restriction group: `Organizations: settings`.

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

organizationIds

Array of strings <uuid> Nullable

Organizations IDs which have to be returned. By default - all organizations from apiLogin.

includeDisabled

boolean

Attribute that shows that response contains disabled organizations.

parameters

Array of strings ( )

Items Enum: "PricesVatInclusive" "LoyaltyDiscountAffectsVat" "Version" "AddressFormatType" "IsAnonymousGuestsAllowed" "Name" "Country" "RestaurantAddress" "Latitude" "Longitude" "UseUaeAddressingSystem" "CountryPhoneCode" "MarketingSourceRequiredInDelivery" "DefaultDeliveryCityId" "DeliveryCityIds" "DeliveryServiceType" "DefaultCallCenterPaymentTypeId" "OrderItemCommentEnabled" "IsConfirmationEnabled" "ConfirmAllowedIntervalInMinutes" "AddressLookup" "UseBusinessHoursAndMapping" "DeliveryOrderPaymentSettings" "CurrencyIsoName"

Parameters of information to be present in response.

returnExternalData

Array of strings Nullable

External data keys that have to be returned.

### Responses

**200**

Success

##### Response Schema: application/json

correlationId

required

string <uuid>

Operation ID.

organizations

required

Array of objects ( )

List of organizations with specified settings.

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/1/organizations/settings

https://api-ru.iiko.services/api/1/organizations/settings

### Request samples

*   Payload

Content type

application/json

Copy

Expand all Collapse all

`  {  *   "organizationIds":          [          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                   ],      *   "includeDisabled": true,      *   "parameters":          [          *   "PricesVatInclusive"                   ],      *   "returnExternalData":          [          *   "string"                   ]       }`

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

`  {  *   "correlationId": "48fb4cd3-2ef6-4479-bea1-7c92721b988c",      *   "organizations":          [          *   {                  *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",                      *   "pricesVatInclusive": true,                      *   "loyaltyDiscountAffectsVat": true,                      *   "version": "string",                      *   "addressFormatType": "Legacy",                      *   "isAnonymousGuestsAllowed": true,                      *   "name": "string",                      *   "country": "string",                      *   "restaurantAddress": "string",                      *   "latitude": 0,                      *   "longitude": 0,                      *   "useUaeAddressingSystem": true,                      *   "countryPhoneCode": "string",                      *   "marketingSourceRequiredInDelivery": true,                      *   "defaultDeliveryCityId": "e2be3455-82f4-4410-94be-052ae0e91595",                      *   "deliveryCityIds":                          [                          *   "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                           ],                      *   "deliveryServiceType": "CourierOnly",                      *   "deliveryOrderPaymentSettings": "WhenOrderOnTheWay",                      *   "defaultCallCenterPaymentTypeId": "f67cea62-ffdf-4b3e-996c-2f82484770fc",                      *   "orderItemCommentEnabled": true,                      *   "isConfirmationEnabled": true,                      *   "confirmAllowedIntervalInMinutes": 0,                      *   "addressLookup":                          [                          *   "DaData"                                           ],                      *   "useBusinessHoursAndMapping": true,                      *   "currencyIsoName": "string",                      *   "externalData":                          [                          *   {                                  *   "key": "string",                                      *   "value": "string"                                                       }                                           ]                               }                   ]       }`
