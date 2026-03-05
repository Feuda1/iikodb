---
title: Описание параметров плагина Resto.Front.Api.AnSoftPlugin
source: https://ru.iiko.help/articles/#!knowledgebase/opisanie-parametrov-plagina-resto-front-api-ansoftplugin
publication: Knowledgebase
---

# Описание параметров плагина Resto.Front.Api.AnSoftPlugin

Основные принципы
-----------------

Плагин Resto.Front.Api.AnSoftPlugin является связующим звеном, через который мы получаем и отправляем данные\
Адрес расположения плагина требуется искать по пути расположения iikoFront.

Например, адрес расположения:

C:\ProgramFiles\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.AnSoftPlugin\Resto.Front.Api.AnSoftPlugin .dll.config

Логи плагина

C:\Users\Resto.CashServer.Svc\AppData\Roaming\iiko\CashServer\Logs\
\

### **Почему плагин не публикуется открыто**

Плагин регулярно дорабатывается, обновляется под новые версии iikoFront и включает исправления функциональных и API-изменений.\
 Из-за этого **невозможно поддерживать стабильный публичный репозиторий** или всегда актуальную «скачиваемую» сборку.

Чтобы избежать ошибок несовместимости, дилеры должны использовать только версии, проверенные и выданные техподдержкой.

Параметры плагина Resto.Front.Api.AnSoftPlugin
----------------------------------------------

