## Симптом

При создании доставки по API заказ попадает в iikoFront с некорректным адресом. Например, в запросе указан город "Киров", но в iikoFront выставляется "Москва" или другой город.

Частый кейс - проблема в названии улицы (разные символы, например "ё" вместо "е"), из-за чего адрес не сопоставляется корректно с базой КЛАДР.

---

## Шаг 1. Проверяем, что клиент не вводит в заблуждение

Если заказ пришёл по интеграции, запрашиваем у клиента тело API запроса (payload) для проблемного заказа.

```json
{
  "error": 0,
  "message": "Заказ отправлен",
  "order_data": {
    "request": {
      "organizationId": "8832fa83-6896-4b1c-bd29-d5b728f7fc6f",
      "terminalGroupId": "17bbedd9-2f00-40bd-aff3-e17eb889f5d1",
      "order": {
        "externalNumber": "64",
        "orderServiceType": "DeliveryByCourier",
        "customer": {
          "type": "regular",
          "name": "Светлана",
          "surname": "Опалева",
          "email": "osvetik19@gmail.com"
        },
        "birthdate": "1990-08-19 00:00:00.123",
        "completeBefore": "2026-01-30 11:49:23.123",
        "deliveryPoint": {
          "address": {
            "street": {
              "name": "Пугачёва",
              "city": "Киров"
            },
            "house": "22",
            "flat": "1",
            "entrance": "1",
            "floor": "1",
            "doorphone": "1"
          },
          "comment": ""
        },
        "items": [
          {
            "type": "Product",
            "amount": 5,
            "productId": "20da46c4-bf2b-426a-9cf7-2c02f4f0279f"
          },
          {
            "type": "Product",
            "amount": 1,
            "productId": "4b474145-f242-4d28-b703-92c463e2051b"
          }
        ],
        "comment": "С сайта {№64}. ",
        "sourceKey": "SellKit Сайт",
        "id": null,
        "phone": "+79091347742",
        "guests": {
          "count": 1
        },
        "payments": [
          {
            "paymentTypeId": "0ca84eea-85d2-464b-ae9a-a8f58c6a58ab",
            "sum": 90,
            "paymentTypeKind": "IikoCard",
            "paymentAdditionalData": {
              "credential": "+79091347742",
              "searchScope": "Phone",
              "type": "IikoCard"
            }
          },
          {
            "paymentTypeKind": "Card",
            "sum": 1710,
            "paymentTypeId": "7c02c675-80ac-4134-83a4-bbfe46dbe3ad"
          }
        ]
      }
    },
    "answer": {
      "correlationId": "9a548224-8ba7-4ead-af24-319332febd5e",
      "orderInfo": {
        "id": "322b76c7-2bcc-4c44-adee-d2c11c3f1ff5",
        "posId": "3a272dd5-5914-4eb7-9ec0-b56974f7b98c",
        "externalNumber": "64",
        "organizationId": "8832fa83-6896-4b1c-bd29-d5b728f7fc6f",
        "timestamp": 1769759364022,
        "creationStatus": "InProgress",
        "errorInfo": null,
        "order": null
      },
      "code": 200,
      "Server_LT": {
        "correlationId": "a04309bc-9c5d-4b52-b8b5-4fb1c33a5f48",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJBcGlMb2dpbklkIjoiOWFmOTllNTgtYjkxNC00ZWYwLTlhMGEtZmJiNzE0YjU0ZDhiIiwibmJmIjoxNzY5NzU4MTk3LCJleHAiOjE3Njk3NjE3OTcsImlhdCI6MTc2OTc1ODE5NywiaXNzIjoiaWlrbyIsImF1ZCI6ImNsaWVudHMifQ.dkC_arNj5L3NqycI7Tj3WT_Azw80GNi5fODdOj9V2BM"
      },
      "codeRequest": 200
    }
  }
}

```

В первую очередь смотрим поля адреса, например:

```json
"name": "Пугачёва",
"city": "Киров"

```

На первый взгляд всё выглядит корректно: город верный, улица похожа на нужную. Но важно учитывать, что iiko при сопоставлении адресов ориентируется на справочники (КЛАДР), и там часто используется другой вариант написания.

---

## Шаг 2. Проверяем настройки города в iikoOffice

1. Открываем iikoOffice
2. Переходим в раздел **Доставка**
3. Открываем вкладку **Общие**
4. Проверяем корректность выбранного города доставки

[![image.png](_media/2S07oldYdiYlvAPJ-image.png)](_media/2S07oldYdiYlvAPJ-image.png)

Если город выбран верно - идём дальше. Проблема не в настройке города.

---

## Шаг 3. Проверяем улицу в справочнике (самая частая причина)

Остаёмся в разделе **Доставка**, открываем вкладку **Улицы**.

Далее:

1. В поиске вводим проблемную улицу, например **Пугачёва**
2. Смотрим, появляются ли подсказки/результаты

[![image.png](_media/CYZt3veI2FcoGaLf-image.png)](_media/CYZt3veI2FcoGaLf-image.png)

Если по написанию **Пугачёва** ничего не находится - это уже сильный сигнал, что проблема в символах, а не в городе.

### Проверка гипотезы

Меняем "ё" на "е":

- Было: **Пугачёва**
- Становится: **Пугачева**

[![image.png](_media/Gwhcjhrs2Sq0tGNz-image.png)](_media/Gwhcjhrs2Sq0tGNz-image.png)

Если после замены начали подгружаться улицы - значит КЛАДР содержит вариант с "е", а интегратор отправляет "ё".

---

## Причина

КЛАДР подгружает корректные данные, но интегратор берёт адрес из своей базы в неверном написании, например:

- интегратор отправляет: **"ПугачЁва"**
- КЛАДР ожидает: **"ПугачЕва"**

Из-за этого iiko не может корректно сопоставить адрес и может подставлять некорректные значения (в том числе город).

---

## Решение. Включаем новый формат адреса и подсказки

### Вариант 1. Клиент не сетевой (без iikoChain)

1. iikoOffice - **Администрирование**
2. **Настройки торгового предприятия**
3. **Общие настройки**
4. Прокрутить вниз
5. Включить галочки:

- **Использовать новый формат адреса**
- **Показывать подсказки в строке адреса**

5. Нажать **Сохранить**

[![image.png](_media/otif2uYtayf1HHVw-image.png)](_media/otif2uYtayf1HHVw-image.png)

### Вариант 2. Клиент сетевой (с iikoChain)

1. iikoChain - раздел **Корпорация**
2. **Настройки корпорации**
3. Раздел **Моя корпорация**
4. Справа в меню прокрутить вниз
5. Включить галочки:

- **Использовать новый формат адреса**
- **Показывать подсказки в строке адреса**

6. Нажать **Сохранить**

[![image.png](_media/6SAVu5TOxt2uSfTg-image.png)](_media/6SAVu5TOxt2uSfTg-image.png)

---

## Обязательно после изменения настроек

После включения настроек нужно **перезагрузить все терминалы iikoFront**.

---

## Результат

После включения нового формата адреса и подсказок адреса начинают обрабатываться и сопоставляться корректно, и доставки приходят в iikoFront с правильными данными.

---