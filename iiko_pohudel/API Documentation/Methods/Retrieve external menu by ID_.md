[](#tag/Menu/paths/~1api~12~1menu~1by_id/post)Retrieve external menu by ID.
---------------------------------------------------------------------------

> Sourced from Web External menu.

> Restriction group: `Data: menu`.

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

externalMenuId

required

string

External menu id

Can be obtained by `api/2/menu` operation.

organizationIds

required

Array of strings <uuid>

Organization IDs.

Can be obtained by `/api/1/organizations` operation.

priceCategoryId

string Nullable

Price category id.

Can be obtained by `api/2/menu` operation.

version

integer <int32> Nullable

Version of the result data model.

language

string Nullable

Language of the external menu.

asyncMode

boolean

Deprecated

Async Mode.

startRevision

integer <int64> Nullable

Start revision.

### Responses

**200**

success response

##### Response Schema: application/json

One of

ExternalMenuV2ExternalMenuV3ExternalMenuV4

productCategories

Array of objects (ProductCategoryDto)

Product categories

customerTagGroups

Array of objects (CustomerTagGroup)

Customer tag groups

revision

integer Nullable

Menu revision

formatVersion

integer

Default: 2

Menu version

id

required

integer

ID of the external menu

name

string

Default: ""

External menu name

description

string Nullable

Default: ""

External menu description

buttonImageUrl

string Nullable

Link to image

intervals

Array of objects (IntervalDto)

Menu availability time intervals

itemCategories

required

Array of objects (ExternalMenuCategory)

comboCategories

required

Array of objects (ComboCategoryDto)

**400**

Bad Request

**401**

Unauthorized

**408**

Request Timeout

**500**

Server Error

post/api/2/menu/by\_id

https://api-ru.iiko.services/api/2/menu/by\_id

### Request samples

*   Payload

Content type

application/json

Example

Version 2 with prices from the menu

Version 2 with prices from the menu

Version 2 with price category

Version 3 with prices from the menu

Version 3 with price category

Copy

Expand all Collapse all

`  {  *   "externalMenuId": "15#3",      *   "organizationIds":          [          *   "706e5f4a-3efa-49f0-8f1c-15a6c1603e1f"                   ],      *   "version": 2       }`

### Response samples

*   200
*   400
*   401
*   408
*   500

Content type

application/json

Example

ExternalMenuV2

ExternalMenuV2

ExternalMenuV3

ExternalMenuV4

Copy

Expand all Collapse all

`  {  *   "productCategories":          [          *   {                  *   "id": "string",                      *   "name": "string",                      *   "isDeleted": false                               }                   ],      *   "customerTagGroups":          [          *   {                  *   "id": "string",                      *   "name": "string",                      *   "selectSeveralTags": false,                      *   "items":                          [                          *   {                                  *   "id": "string",                                      *   "name": "string"                                                       }                                           ]                               }                   ],      *   "revision": 0,      *   "formatVersion": 2,      *   "id": 0,      *   "name": "",      *   "description": "",      *   "buttonImageUrl": "string",      *   "intervals":          [          *   {                  *   "organizationId": "00000000-0000-0000-0000-000000000000",                      *   "fromTime": "09:00",                      *   "toTime": "23:00"                               }                   ],      *   "itemCategories":          [          *   {                  *   "id": "00000000-0000-0000-0000-000000000000",                      *   "name": "",                      *   "description": "",                      *   "buttonImageUrl": "[https://102922.selcdn.ru/ecomm/someimage.png](https://102922.selcdn.ru/ecomm/someimage.png)",                      *   "headerImageUrl": "string",                      *   "iikoGroupId": "00000000-0000-0000-0000-000000000000",                      *   "items":                          [                          *   {                                  *   "sku": "002345-35cm",                                      *   "name": "Chicken Parmegiano",                                      *   "description": "Delicate taste, juicy chicken fillet, mushrooms, Cheddar cheese and Mozzarella cheese, oregano, Parmegiano sauce",                                      *   "allergens":                                          [                                          *   {                                                  *   "id": "00000000-0000-0000-0000-000000000000",                                                      *   "code": "",                                                      *   "name": "",                                                      *   "isDeleted": "false"                                                                               }                                                                   ],                                      *   "tags":                                          [                                          *   {                                                  *   "id": "00000000-0000-0000-0000-000000000000",                                                      *   "name": ""                                                                               }                                                                   ],                                      *   "labels":                                          [                                          *   {                                                  *   "code": "",                                                      *   "name": ""                                                                               }                                                                   ],                                      *   "itemSizes":                                          [                                          *   {                                                  *   "sku": "",                                                      *   "sizeCode": "string",                                                      *   "sizeName": "string",                                                      *   "isDefault": false,                                                      *   "portionWeightGrams": "0.0",                                                      *   "itemModifierGroups":                                                          [                                                          *   {                                                                  *   "name": "",                                                                      *   "description": "",                                                                      *   "restrictions":                                                                          {                                                                          *   "minQuantity": 0,                                                                              *   "maxQuantity": 1,                                                                              *   "freeQuantity": 0,                                                                              *   "byDefault": "0",                                                                              *   "hideIfDefaultQuantity": false                                                                                                                   },                                                                      *   "items":                                                                          [                                                                          *   {                                                                                  *   "sku": "",                                                                                      *   "name": "",                                                                                      *   "description": "",                                                                                      *   "restrictions":                                                                                          [                                                                                          *   {                                                                                                  *   "minQuantity": 0,                                                                                                      *   "maxQuantity": 1,                                                                                                      *   "freeQuantity": 0,                                                                                                      *   "byDefault": "0",                                                                                                      *   "hideIfDefaultQuantity": false                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "allergenGroups":                                                                                          [                                                                                          *   {                                                                                                  *   "id": "00000000-0000-0000-0000-000000000000",                                                                                                      *   "code": "",                                                                                                      *   "name": "",                                                                                                      *   "isDeleted": "false"                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "nutritionPerHundredGrams":                                                                                          [                                                                                          *   {                                                                                                  *   "fats": 0,                                                                                                      *   "proteins": 0,                                                                                                      *   "carbs": 0,                                                                                                      *   "energy": 0,                                                                                                      *   "organizations":                                                                                                          [                                                                                                          *   "string"                                                                                                                                                                   ],                                                                                                      *   "saturatedFattyAcid": 0,                                                                                                      *   "salt": 0,                                                                                                      *   "sugar": 0                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "portionWeightGrams": "0.0",                                                                                      *   "tags":                                                                                          [                                                                                          *   {                                                                                                  *   "id": "00000000-0000-0000-0000-000000000000",                                                                                                      *   "name": ""                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "labels":                                                                                          [                                                                                          *   {                                                                                                  *   "code": "",                                                                                                      *   "name": ""                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "itemId": "",                                                                                      *   "isHidden": false,                                                                                      *   "prices":                                                                                          [                                                                                          *   {                                                                                                  *   "organizations":                                                                                                          [                                                                                                          *   "string"                                                                                                                                                                   ],                                                                                                      *   "price": "0",                                                                                                      *   "taxCategoryId": "7293cae9-1ff3-4c2d-8fef-c6490a737060"                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "position": 0,                                                                                      *   "independentQuantity": false,                                                                                      *   "productCategoryId": "string",                                                                                      *   "customerTagGroups":                                                                                          [                                                                                          *   {                                                                                                  *   "customerTagGroupId": "00000000-0000-0000-0000-000000000000",                                                                                                      *   "selectedTagIds":                                                                                                          [                                                                                                          *   null                                                                                                                                                                   ]                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "paymentSubject": "string",                                                                                      *   "outerEanCode": "string",                                                                                      *   "isMarked": false,                                                                                      *   "measureUnitType": "GRAM",                                                                                      *   "paymentSubjectCode": "string",                                                                                      *   "barcodes":                                                                                          [                                                                                          *   {                                                                                                  *   "barcode": "string",                                                                                                      *   "container": "string"                                                                                                                                                       }                                                                                                                                           ],                                                                                      *   "buttonImageUrl": "string"                                                                                                                               }                                                                                                                   ],                                                                      *   "canBeDivided": "false",                                                                      *   "itemGroupId": "00000000-0000-0000-0000-000000000000",                                                                      *   "isHidden": false,                                                                      *   "childModifiersHaveMinMaxRestrictions": false,                                                                      *   "sku": ""                                                                                                       }                                                                                           ],                                                      *   "sizeId": "00000000-0000-0000-0000-000000000000",                                                      *   "nutritionPerHundredGrams":                                                          [                                                          *   {                                                                  *   "fats": 0,                                                                      *   "proteins": 0,                                                                      *   "carbs": 0,                                                                      *   "energy": 0,                                                                      *   "organizations":                                                                          [                                                                          *   "string"                                                                                                                   ],                                                                      *   "saturatedFattyAcid": 0,                                                                      *   "salt": 0,                                                                      *   "sugar": 0                                                                                                       }                                                                                           ],                                                      *   "prices":                                                          [                                                          *   {                                                                  *   "organizations":                                                                          [                                                                          *   "string"                                                                                                                   ],                                                                      *   "price": "0",                                                                      *   "taxCategoryId": "7293cae9-1ff3-4c2d-8fef-c6490a737060"                                                                                                       }                                                                                           ],                                                      *   "nutritions":                                                          [                                                          *   {                                                                  *   "fats": 0,                                                                      *   "proteins": 0,                                                                      *   "carbs": 0,                                                                      *   "energy": 0,                                                                      *   "organizations":                                                                          [                                                                          *   "string"                                                                                                                   ],                                                                      *   "saturatedFattyAcid": 0,                                                                      *   "salt": 0,                                                                      *   "sugar": 0                                                                                                       }                                                                                           ],                                                      *   "isHidden": false,                                                      *   "measureUnitType": "GRAM",                                                      *   "buttonImageUrl": "[https://102922.selcdn.ru/ecomm/someimage.png](https://102922.selcdn.ru/ecomm/someimage.png)"                                                                               }                                                                   ],                                      *   "itemId": "00000000-0000-0000-0000-000000000000",                                      *   "modifierSchemaId": "00000000-0000-0000-0000-000000000000",                                      *   "taxCategory":                                          [                                          *   {                                                  *   "id": "string",                                                      *   "name": "string",                                                      *   "percentage": 0                                                                               }                                                                   ],                                      *   "modifierSchemaName": "string",                                      *   "type": "DISH",                                      *   "canBeDivided": "false",                                      *   "canSetOpenPrice": false,                                      *   "useBalanceForSell": false,                                      *   "measureUnit": "",                                      *   "productCategoryId": "00000000-0000-0000-0000-000000000000",                                      *   "customerTagGroups":                                          [                                          *   {                                                  *   "customerTagGroupId": "00000000-0000-0000-0000-000000000000",                                                      *   "selectedTagIds":                                                          [                                                          *   null                                                                                           ]                                                                               }                                                                   ],                                      *   "paymentSubject": "string",                                      *   "paymentSubjectCode": "string",                                      *   "outerEanCode": "string",                                      *   "isMarked": false,                                      *   "isHidden": false,                                      *   "barcodes":                                          [                                          *   {                                                  *   "barcode": "string",                                                      *   "container": "string"                                                                               }                                                                   ],                                      *   "orderItemType": "Product"                                                       }                                           ],                      *   "scheduleId": "00000000-0000-0000-0000-000000000000",                      *   "scheduleName": "string",                      *   "schedules":                          [                          *   {                                  *   "begin": "09:00",                                      *   "end": "23:00",                                      *   "daysOfWeek":                                          [                                          *   "monday"                                                                   ]                                                       }                                           ],                      *   "isHidden": false,                      *   "tags":                          [                          *   {                                  *   "id": "00000000-0000-0000-0000-000000000000",                                      *   "name": ""                                                       }                                           ],                      *   "labels":                          [                          *   {                                  *   "code": "",                                      *   "name": ""                                                       }                                           ]                               }                   ],      *   "comboCategories":          [          *   {                  *   "id": null,                      *   "name": "string",                      *   "combos":                          [                          *   {                                  *   "name": "string",                                      *   "price": "0",                                      *   "groups":                                          [                                          *   {                                                  *   "id": null,                                                      *   "name": "string",                                                      *   "isMainGroup": true,                                                      *   "items":                                                          [                                                          *   {                                                                  *   "itemId": "string",                                                                      *   "forbiddenModifiers":                                                                          [                                                                          *   null                                                                                                                   ],                                                                      *   "sizeId": "string",                                                                      *   "priceModificationAmount": 0,                                                                      *   "sizes":                                                                          [                                                                          *   {                                                                                  *   "comboSizeId": "4faadadb-c588-42a7-93f1-65a5a2eae80b",                                                                                      *   "sizeId": "f98600f7-1d0f-4a64-936e-93e133055658",                                                                                      *   "name": "",                                                                                      *   "shortName": "",                                                                                      *   "prices":                                                                                          [                                                                                          *   {                                                                                                  *   "organizations":                                                                                                          [                                                                                                          *   "string"                                                                                                                                                                   ],                                                                                                      *   "price": "0",                                                                                                      *   "taxCategoryId": "7293cae9-1ff3-4c2d-8fef-c6490a737060"                                                                                                                                                       }                                                                                                                                           ]                                                                                                                               }                                                                                                                   ]                                                                                                       }                                                                                           ],                                                      *   "skipStep": false                                                                               }                                                                   ],                                      *   "image":                                          [                                          *   {                                                  *   "url": "string",                                                      *   "hash": "string"                                                                               }                                                                   ],                                      *   "description": "",                                      *   "sizes":                                          [                                          *   {                                                  *   "name": "string",                                                      *   "id": "string",                                                      *   "buttonImage":                                                          {                                                          *   "url": "string",                                                              *   "hash": "string"                                                                                           },                                                      *   "shortName": "string"                                                                               }                                                                   ],                                      *   "priceStrategy": "{\"BY_COMPONENT\", \"FIXED\", \"CALCULATE\"}",                                      *   "startDate": "{\"2018-01-01T00:00:00+00:00\"}",                                      *   "expirationDate": "{\"2018-01-01T00:00:00+00:00\"}",                                      *   "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"                                                       }                                           ]                               }                   ]       }`