| Параметр файла Resto.Front.Api.AnSoftPlugin .dll.config | Значение | Описание параметра |
| --- | --- | --- |
| <setting name="**Аquiring**" serializeAs="String"> <value>False</value> </setting> | значения **True/False** значение по умолчанию **False** | По умолчанию: **False** Если **true**, то эквайрингподключается через **iiko** Если **False**, то эквайринг подключен через iikoKiosk |
| <setting name="**Pin**" serializeAs="String"> <value>1234</value> </setting> | Числовое значение | Пин-код пользователя iiko с галочкой для плагинов, через которого будут оформляться заказы, открываться и закрываться кассовые смены. |
| <setting name="Section" serializeAs="String"> <value>**Киоск**</value> </setting> | Тип String | По умолчанию: **Киоск** Точное название отделения (вплоть до пробелов) к которому привязан данный киоск |
| <setting name="**FrontIp**" serializeAs="String"> <value>**127.0.0.1**</value> </setting> | Тип String | По умолчанию: **127.0.0.1** Изменяется, если программа iikoKiosk стоит на одном ПК, а плагин на другом. Используется для работу через ГК. |
| <setting name="**FrontPort**" serializeAs="String"> <value>**9696**</value> </setting> | Тип String | По умолчанию: **9696** меняется порт, если он занят или стоит несколько плагинов на ГК.  Пример: 9691-9699 |
| <setting name="**DirectKKT**" serializeAs="String"> <value>**False**</value> </setting> | значения **True/False** | Альтернативная настройка для работы в режиме главной кассы, если данный параметр включить, то смена не будет открываться в iiko. В стандартном режиме данный параметр должен быть выключен |
| <setting name="PaymentType" serializeAs="String"> <value>**Оплата с киоска**</value> </setting> | Тип String | По умолчанию: **Оплата с киоска** Точное название (вплоть до пробелов) типа оплаты, который будет использовать киоск |
| <setting name="**Here**" serializeAs="String"> <value>**e26c3063-908a-4e1d-9de0-bb2b1c3f6619**</value> </setting> | Тип String | GUID типа заказа для выбора «в зале» |
|  | PaymentType2 |  |
| <setting name="**TakeAway**" serializeAs="String"> <value>**e26c3063-908a-4e1d-9de0-bb2b1c3f6619**</value> </setting> | Тип String | GUID типа заказа для выбора «с собой» |
| <setting name="**MinCountDish**" serializeAs="String"> <value>**2**</value> </setting> | Тип String | По умолчанию: **2** При фиксации остатков блюда через стоп лист. Если количество равно или меньше значения minCountdish, то данное блюдо можно будет приобрести только на кассе. Киоск уберет блюдо с продажи. |
| <setting name="**PrintDish**" serializeAs="String"> <value>**False**</value> </setting> | значения **True/False** | Принудительная печать блюд (сервис чеков, кухонный экран) |
| <setting name="**Price**" serializeAs="String"> <value /> </setting> | Тип String | По умолчанию: **null** Точное название (вплоть до пробелов) ценовой категории, которая будет использоваться на киоске. |
| <setting name="MonitorCount" serializeAs="String"> <value>**1**</value> </setting> | Тип String | По умолчанию: **1** Если подключено несколько мониторов, можно выбрать на каком будет отображаться интерфейс киоска. |
| <setting name="**Bonus**" serializeAs="String"> <value>**False**</value> </setting> | значения **True/False** | По умолчанию: **False**  Если включена внешняя система лояльности, то **True** |
| <setting name="**IsCustomerIdentity**" serializeAs="String"> <value>**True**</value> </setting> | значения **True/False** |  |
| <setting name="**IndexPlugin**" serializeAs="String"> <value>**1**</value> </setting> | Тип String | По умолчанию: **1** Идентификация плагина, когда несколько плагинов стоят на главной кассе. |
| <setting name="**PaymentType2**" serializeAs="String"> <value></value> </setting> | Тип String | По умолчанию: **null** Точное название (вплоть до пробелов) второго типа оплаты, который будет использовать киоск. |
| <setting name="NumberTable" serializeAs="String"> <value>**1**</value> </setting> | Тип String | Стол по умолчанию |
| <setting name="TimeOut" serializeAs="String"> <value>**200**</value> </setting> | Тип String | По умолчанию: **200** Параметр управляет временными интервалами между повторными запросами к API Front, в случае возникновения ошибки. |
| <setting name="OrderOriginName" serializeAs="String"> <value>**Kiosk**</value> </setting> | Тип String | Источник заказа, для отображения в отчетах. |
| setting name="**IikoCard**" serializeAs="String"> <value>**True**</value> </setting> | значения **True/False** | По умолчанию: **False** Если **True**, то лояльность iikoCard включена, если **False**, то выключена. |
| <setting name="**PaymentDiscountType**" serializeAs="String"> <value>**Оплата бонусами**</value> </setting> | Тип String | По умолчанию: **Оплата бонусами** Тип оплаты для списания бонусных баллов |
| <setting name="**IsDeliveryOrder**" serializeAs="String"> <value>**False**</value> </setting> | значения **True/False** | По умолчанию: **False** Если **True**, то включен режим доставочных заказов, если **False**, то выключен. |
| <setting name="**CanPrepay**" serializeAs="String"> <value>**True**</value> </setting> | значения **True/False** | По умолчанию: **True** Отвечает за добавление предоплаты в заказ (не тоже самое что оплата). Установите параметр **True**, если в заказ должна добавляться оплата, **False**, если заказ должен быть без типов оплат. |
| <setting name="**CanCloseDeliveryOrder**" serializeAs="String"> <value>**False**</value> </setting> | Тип String | По умолчанию: **False** Отвечает за закрытие доставочного заказа. Установите параметр **True**, если доставочный заказ должен закрываться, **False**, если доставочный заказ должен оставаться открытым. |
| <setting name="**DefaultDeliveryClientNumber**" serializeAs="String"> <value>**+79991112233**</value> </setting> | Тип String | Этот параметр задаёт номер для анонимного гостя. Если в заказе нет участника программы лояльности, то система создаст заказ от анонимного пользователя и подставит указанный номер. |
| <setting name="**DeliveryOrderDuration**" serializeAs="String"> <value>**60**</value> </setting> | Тип String | Отвечает за стандартное время готовности заказа, которое будет отображаться в iikoFront. Время указывается в минутах. |
| <setting name="**DeliveryCancellCause**" serializeAs="String"> <value>**Отказ клиента**</value> </setting> | Тип String | Отвечает за графу "Место рекламы в iikoFront в доставочном заказе, в olap-отчете по продажам можно будет получить список доставок на основе данного параметра. |
| <setting name="**KioskIndex**" serializeAs="String"> <value>**1**</value> </setting> | Тип String |  |
| <setting name="**SectionTable**" serializeAs="String">         <value>**Киоск**</value>       </setting> | Тип String | С какого отделения ПО iikoKiosk возьмет столы для локаторов. |
| <setting name="**PaymentDiscountType2**" serializeAs="String">         <value>**Оплата сертификатом**</value>       </setting> | Тип String | Тип оплаты для купонов/сертификатов (в разработке) |
| <setting name="**MarketingSourceName**" serializeAs="String">         <value>**Киоск**</value>       </setting> | Тип String | Отвечает за графу "Место рекламы в iikoFront в доставочном заказе, в olap-отчете по продажам можно будет получить список доставок на основе данного параметра. |
| **IsPaymentLocal**  <setting name="****IsPaymentLocal****" serializeAs="String"> <value>**True**</value> </setting> | значения **True/False** | Отвечает за оплату через фискальный регистратор подключенный к второстепенной кассе или к главной. По умолчанию должен стоять в true. |
