---
title: Caused by: javax.xml.stream.XMLStreamException: ParseError at [row,col] ... Message: Character reference "&#
source: https://ru.iiko.help/articles/#!knowledgebase/caused-by-javax-xml-stream-xmlstreamexception-parseerror-at-row-col-message-character-reference
publication: Knowledgebase
---

# Caused by: javax.xml.stream.XMLStreamException: ParseError at [row,col] ... Message: Character reference "&#

В логах выглядит как:

| [2024-10-28 15:55:32,218] ERROR [57] [SendUpdatesToServer] - Exception raised on updates processing.  Resto.Data.RestoServiceInternalException: java.lang.RuntimeException: Exception while deserializing object Delivery[5dfe188a-2f4d-43f5-b44d-73794dcc592c]@2085891014  java.lang.RuntimeException: Exception while deserializing object Delivery[5dfe188a-2f4d-43f5-b44d-73794dcc592c]@2085891014  at resto.db.CompoundConverter.deserialize(CompoundConverter.java:152)  at resto.db.CompoundConverter.read(CompoundConverter.java:86)  at resto.db.XMLConverter.deserialize(XMLConverter.java:578)  at resto.db.XMLConverter.deserialize(XMLConverter.java:521) ...    **Caused by: javax.xml.stream.XMLStreamException: ParseError at [row,col]:[1,4667]**  **Message: Character reference "&#**  at com.sun.org.apache.xerces.internal.impl.XMLStreamReaderImpl.next(XMLStreamReaderImpl.java:604)  at com.sun.org.apache.xerces.internal.impl.XMLStreamReaderImpl.getElementText(XMLStreamReaderImpl.java:865)  at resto.db.AtomConverter.read(AtomConverter.java:25)  at resto.db.XMLConverter.deserialize(XMLConverter.java:578)  ... 27 more |
| --- |

Если посмотреть в БД фронта, то увидим (тег **<comment>**):

```
<?xml version="1.0" encoding="utf-8"?>\
<r eid="5dfe188a-2f4d-43f5-b44d-73794dcc592c">\
    <anonymized>false</anonymized>\
    <date>2024-10-25T12:52:58.373+03:00</date>\
    <orderId>fc2cde18-0cf5-4c56-b599-387c407ac612</orderId>\
    <isSelfService>false</isSelfService>\
    <isCourierSelectedManually>false</isCourierSelectedManually>\
    <deliveryOperator>0e0d4bd9-4557-43ff-ab34-a153bcab8c5b</deliveryOperator>\
    <number>3343</number>\
    <createTime>2024-10-25T11:22:58.373+03:00</createTime>\
    <confirmTime>2024-10-25T11:22:58.373+03:00</confirmTime>\
    <deliveryDurationInMinutes>90</deliveryDurationInMinutes>\
    <billPrinted>false</billPrinted>\
    <isPrintedBillActual>false</isPrintedBillActual>\
    <customer eid="da08f119-5637-4643-89cb-25936717047b">\
        ...\
    </customer>\
    <deliverySaleItems>\
        ...\
        <i eid="0f04e323-03f5-4227-8043-da0197350e3e">\
            <deliveryId>5dfe188a-2f4d-43f5-b44d-73794dcc592c</deliveryId>\
            <orderId>fc2cde18-0cf5-4c56-b599-387c407ac612</orderId>\
            <orderNum>3343</orderNum>\
            <dishInfo>b340db1c-20ca-40db-8f34-9c36ab2685df</dishInfo>\
            <dishPrice>80.00</dishPrice>\
            <dishAmount>1.0</dishAmount>\
            <dishSum>80.00</dishSum>\
            <dishDiscountSum>80.00</dishDiscountSum>\
            <store>b45f0a20-6553-4d73-8ebc-3e260840e321</store>\
            <comment>...5215qv6V;sX1gfc.&#x1D;...</comment>\
            <parentId>00000000-0000-0000-0000-000000000000</parentId>\
            <id>0f04e323-03f5-4227-8043-da0197350e3e</id>\
        </i>\
        ...\
    </deliverySaleItems>\
    <opinionMarks/>\
    <revision>0</revision>\
    <id>5dfe188a-2f4d-43f5-b44d-73794dcc592c</id>\
</r>
```

Оказаться данная комбинация может в любом поле заказа, чаще всего это встречается в: комментарии к адресу, комментарии к заказу, комментарии к клиенту доставки. Бывали случаи, когда таким образом комбинация попадала из-за интеграторов (вписывали купоны, номера чего-нибудь).

Решение: апдейтнуть строку, убрав проблемное сочетание или через утилиту [[Программа FrontTools (бывшая программа UploadQueueTools) для исправления очереди и для работ с бд фронта]] статьи 543 БЗ.\
