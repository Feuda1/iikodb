---
title: Настройкa внешнего типа оплаты
source: https://ru.iiko.help/articles/api-documentations/nastroyka-vneshnego-tipa-oplaty
publication: API Documentation
---

# Настройкa внешнего типа оплаты

### В данной статье будут описаны варианты настройки внешнего типа оплат и приведены важные моменты в части передачи значений ряда параметров.

### **Вариант** 1: Заказ полностью оплачивается на стороне агрегатора.

Агрегатор на своей стороне проводит полный расчет и отправляет гостю фискальный чек с признаком полного расчета

**Настройка типа оплаты в iiko:**

В офисном приложении iiko зайдите в раздел Розничные продажи → Типы оплат и нажмите кнопку Добавить.

![](_media/nastroyki-vneshnego-tipa-oplaty-2023-04-03.png)

В открывшемся окне Тип оплаты:

1. В поле Наименование введите «Яндекс.Еда».
2. В поле Тип выберите Банковские карты.
3. оставьте галочку Может принимать извне.
4. В выпадающем списке Проведение оплаты выберите Только внешний.
5. В поле Код введите код по вашему усмотрению (например, YCARD).
6. Если в разделе Платежная система доступен выпадающий список, выберите Внешняя. Также убедитесь, что в этом разделе не стоит галочка Является фискальным. Это поможет избежать двойной фискализации.
7. Нажмите Сохранить.

![](_media/nastroyki-vneshnego-tipa-oplaty-2023-04-03-1.png)

\

[+]
[Пример ТО из api](javascript:void(0))

[-]
[Пример ТО из api](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {            "id": "****",            "code": "CDSTT",            "name": "Яндекс Еда",            "comment": "",            "combinable": true,            "externalRevision": 172393,            "applicableMarketingCampaigns": [],            "isDeleted": false,           "printCheque": false,            "paymentProcessingType": "External",            "paymentTypeKind": "Card",            "terminalGroups": [                {                    "id": "***",                    "organizationId": "***",                    "name": "Доставка",                    "address": ""                }            ]        } ``` |
```

[+]
[Пример передачи платежа в api](javascript:void(0))

[-]
[Пример передачи платежа в api](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {     "organizationId": "****",                           "order": {         "phone": "+79123456789",         "DeliveryPoint":          {             "address":              {                 "Street":                  {                     //"name": "Вольная"                     //,                      "id": "736796c6-efe4-025b-0187-01564f3e4813"                 },                 "house": "1"             }         },         "customer": {             "id": "569efbbf-4adb-1f00-b838-39e1c4d4b15d",             "name": "TEST",             "surname": "TEST_TEST",             "comment": "COMMENT",             "birthdate": "2000-08-24 14:15:22.123",             "email": "1@mail.ru",             "shouldReceivePromoActionsInfo": true,             "gender": "NotSpecified"         },         "items": [             {             "productId": "ea235bfb-bc0b-446b-b0d5-356dc840ca75",             "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",             "type": "Product",             "amount": 1,             "price": 100             }         ],         "orderTypeId": "76067ea3-356f-eb93-9d14-1fa00d082c4e",         "comment": "Comment to order",               "payments": [             {                 "paymentTypeKind": "Card",                  "sum": 95,                  "paymentTypeId": "9eff7b43-4ca5-47bb-bc6a-2053fb80b7b2",                  "isProcessedExternally": true,                  "isFiscalizedExternally": false                        }         ]     },     "terminalGroupId": "7162fe36-2787-6fa3-0186-3a5cd5830064" } ``` |
```

[+]
[Пример фиксации скидок карда](javascript:void(0))

[-]
[Пример фиксации скидок карда](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {     "organizationId": "****",                           "order": {         "phone": "+79123456789",         "DeliveryPoint":          {             "address":              {                 "Street":                  {                     //"name": "Вольная"                     //,                      "id": "736796c6-efe4-025b-0187-01564f3e4813"                 },                 "house": "1"             }         },         "customer": {             "id": "569efbbf-4adb-1f00-b838-39e1c4d4b15d",             "name": "TEST",             "surname": "TEST_TEST",             "comment": "COMMENT",             "birthdate": "2000-08-24 14:15:22.123",             "email": "1@mail.ru",             "shouldReceivePromoActionsInfo": true,             "gender": "NotSpecified"         },         "items": [             {             "productId": "ea235bfb-bc0b-446b-b0d5-356dc840ca75",             "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",             "type": "Product",             "amount": 1,             "price": 100             }         ], "discountsInfo":  {     "discounts":      [         {         "programId": "03650000-6bec-ac1f-6180-08db2a0edf7b",         "programName": "Скидка 5%",         "discountItems": [         {              "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",          "sum": 5,          "amount": 1         }         ],         "discountTypeId":"f99a6ccf-8333-4784-bfcf-c259ce2142ee",         "type": "iikoCard"         }     ] } ,                 "orderTypeId": "76067ea3-356f-eb93-9d14-1fa00d082c4e",         "comment": "Comment to order",               "payments": [             {                 "paymentTypeKind": "Card",                  "sum": 95,                  "paymentTypeId": "9eff7b43-4ca5-47bb-bc6a-2053fb80b7b2",                  "isProcessedExternally": true,                  "isFiscalizedExternally": false                       }         ]     },     "terminalGroupId": "7162fe36-2787-6fa3-0186-3a5cd5830064" } ``` |

Важно! В данной схеме не предусмотрены изменения состава заказа.
```

### Вариант 2: Сайт подключен к облачному ФР. Схема работы – внесение аванса.

**Настройка типа оплаты в iiko:**

В офисном приложении iiko зайдите в раздел Розничные продажи → Типы оплат и нажмите кнопку Добавить.

В открывшемся окне Тип оплаты:

1. В поле Наименование введите «Оплата с сайта».
2. В поле Тип выберите Банковские карты.
3. Поставьте галочку Может принимать извне.
4. В выпадающем списке Проведение оплаты выберите Только внешний.
5. В поле Код введите код по вашему усмотрению (например, CARD).
6. Если в разделе Платежная система доступен выпадающий список, выберите Внешняя. Также убедитесь, что в этом разделе стоит галочка Является фискальным.

Нажмите Сохранить

![](_media/nastroyki-vneshnego-tipa-oplaty-2023-04-03-2.png)

[+]
[Пример ТО из апи](javascript:void(0))

[-]
[Пример ТО из апи](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {            "id": "***",            "code": "CDSTT",            "name": "Оплата c сайте",            "comment": "",            "combinable": true,            "externalRevision": 172393,            "applicableMarketingCampaigns": [],            "isDeleted": false,           "printCheque": true,            "paymentProcessingType": "External",            "paymentTypeKind": "Card",            "terminalGroups": [                {                    "id": "***",                    "organizationId": "***",                    "name": "Доставка",                    "address": ""                }            ] ``` |
```

[+]
[Пример передачи платежа в api](javascript:void(0))

[-]
[Пример передачи платежа в api](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {     "organizationId": "****",                           "order": {         "phone": "+79123456789",         "DeliveryPoint":          {             "address":              {                 "Street":                  {                     //"name": "Вольная"                     //,                      "id": "736796c6-efe4-025b-0187-01564f3e4813"                 },                 "house": "1"             }         },         "customer": {             "id": "569efbbf-4adb-1f00-b838-39e1c4d4b15d",             "name": "TEST",             "surname": "TEST_TEST",             "comment": "COMMENT",             "birthdate": "2000-08-24 14:15:22.123",             "email": "1@mail.ru",             "shouldReceivePromoActionsInfo": true,             "gender": "NotSpecified"         },         "items": [             {             "productId": "ea235bfb-bc0b-446b-b0d5-356dc840ca75",             "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",             "type": "Product",             "amount": 1,             "price": 100             }         ],         "orderTypeId": "76067ea3-356f-eb93-9d14-1fa00d082c4e",         "comment": "Comment to order",               "payments": [             {                 "paymentTypeKind": "Card",                  "sum": 95,                  "paymentTypeId": "9eff7b43-4ca5-47bb-bc6a-2053fb80b7b2",                  "isProcessedExternally": true,                  "isFiscalizedExternally": true                       }         ]     },     "terminalGroupId": "7162fe36-2787-6fa3-0186-3a5cd5830064" } ``` |
```

[+]
[Пример фиксации скидок карда](javascript:void(0))

[-]
[Пример фиксации скидок карда](javascript:void(0))

```
|  |
| --- |
| Copy Code  Код |
| ``` {     "organizationId": "****",                           "order": {         "phone": "+79123456789",         "DeliveryPoint":          {             "address":              {                 "Street":                  {                     //"name": "Вольная"                     //,                      "id": "736796c6-efe4-025b-0187-01564f3e4813"                 },                 "house": "1"             }         },         "customer": {             "id": "569efbbf-4adb-1f00-b838-39e1c4d4b15d",             "name": "TEST",             "surname": "TEST_TEST",             "comment": "COMMENT",             "birthdate": "2000-08-24 14:15:22.123",             "email": "1@mail.ru",             "shouldReceivePromoActionsInfo": true,             "gender": "NotSpecified"         },         "items": [             {             "productId": "ea235bfb-bc0b-446b-b0d5-356dc840ca75",             "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",             "type": "Product",             "amount": 1,             "price": 100             }         ], "discountsInfo":  {     "discounts":      [         {         "programId": "03650000-6bec-ac1f-6180-08db2a0edf7b",         "programName": "Скидка 5%",         "discountItems": [         {              "positionId": "c520f5e0-dfac-4855-9a0e-4f4db87540a3",          "sum": 5,          "amount": 1         }         ],         "discountTypeId":"f99a6ccf-8333-4784-bfcf-c259ce2142ee",         "type": "iikoCard"         }     ] } ,                 "orderTypeId": "76067ea3-356f-eb93-9d14-1fa00d082c4e",         "comment": "Comment to order",               "payments": [             {                 "paymentTypeKind": "Card",                  "sum": 95,                  "paymentTypeId": "9eff7b43-4ca5-47bb-bc6a-2053fb80b7b2",                  "isProcessedExternally": true,                  "isFiscalizedExternally": true                        }         ]     },     "terminalGroupId": "7162fe36-2787-6fa3-0186-3a5cd5830064" } ``` |

\
При работе по данной схеме предусмотрено добавления в заказ позиций (изменение состава заказа).
```

\

Важные моменты
--------------

### Сопоставление данных в UI бек офиса и api

Галка в Типе Оплат "**Является фискальным**" = значение в апи **"printCheque": true**

Признак "**Проведение оплаты**" **только внешний** = значение в апи **"paymentProcessingType": "External"**

\

### 

### **Отличие внешнего проведенного платежа и обычного внешнего платежа**

Проведенный платеж в апи передается параметром **"isProcessedExternally": true**

Если гость **оплатил на сайте** (деньги были перечислены на счет ресторана) то обязательно нужно передавать параметр **"isProcessedExternally": true**

Чтобы на кассе не удалили такой платеж - нужно запретить право у кассира **D\_DEP "Удалять внешние платежи"**

Если гость **не оплатил на сайте**, но выбрал тип оплат, которым планирует оплатить курьеру на доставке или в ресторане при самовывозе - то такой платеж нужно передавать с параметром **"isProcessedExternally": false,** на кассе такой платеж можно будет удалить если гость передумал оплачивать таким способом или что-либо дозаказал.

### 

### **Передача параметра** **IsFiscalizedExternally**

Признак отвечает был ли фискализирован платеж внешней кассой. Используется вместе с параметром **"isProcessedExternally": true.** Если у клиента подключена внешняя облачная касса (не путать со счетом для перевода денег), то чтобы избежать неправильного учета и полного соответствия закону ФЗ-54 - нужно передавать признак**"IsFiscalizedExternally": true.** При оплате на сайте гостю придет чек от внешней кассы с признаком Предоплата 100% и Платеж. При закрытии заказа на фронте - чек с признаком Полный расчет и Аванс.

Для внешних интеграторов: Более подробно см [здесь](https://iiko.github.io/front.api.doc/2020/11/09/external-fiscalized-payment.html) и [здесь](https://iiko.github.io/front.api.doc/v6/ru/Payments.html)

**Расшифровка api параметров платежей (для фискальных типов оплат):**

**"isExternal": true**, - обещанный внешний платёж (аналогично при передаче "isProcessedExternally": false).

**"isProcessedExternally": true** - заказ проведён извне, но при закрытии заказа будет передан на ФР. **"isFiscalizedExternally": true** - заказ проведён извне и фискализован вне iiko, на ФР не будет передан, но чек напечатается по полному расчету и авансу "isPrepay": true - является ли предоплатой. Которая в конце смены учитывается в КС на дату платежа, а не заказа. При передаче проведенной предоплаты будет распечатан чек на ФР по внесению предоплаты в момент поступления заказа. Обычно используется в банкетах, а не в доставках.

### **Передача тегов 1009 и 1125 (в РФ)**

**Тег 1009 Адрес расчета:** В [запросе](https://api-ru.iiko.services/docs#tag/Deliveries:-Create-and-update/paths/~1api~11~1deliveries~1create/post) на создание заказа в параметре **order.chequeAdditionalInfo.retailAddress**передайте значение в зависимости от места расчета:

* Если торговая точка находится в здании, достаточно указать индекс и адрес помещения.
* При расчете через интернет — только адрес сайта.

**Тег 1125 Признак расчета в Интернет:** В [запросе](https://api-ru.iiko.services/docs#tag/Deliveries:-Create-and-update/paths/~1api~11~1deliveries~1create/post) на создание заказа в параметре **order.chequeAdditionalInfo.isInternetPayment** передайте значение **true**\

\

\

