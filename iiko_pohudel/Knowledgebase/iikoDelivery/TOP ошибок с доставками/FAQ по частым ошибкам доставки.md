---
title: FAQ по частым ошибкам доставки
source: https://ru.iiko.help/articles/#!knowledgebase/525
publication: Knowledgebase
---

# FAQ по частым ошибкам доставки

1. Связь "Сайт"<> iiko.biz"

В данной связке фигурирует сам сайт (он отправляет запрос и тело запроса) и api iiko.biz.

Основная задача api iiko.biz это получить запрос (выбор метода) и тело запроса. Обработать его на корректность и отправить дальше на RMS в удобном ему формате.

> [!WARNING]
> Для разбора доставок на данном этапе всегда требуется пример (запрос, тело запроса) и ответ по данному запросу от iiko.biz. Данные запрашиваются у разработчиков сайта

\

Тут ошибки делятся на 3 вида:

1. Ошибки на стороне iiko.biz.
   ---------------------------

Cюда входят: Проверка логина, пароля, лицензии, доступных предприятий (все эти данные дальше биза не проходят и дают нам данные для будущих запросов), таймауты (таймауты от iiko.biz, так как таймаут может идти и от RMS)

\

Первым делом надо проверить:

1. Наличие лицензии (Приложения -> подключение, а также рекомендуется выполнить Приложения -> список и нажать обновить подключения)
2. Корректность логина и пароля учетной записи АПИ
3. Привязку данной учетной записи к нужной организации
4. При ошибках таймаута первым делом проверить сеть со стороны сайта до iiko.biz (через командну строку пингануть iiko.biz с командой -l 65500), после уже обращаться в ТП.

2. Проверка тела запроса относительно метода запроса (Валидация данных по Api iiko.biz)
   ------------------------------------------------------------------------------------

Данные запросы прошедшие валидацию API iiko.biz летят дальше к RMS, для проверки валидации на RMS и выполнению запросов

Тут ошибки бывают в некорректном URL запросе, формате тела запроса, нехватка данных, неправильном представлении данных (например в поле для цифр ввели буквы)

Указали неверный GUID для id (неверный формат) и сразу будет ошибка или наоборот его не указали и тоже вернется ошибка, так как данные id : null (отсутствие данных) это тоже считаются данными, для валидатора api iiko.biz, но при его представление в нужный формат, вернет ошибку.

Для диагностики на данном этапе требуется URL запроса и тело запроса, требуется проверить его корректное заполнение, с документацией можно ознакомиться [здесь](https://ru.iiko.help/articles/api-documentations/iiko-biz)

\

На данном этапе требуется URL запроса и тело запроса, для анализа

\

Пример: 

Запрос-

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` /api/0/orders/info?organizationId=Верный GUID &access_token= тут токен&order=Верный GUID ``` |

\

Ответ:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` {{   "code": null,   "message": "Invalid format for GUID: '' ",   "description": null,   "httpStatusCode": 400,   "uiMessage": null  }} ``` |

В данном запросе некорректный был сам запрос, так как он идет по формату: /api/0/orders/info?access\_token={accessToken}&organization= {organizationId}&order={orderId}&request\_timeout={requestTimeout}

В запросе передавали organizationId, а должны были organization, он подставился как null и выдал ошибку формата

3. Ошибки вернувшиеся с RMS, не прошли валидацию на RMS, также сюда можно отнести ошибки связанные с очередью MQrabbit, (Когда разработчикам идет ответ с ошибкой 701)
   -------------------------------------------------------------------------------------------------------------------------------------------------------------------

На данном этапе требуется переходить к связке iiko.biz <> RMS, для диагностики потребуется отправляемый запрос с телом и логи JMS.log с сервера

\

Пример:

URL и тело запроса:

<https://iiko.biz:9900/api/0/orders/add?access_token=xxx&>

с телом запроса

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` {     "organization" : "709a7874-05d8-11ea-80eb-d8d38565926f",     "customer" : {      "id"    : "57fa7090-54c1-4fe3-9e51-bebeb8f1af07",      "phone"   : "+72132121321",     },     "order" : {... тут валидные данные...}           }  } ``` |

\

Данная валидация на API iiko.biz прошла без проблем, так как данные *name:null* для апи это тоже есть данные, но на сервер RMS валидация не прошла

Ошибка в JMS:

\

2020-03-26 09:25:55,207 ERROR <xxx><DeliveryUser><>[IikoBizExecutor-0084](ri.IikoBizMqReader) JMS unexpected error java.lang.NullPointerException

\

Которая говорит, что для какого то поля не может быть значение NULL, обращаясь к документации АПИ iiko.biz, там идет перечень обязательных полей и например поле name обязательное и его не хватало. 

В данном типе ошибки по сути относятся к связке iiko.biz <-> RMS, где запрос не проходит валидацию, но ответ нам возвращается на эту связку

\

**2.         Связь “iiko.biz <>RMS”**
=====================================

В данной связке фигурирует RMS и iiko.biz (Через MQRabbit)

> [!WARNING]
> При таком типе обмена инициатором обмена между iikoRMS и iiko.biz является сам сервер РМС

Сервер iikoRMS пишет сообщения в очередь, которую постоянно прослушивает сервер iiko.biz.

Таким образом работает

* отправка email
* отправка SMS при настроенном фронтовом плагине DeliverySmsPlugin.
* выгрузка справочников городов/улиц/регионов
* выгрузка номенклатуры
* обмен справочниками гостей (с сервером iiko.biz)
* Проверка связи перед запуском "внешнего API"

Если проблема массовая (все доставки с сайта не приходят в iikoOffice/iikoFront) то первым делом нужно:
-------------------------------------------------------------------------------------------------------

* Проверить, что пишет скрипт iikoBizTestConnection.jsp или состояние обмена в офисе
* Проверить ошибки в логах JMS.log на стороне iikoRMS

Если там есть ошибки, то требуется уже их устранять, например ошибка 

Полученный ответ от Iiko.biz: Обмен запрещен: “HardwareId $4.xxxxx is inconsistenr” 

Означает что у сервера сменился HardwareId и требуется сбросить привязку на бизе.

В логе  jms.log фигурируют все данные с работой MQRabbit, также обмен номенклатуры, гостей, прайслистов и т.д. с Iiko.biz.

\

Ошибки связи обычно отображаются в таком ключе:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2020-04-16 00:00:58,341 ERROR <><><>[IikoBizMqReader#setupQueueListener](ri.IikoBizMqReader) RabbitMQ error during establishing of the connection/channel.  com.rabbitmq.client.AlreadyClosedException: channel is already closed due to channel error; protocol method: #method<channel.close>(reply-code=403, reply-text=ACCESS_REFUSED - queue 'iikonet.833538.universal' in vhost '/' in exclusive use, class-id=60, method-id=20)      at com.rabbitmq.client.impl.AMQChannel.ensureIsOpen(AMQChannel.java:258)      at com.rabbitmq.client.impl.AMQChannel.rpc(AMQChannel.java:341)      at com.rabbitmq.client.impl.ChannelN.basicConsume(ChannelN.java:1371)      at com.rabbitmq.client.impl.recovery.AutorecoveringChannel.basicConsume(AutorecoveringChannel.java:532)      at resto.iikonet.IikoBizMqReader.createConsumer(IikoBizMqReader.java:166)      at resto.iikonet.IikoBizMqReader.setupQueueListener(IikoBizMqReader.java:154)      at java.lang.Thread.run(Thread.java:748) ``` |

\

Где возвращается код ошибки и текст, в примере выше это *reply-code=403, reply-text=ACCESS\_REFUSED*

Если в данном логе фигурирует постоянный обмен по другим протоколам, но нет запросов на создание, проверки доставок и т.д., то очередь могла зависнуть по протоколу запросов и уже требуется перезапускать сервер.

Также стоит заметить, что начиная с версии 6.4 сделали автоматический перезапуск очереди, также в версии выше были доработки в этом направлении. До этой версии, очередь нужно перезапускать вручную.

Если проблема единичной доставки (или несколько доставок)
---------------------------------------------------------

То тут потребуется уже пример этой доставки, чтоб ее найти и проверить .Для таких анализов обычно хватает номера телефона, примерное время

В логе jms.log ищем наши запросы по номеру телефона, будут интересовать события:

1. Входящий запрос на сервер JMS: got message
2. Исходящий запрос с сервера JMS [orders]: sending response, вместо  [orders] может быть другой тип, все зависит от метода запроса

Внутри этих событий есть тело запроса, по которым мы можем понять что это за запрос, какие данные используются и т.д.

В 1 событии всегда требуется проверять "command":"create", это означает команда на создание доставки, если стоит другой, то уже будет другое событие по запросу

во 2 событии уже идет отбивка, так же если есть проблема в создании доставки, то там эта проблема покажется.

Всегда когда запрос приходит на сервер, он проверяется и по нему идет отбивка, также указывается ошибка если есть, пример ниже запроса на проверку адреса с некорректным запросом:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2020-04-16 13:12:49,839  INFO <36da4e75-5ac1-4849-90b6-8b518cf21d6e><DeliveryUser><>[pool-2-thread-38](ri.IikoBizMqReader) JMS: got message (36da4e75-5ac1-4849-90b6-8b518cf21d6e) (compressed: true) from 'iikonet.833538.universal' {"body":"{\"apartment\":null,\"city\":\"Брянск\",\"comment\":null,\"doorphone\":null,\"entrance\":null,\"externalCartographyId\":null,\"floor\":null,\"home\":\"\",\"housing\":null,\"index\":null,\"regionId\":null,\"street\":\"Киевская\",\"streetClassifierId\":null,\"streetId\":null}","command":"checkAddress","commandType":"orders","id":"36da4e75-5ac1-4849-90b6-8b518cf21d6e","responseQueue":"iikonet.833538.e814c9d6-b49a-446e-b5e1-3e04423a0933","sourceKey":"xxx"}  2020-04-16 13:12:49,839 ERROR <36da4e75-5ac1-4849-90b6-8b518cf21d6e><DeliveryUser><>[IikoBizExecutor-0145](ri.IikoBizMqReader) JMS unexpected error  resto.iikobiz.IikoBizRequestProcessException: Пропущено одно из обязательных полей для адреса (город, улица, дом).      at resto.iikonet.orders.ExternalOrderService.checkAddressInternal(ExternalOrderService.java:827)      at resto.iikonet.orders.ExternalOrderService.lambda$checkAddress$11(ExternalOrderService.java:814)      at resto.utils.CallableToRunnableAdapter.run(CallableToRunnableAdapter.java:26)      at resto.db.hibernate.HibernateSession.exec(HibernateSession.java:459)      at resto.db.hibernate.HibernateSession.exec(HibernateSession.java:363)      at resto.db.hibernate.HibernateSession.exec(HibernateSession.java:352)      at resto.db.hibernate.HibernateSession.exec(HibernateSession.java:321)      at resto.iikonet.orders.ExternalOrderService.checkAddress(ExternalOrderService.java:814)      at resto.iikonet.orders.OrdersMqReader.onRabbitMqMessage(OrdersMqReader.java:98)      at resto.iikonet.IikoBizMqReader.lambda$processMessageInThread$0(IikoBizMqReader.java:345)      at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)      at java.util.concurrent.FutureTask.run(FutureTask.java:266)      at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)      at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)      at java.lang.Thread.run(Thread.java:748)  2020-04-16 13:12:49,854 ERROR <36da4e75-5ac1-4849-90b6-8b518cf21d6e><DeliveryUser><>[IikoBizExecutor-0145](ri.IikoBizMqReader) JMS message: Пропущено одно из обязательных полей для адреса (город, улица, дом). ``` |

Ошибки в логе JMS.log, которые помогут в диагностике и решения проблем.
-----------------------------------------------------------------------

Ошибки бывает двух типов:

1. Ошибка связаная с очередью MQRabbit.

В данном случае чаще всего ошибки встречаются связаны с сетью, когда РМС не может достучатся до MQRabbit. Поэтому требуется сначала  проверить связь, брандмаузер, антивирусник.

Потом перезапустить сервер, так как есть случаи, когда очередь зависает, по проверкам  все в пределах нормы и покаывает как будто работает (В состоянии обмена все хорошо, в логе JMS.log все работает без ошибок, а по факту не работает (Разработчикам по апи возвращается ошибка 701)). Если данная проблема часто воспроизводится, это повод обратится в ТП.

Также бывают ошибки связанные с таймаутом, тут проблемы всегда, либо провайдер режет интернет (проверять через командную строку “ping iiko.biz -l 65500” (Можно пинговать и другой адрес) ), либо проблемы на стороне биза. Далее обращаться в ТП через пайрус.

\

В редких случаях, когда блокируется доступ по протоколам (с бизом общается только эталонная точка по всем протоколам, кроме запросов по АПИ) или меняется hardwareId, данные ошибки выводятся в состояние обмена. Эти сбросы делаются только через ТП

Примеры: 

\

2020-02-14 14:04:56,867 ERROR <\_Zrw4bhG><xxx><192.168.10.50>[AMQP Connection 217.174.106.142:5671](crci.ForgivingExceptionHandler) An unexpected connection driver error occured

java.net.SocketException: Unrecognized Windows Sockets error: 0: recv failed

at java.net.SocketInputStream.socketRead0(Native Method)

at java.net.SocketInputStream.socketRead(SocketInputStream.java:116)

at java.net.SocketInputStream.read(SocketInputStream.java:171)

\

2020-02-14 14:06:06,888 ERROR <\_Zrw4bhG><xxx><192.168.10.50>[AMQP Connection 217.174.106.142:5671](crci.ForgivingExceptionHandler) Caught an exception when recovering topology Caught an exception while recovering queue iikonet.27616.testConnection: channel is already closed due to clean channel shutdown; protocol method: #method<channel.close>(reply-code=200, reply-text=OK, class-id=0, method-id=0)

com.rabbitmq.client.TopologyRecoveryException: Caught an exception while recovering queue iikonet.27616.testConnection: channel is already closed due to clean channel shutdown; protocol method: #method<channel.close>(reply-code=200, reply-text=OK, class-id=0, method-id=0)

\

2. Ошибка связана с запросом

Ее можно разделить на 2 категории:

1. Не прошла проверка запроса на сервере RMS, отдельно выводятся ошибки, данные доставки не сохраняются в КЦ/не передаются на терминалы доставки

Примеры:

2019-12-25 11:05:58,918 ERROR <cda4b5ef-a748-4fea-9386-46cb1963534f><DeliveryUser><>[IikoBizExecutor-0584](ri.IikoBizMqReader) JMS unexpected error

resto.iikobiz.IikoBizRequestProcessException: DeliveryOrderItemModifier: modifier is required for product ВОК с курицей. Modifier product id 50dd69ea-e8a5-4b96-9be9-de56909474e9, name К ВОКам

DeliveryOrderItemModifier: amount is less then minimum. Modifier product id 50dd69ea-e8a5-4b96-9be9-de56909474e9, name К ВОКам. Parent product id c0c19bd3-c5d0-4958-bd5c-604fb20eec2e, name ВОК с курицей

DeliveryOrderItemModifier: modifier cannot use with parent item product. Modifier product id a47076e5-db3e-4cf8-9550-85310dd7b5a5, name Соба (Гречневая). Parent item product c0c19bd3-c5d0-4958-bd5c-604fb20eec2e, id ВОК с курицей

\

В данном случае некорректно использовали модификаторы, так как у блюда был групповой модификатор и нужно было передавать ее с меткой, что это групповой модификатор.

С правилами как должно все передаваться можно ознакомится на [https://ru.iiko.help/articles/#!api-documentations/iiko-biz](https://ru.iiko.help/articles/api-documentations/iiko-biz)

там описаны примеры

\

2. Не прошла проверки по ГРИК, Приказам, данные доставки сохраняются с проблемами.Проблему можно увидеть в отбивке о создании в теле запроса или в офисе

Примеры:

"problem":{"hasProblem":true,"problem":"Ошибка обработки: не удалось найти улицу Красная площадь в городе Москва"},

\

В данных случая все ошибки написаны на английском языке и/или на русском ( Все зависит от версии iiko). В них описаны в чем заключается проблема. 

\

Если у доставки выставляется проблема и ошибка "Время доставки установлено автоматически относительно часового пояса сервера, который может отличаться от часового пояса гостя. Уточните у гостя время доставки." то это ошибка не связана с часовыми поясами. данная ошибка предназначена для операторов КЦ, чтоб они связались с клиентом и уточнили время. Такая проблема проставляется только в тех случаях, когда не стоит "автоматическое распределение доставок" и интеграторы не передают "время доставки" в запросе, а доставка без "время доставки" не может быть сохранена.\
\

3.         Связь “RMS<>iikoFront”
=================================

В данной связке фигурирует iikoFront и RMS к которому подключен этот терминал доставки, также обычно он считается КЦ.

\

!!!Инициатором обмена всегда выступает IikoFront через доставочный плагин (Модуль)

\

Формат логирования и пути могут несущественно отличаться, суть понять можно всегда.

База данных плагина доставки: %appdata% \iiko\CashServer\EntitiesStorage\Plugins\Resto.Front.Api.Delivery\ExchangeState.sdf

Конфиг плагина доставки: %appdata% \iiko\CashServer\PluginConfigs\Resto.Front.Api.Delivery\deliveryPluginConfig.xml

Логи фронта:%appdata% \iiko\CashServer\Logs\

Лог плагина доставки: plugin-Resto.Front.Api.Delivery.log за текущую дату либо {{DATE}}-plugin-Resto.Front.Api.Delivery.log.zip за прошлые даты

Остальные логи именуются аналогично.

База данных фронта: %appdata%\iiko\CashServer\EntitiesStorage\Entities\entities.sdf

\

Пример одного обмена в плагине доставки:

\

[2018-10-09 10:57:49,502]  INFO [13] - ---Start server communications---

[2018-10-09 10:57:49,502]  INFO [13] - Exchange state before server communications is:

maxKnownServerRevision = 331367

maxServerKnownOrdersSyncRevision = 244

[2018-10-09 10:57:49,503]  INFO [13] - Changed front entities count: deliveries: 0

[2018-10-09 10:57:49,503]  INFO [13] - DeliveryUpdate entities count: deliveries: 0

[2018-10-09 10:57:49,504]  INFO [13] - Has 0(0) invalid deliveries to send to server.

[2018-10-09 10:57:49,506]  INFO [13] - Sending data: DeliveryOrders: <empty>; StopList: Full=False, Excluded:[], Items:[]; WorkLoad: CourierWorkload=[Courier=[Admin (c671dcf7-d993-44fd-95b9-32e77c32626d)], DeliveriesCount=0], isTimePeak=False, kitchenWorkload=[CookCount=0, CookingPlaceType=[Бар (22c1becd-2b32-30c5-22a7-2b48f1de3e3f)], KitchenWorkloadInMinutes=0, CookCount=0, CookingPlaceType=[Кухня (d17fa3fa-e141-2f50-b795-c15e0c2b741e)], KitchenWorkloadInMinutes=0].

[2018-10-09 10:57:49,506]  INFO [13] - Server method called: loadDeliveryOrders

[2018-10-09 10:57:49,507]  INFO [13] - Server method called: loadDeliveryOrders (callId: 03d01e31-51f7-47db-8ada-4b730f6c78c1)

[2018-10-09 10:57:49,555]  INFO [13] - Response received from server method: loadDeliveryOrders (callId: 03d01e31-51f7-47db-8ada-4b730f6c78c1)

[2018-10-09 10:57:49,585]  INFO [13] - Got data from server: deliveries count: 1

[2018-10-09 10:57:49,585]  INFO [13] - Start delivery update with Id = 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac, Number = 630, ServerRevision = 331760

[2018-10-09 10:57:49,662]  INFO [13] - Existing deliveryOrder before update Id = 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac, DeliveryId = 5d8d8bff-8b70-4918-8293-86dd22e856ba, Number = 630, SyncRevision = 244

[2018-10-09 10:57:49,933]  INFO [13] - Trying to get deliveryOrder revision, id = 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac...

[2018-10-09 10:57:49,934]  INFO [13] - Existing delivery after update Id = 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac, DeliveryId = 5d8d8bff-8b70-4918-8293-86dd22e856ba, SyncRevision = 245

[2018-10-09 10:57:50,007]  INFO [13] - Delivery with Id = 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac, Number = 630 converted with SyncRevision = 245, ServerRevision = 331760

[2018-10-09 10:57:50,031]  INFO [13] - Exchange state after server communications is:

maxKnownServerRevision = 331760

maxServerKnownOrdersSyncRevision = 244

[2018-10-09 10:57:50,031]  INFO [13] - ---End server communications---

\

maxKnownServerRevision — известная фронту ревизия сервера КЦ — с этой ревизии КЦ будет собирать данные;

maxServerKnownOrdersSyncRevision — ревизия фронта, переданная на сервер — с этой ревизии фронт будет собирать данные при следующем обмене.

Для каждой доставки, принятой с сервера КЦ или отправленной на него, тоже логируется ревизия.

Начиная с 6.1, ревизии фронтовых объектов также логируются в front-update-service.log в виде

[2018-10-09 10:57:12,228] DEBUG [ 1] - Set revision to 244 for 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac DeliveryOrder

[2018-10-09 10:57:49,829] DEBUG [62] - Set revision to 245 for 4551bb18-15f1-4fc5-ae9b-05d01f8a36ac DeliveryOrder

\

Самое первое, что необходимо сделать при разборе обмена — локализовать проблему.

Поэтому первым шагом следует проверить настройки конфигурации доставочного модуля.А также проверить его работу в логе  plugin-Resto.Front.Api.Delivery.log

Если данный конфиг не появляется, то требуется проверить логи plugin-Resto.Front.Api.Delivery.log. Данный конфиг появляется если этот фронт считается ГК. 

!!!!Доставочный плагин работает только на ГК (В настройках торгового предприятия, у этой кассы стоит галочка главная касса).

Если в логе есть запись

[2020-04-15 13:34:27,782]  INFO [ 1] - Plugin requested for shutdown (Current terminal is not main cash.)

то означает что это не ГК и требуется ее сделать главной кассой или настраивать на другом терминале.

в конфиге  deliveryPluginConfig.xml требуется проверить сервер к которому он должен будет подключаться как терминал доставки.

 <serverUrl><http://localhost:8080/resto></serverUrl>

!!!!Не в коем случае не копируйте конфиги, так как у каждого терминала доставки свои уникальные terminalId и они не должны совпадать у всех.

 <terminalId>a366a3e5-33f9-418c-964f-733eea29cb68</terminalId>

\
\

далее требуется проверить в каком направлении не ходят доставки и массово ли это

Поэтому уточняем:

1. Работает ли обмен КЦ -> фронт;
2. Работает ли обмен фронт -> КЦ;
3. Если какой-то из них не сработал, то массово ли это.

Далее рассмотрены варианты проблем и их диагностика.

\

Единичные случаи
----------------

Если какая-то конкретная доставка (возможно, несколько) не синхронизирована между КЦ и фронтом, это скорее всего означает наличие локальной проблемы, о которой можно узнать из лога плагина доставки за конкретный момент времени.

Ниже приведены примерные пункты, которые нужно проверить. Пункты занумерованы для возможности ссылаться друг на друга, но это не значит, что это прямо-таки порядок выполнения, всё зависит от контекста и имеющейся информации.

Проверить на массовость. Далеко не всегда признаются в массовости проблемы, указывая частные случаи воспроизведения. Для этого:

1. Смотрим в логе плагина, что обмен шел (плагин жив, обмен не сопровождается сетевыми или какими-либо еще исключениями и т.д.) и присутствуют успешные обновления других доставок;
2. Если найдены явные исключения, напрягаем свой английский (там не всегда локализованные ошибки) и пытаемся понять, в чем было дело;
3. Если найдены явные исключения сетевые и т.п., то очевидно, что обмен мог не идти по этой причине;
4. Если явных исключений нет, читаем дальше:
5. [Опционально и зависит от контекста] если есть возможность локализовать время предполагаемой проблемы, то ищем в ЖС или любых других доступных источниках информацию о доставки и о времени предполагаемой ошибки;
6. Смотрим по ЖС/другим логам, что происходило на терминале в это время;
7. Ищем в логах плагина и фронта события по идентификатору доставочного заказа; узнаем ревизии и факты из жизни.

Как правило, этого чек-листа хватает, чтобы найти момент ошибки и его понять.

\

Массовые случаи
---------------

Как говорилось выше, важно сразу отличать, какой именно обмен не работает.

#### Не работает обмен в обе стороны aka обмен мертв совсем

Кроме очевидных вариантов (которые приходится проверять руками), может быть связано с удалением базы.

Для начала проверить:

1. Плагин физически присутствует на машине;
2. В конфиге актуальный адрес сервера КЦ;
3. Плагин запускается (см. лог плагина), работает и не падает;
4. Нет ежеобменных ошибок связи;
5. Доставочный терминал зарегистрирован;
6. Нет ежеобменных исключений бизнес-логики.

Далее, поскольку весь обмен ведется по ревизиям, то необходимо проверить соответствие ревизий по версии плагина и ревизий по факту.

Ревизии по мнению плагина логируются при каждом обмене.

Текущая ревизия фронта (нам достаточно хотя бы ее порядок) логируется в front-update-service.log.

Текущая ревизия сервера КЦ логируется в full.log/добывается из базы).

Если видим, что кто-то убежал вперед, значит была ошибка/ручное вмешательство. Ищем в логе плагина момент, когда настали такие ревизии, узнаем момент времени, смотрим общую диспозицию на тот момент, далее по обстоятельствам.

#### Не работает обмен фронт -> КЦ

Симптомы:

На фронте происходит штатная работа: доставки создаются. печатаются, оплачиваются, закрываются и т.д.

До КЦ никакие изменения не доходят.

При этом изменения КЦ приходят на фронт. Это автоматически означает выполнение условий 1-5 из списка выше.

В логах это проявляется так: за весь период времени видим строку

Changed front entities count: deliveries: 0

как будто бы на фронте ничего не делали. Можно проверить за конкретный интересующий период.

При отсутствии явных исключений от бизнес-логики обязательно проверить ревизии фронта, поскольку обмен ведется по ним, наверняка проблема именно в них. В частности, распространенная причина слета ревизий — ручное вмешательство (удаление базы entities.sdf)

Поскольку серверные изменения применяются, их результат логируется, всё под рукой в логе плагина, пример :

plugin-Resto.Front.Api.Delivery.log  

\

[2018-08-06 17:41:20,532]  INFO [17] - ---Start server communications---

[2018-08-06 17:41:20,533]  INFO [17] - Exchange state before server communications is:

maxKnownServerRevision = 4617737,

maxServerKnownOrdersSyncRevision = 882352

[2018-08-06 17:41:20,539]  INFO [17] - Changed front entities count: deliveries: 0

[2018-08-06 17:41:20,540]  INFO [17] - DeliveryUpdate entities count: deliveries: 0

[2018-08-06 17:41:20,549]  INFO [17] - Has 0(0) invalid deliveries to send to server.

[2018-08-06 17:41:20,553]  INFO [17] - Sending data: DeliveryOrders: <empty>; StopList: Full=False, Excluded:[], Items:[]; WorkLoad: CourierWorkload=[Courier=[Виктория Борцова (c3d149d4-3f4a-42de-8b1b-ea7e19b25021)], DeliveriesCount=0, Courier=[Белик Ирина (6b34824b-0590-4830-8eed-a869cd46df7a)], DeliveriesCount=0, Courier=[Ковальчук Андрей (e2b94e24-aa50-4502-8a78-39e501cf87f3)], DeliveriesCount=0], isTimePeak=False, kitchenWorkload=[CookCount=0, CookingPlaceType=[Кухня (d17fa3fa-e141-2f50-b795-c15e0c2b741e)], KitchenWorkloadInMinutes=0, CookCount=0, CookingPlaceType=[Бар (22c1becd-2b32-30c5-22a7-2b48f1de3e3f)], KitchenWorkloadInMinutes=0, CookCount=0, CookingPlaceType=[Кондитерка (eeec134e-d50f-4f47-8a03-04fcf9d8e039)], KitchenWorkloadInMinutes=0, CookCount=0, CookingPlaceType=[Ярмарка (8b7288e5-8817-4940-bf75-fc875266ba16)], KitchenWorkloadInMinutes=0].

[2018-08-06 17:41:20,553]  INFO [17] - Server method called: loadDeliveryOrders

[2018-08-06 17:41:20,584]  INFO [17] - Server method called: loadDeliveryOrders (callId: 3badfac6-e9d8-4ce6-92a4-2a0ff159549b)

[2018-08-06 17:41:20,663]  INFO [17] - Response received from server method: loadDeliveryOrders (callId: 3badfac6-e9d8-4ce6-92a4-2a0ff159549b)

[2018-08-06 17:41:21,426]  INFO [17] - Got data from server: deliveries count: 1

[2018-08-06 17:41:21,426]  INFO [17] - Start delivery update with Id = a5eabf8a-cc95-46ed-b5f5-6d9358f9ed3a, Number = 68616, ServerRevision = 4618809

[2018-08-06 17:41:21,970]  INFO [17] - Create new deliveryOrder with Id = a5eabf8a-cc95-46ed-b5f5-6d9358f9ed3a, DeliveryId = 1c805510-a86c-44da-80c5-752f89d7a356, Number = 68616, ServerRevision = 4618809

[2018-08-06 17:41:24,321]  INFO [17] - New delivery after update Id = a5eabf8a-cc95-46ed-b5f5-6d9358f9ed3a, DeliveryId = 1c805510-a86c-44da-80c5-752f89d7a356, Number = 68616, SyncRevision = 168

[2018-08-06 17:41:24,709]  INFO [17] - Delivery with Id = a5eabf8a-cc95-46ed-b5f5-6d9358f9ed3a, Number = 68616 converted with SyncRevision = 168, ServerRevision = 4618809

[2018-08-06 17:41:25,539]  INFO [17] - Exchange state after server communications is:

maxKnownServerRevision = 4618809,

maxServerKnownOrdersSyncRevision = 882352

[2018-08-06 17:41:25,540]  INFO [17] - ---End server communications---

\

Бывшая ревизия фронта 882352, текущая ревизия фронта 168. Сразу ясно: базу фронта убивали, базу плагина при этом не убивали, она помнит старое.

\

Если в логе maxServerKnownOrdersSyncRevision не меняется, то можно починить самостоятельно:

Нужно закрыть фронт доставки, в базе доставочного плагина CashServer\EntitiesStorage\Plugins\Resto.Front.Api.Delivery\ExchangeState.sdf (предварительно сделав копию)

Выполнить скрипт (Подключаться бесплатной утилитой Database4net Закрывать ее после выполнения скрипта):

Update [MaxKnownRevisions]

set [MaxServerKnownOrdersSyncRevision] =1

(На 0 сбрасывать запрещено, а то все доставки с фронта удалятся и по новой придут с RMS с некорректными статусами)

\

После запустить фронт доставки.

\

Момент сноса БД фронта в логах выглядит так:

\

cash-server.log  

\

[2018-08-06 17:11:09,833] DEBUG [ 1] [LicenseServiceClient:LoadCachedInfo] - Cashed state loaded.

[2018-08-06 17:11:16,392] DEBUG [ 1] [BaseDataStorage`1:PrepareEnvironment] - Path to db: C:\Users\MyPOSeq\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.sdf

[2018-08-06 17:11:16,469] DEBUG [ 1] [BaseDataStorage`1:PrepareEnvironment] - Connection string: Persist Security Info = False; Data Source = C:\Users\MyPOSeq\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.sdf; File Mode = 'Read Write'; Max Database Size = 2048; SSCE:Default Lock Timeout=300000; Flush interval = 1

[2018-08-06 17:11:16,489] DEBUG [ 1] [BaseDataStorage`1:PrepareEnvironment] - Check and open db..

[2018-08-06 17:11:16,499] DEBUG [ 1] [BaseDataStorage`1:RecreateDatabaseAndTryRestoreDatabaseData] - Started restoring DB

[2018-08-06 17:11:17,050] DEBUG [ 1] [BaseDataStorage`1:RecreateDatabaseAndTryRestoreDatabaseData] - Creating clean DB

[2018-08-06 17:11:18,148] DEBUG [ 1] [EntitiesStorage:TryLoadFrontEntitiesFromFile] - Loading front entities from files

[2018-08-06 17:11:18,194] DEBUG [ 1] [EntitiesStorage:LoadFrontEntitiesFromCopiedDatabase] - Loading front entities from copied database

[2018-08-06 17:11:18,222] DEBUG [ 1] [BaseDataStorage`1:LockDbFile] - Database file 'C:\Users\MyPOSeq\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.sdf' succesfully  locked

[2018-08-06 17:11:18,233] DEBUG [ 1] [BaseDataStorage`1:PrepareEnvironment] - Db opened

[2018-08-06 17:11:18,538] DEBUG [ 1] [DbConnectionPool`3:AcquireConnectionFromPool] - EntitiesStorage: 1 pooled database connections.

...

[2018-08-06 17:12:04,828]  INFO [18] [EntitiesManager+FrontEntitiesManager:LoadEntities] - Trying to load front entities from database

[2018-08-06 17:12:12,803]  INFO [18] [EntitiesManager+FrontEntitiesManager:LoadEntities] - 0 front entities loaded

\

при этом в явном виде сброс ревизии виден и в front-update-service.log:

\

front-update-service.log  

\

[2018-07-17 09:45:18,448] DEBUG [LoadingScreenController] - Start init FrontUpdateService..

[2018-07-17 09:45:18,602] DEBUG [LoadingScreenController] - Loaded 17 entities, 0 deleted entities, current revision = 148658

[2018-07-17 09:45:18,603]  INFO [LoadingScreenController] - Started synchronization session df3b3c6b-5433-4bb7-af1a-ef0aef40b529

[2018-07-17 09:45:18,603] DEBUG [LoadingScreenController] - FrontUpdateService inited

[2018-07-17 09:45:18,636] DEBUG [LoadingScreenController] - Set revision to 148659 for 4f9b636b-4ed2-4fa2-92aa-1cde64656b48 FrontBalances

[2018-07-17 09:45:18,928] DEBUG [LoadingScreenController] - Set revision to 148660 for 2b64db10-5996-11de-8a39-0800200c9a66 SubstitutionCards

[2018-07-17 09:45:19,081] DEBUG [LoadingScreenController] - Set revision to 148661 for 3d49ab9e-5353-4f30-a67e-e3e80ee1e2f5 WaiterDebt

[2018-07-17 09:48:43,622] DEBUG [19] - Disposing: initialized=True, ServiceInstance=Resto.CashServer.Services.FrontUpdate.FrontUpdateService+MainCashFrontUpdateService

[2018-07-17 09:48:43,623]  INFO [19] - Stopped synchronization session df3b3c6b-5433-4bb7-af1a-ef0aef40b529

[2018-07-17 09:48:43,623] DEBUG [19] - Disposed

[2018-07-17 09:49:27,755] DEBUG [LoadingScreenController] - Start init FrontUpdateService..

[2018-07-17 09:49:27,854] DEBUG [LoadingScreenController] - Loaded 20 entities, 0 deleted entities, current revision = 148661

[2018-07-17 09:49:27,854]  INFO [LoadingScreenController] - Started synchronization session ac8580be-e32a-4789-8918-eac3b1e2e0bc

[2018-07-17 09:49:27,854] DEBUG [LoadingScreenController] - FrontUpdateService inited

[2018-07-17 09:52:35,867] DEBUG [30] - Disposing: initialized=True, ServiceInstance=Resto.CashServer.Services.FrontUpdate.FrontUpdateService+MainCashFrontUpdateService

[2018-07-17 09:52:35,867]  INFO [30] - Stopped synchronization session ac8580be-e32a-4789-8918-eac3b1e2e0bc

[2018-07-17 09:52:35,867] DEBUG [30] - Disposed

[2018-07-17 09:54:00,205] DEBUG [LoadingScreenController] - Start init FrontUpdateService..

[2018-07-17 09:54:00,270] DEBUG [LoadingScreenController] - Loaded 0 entities, 0 deleted entities, current revision = 0

[2018-07-17 09:54:00,270]  INFO [LoadingScreenController] - Started synchronization session a9304bf7-5d05-4e42-8a70-61760bbe6da9

[2018-07-17 09:54:00,270] DEBUG [LoadingScreenController] - FrontUpdateService inited

[2018-07-17 09:54:00,304] DEBUG [LoadingScreenController] - Set revision to 1 for 4f9b636b-4ed2-4fa2-92aa-1cde64656b48 FrontBalances

[2018-07-17 09:54:00,545] DEBUG [LoadingScreenController] - Set revision to 2 for 9fb33f3d-b5ca-4b70-93aa-d9fee8a9093d CafeSessions

[2018-07-17 09:54:00,664] DEBUG [LoadingScreenController] - Set revision to 3 for d61274a9-9120-40b6-bd17-fa815d4ef589 OperationalDay

[2018-07-17 09:54:00,727] DEBUG [LoadingScreenController] - Set revision to 4 for c7c6e688-d9ac-4b32-85a1-cac1577cb5ad PersonalSessions

!!!Частичное вмешательство в наши данные — не рекомендуется.

!!!Хотите что-то стирать - стирайте всё и начинайте с чистого листа. Всё — значит всё.

Дальнейший разбор по обстоятельствам: базы просто так не сносят, нужно разобраться, в чем была ошибка в то время.

Чтобы возобновить обмен, как правило приходится досносить всё и вся еще раз, на этот раз полностью или чинить, на что может потребовать большего время и для этого требуется создать задачу в ТП, приложив все данные

\

Типичные ошибки в логе  plugin-Resto.Front.Api.Delivery.log, которые помогут в диагностике и решения проблем.
-------------------------------------------------------------------------------------------------------------

\

В 6.2 были переработаны доставочные логи и более осмысленно возвращаются ошибки. В зависимости от версии iiko, ошибки могут видоизменятся, примеры:

запись в логе:

\

[2020-04-15 13:42:51,766]  INFO [10] - Terminal is not allowed.

\

это означает, что термина доставки не зарегистрирован на РМС, куда он подключается как терминал доставки,  и нужно сделать регистрацию.

\

запись в логе:

\

[2020-04-15 14:48:34,622]  INFO [ 9] - TZDB 2015g.

[2020-04-15 14:48:34,623]  INFO [ 9] - Time zone info:

Windows: Volgograd Standard Time

TZ:

[2020-04-15 14:48:34,739]  WARN [ 9] - Service call failed frontDeliveryOrders.registerDeliveryTerminalWithTimeZoneCheck: resto.validate.ValidationException: resto.frontDelivery.services.DeliveryOrdersFrontService.registerDeliveryTerminalWithTimeZoneCheck arg #1 terminalSettings: timeZoneInfo(resto.frontDelivery.dto.terminal.DeliveryTerminalTimeZoneInfoDto):

Field must be not null: tzId in class

resto.frontDelivery.dto.terminal.DeliveryTerminalTimeZoneInfoDto

[2020-04-15 14:48:34,740] ERROR [ 9] - Error while calling server method. ExceptionType = Resto.Data.RestoServerException, Message = resto.validate.ValidationException: resto.frontDelivery.services.DeliveryOrdersFrontService.registerDeliveryTerminalWithTimeZoneCheck arg #1 terminalSettings: timeZoneInfo(resto.frontDelivery.dto.terminal.DeliveryTerminalTimeZoneInfoDto):

Field must be not null: tzId in class resto.frontDelivery.dto.terminal.DeliveryTerminalTimeZoneInfoDto

\

означает что наша TZDB 2015g не знает часовой пояс на терминале. к примеру волгоградский часовой пояс появился в 2018 году и TZDB 2015g об этом не знает.

Решения данной проблемы заключается в замене аналогичного часового пояса или заменить tzdb.nzd в плагине доставки, использовать tzdb нужно такую же версию как у сервера.

https://nodatime.org/tzdb/index.txt

Та же всегда ставьте обновления, бывает что на windows7 не стоят обновления связанные с часовыми поясами и часовые пояса некорректно работают (К примеру доставку создали на 16:00, а во фронте она будет 15:00)

\

запись в логе:

\

Exception while converting server delivery (Id = 2bb1bbdb-cd3d-48d5-af08-466ba88ae5c5, Number = 80355)

Resto.Front.Api.V6.Exceptions.ConstraintViolationException: Size "1-3" (1e1e06e7-0b56-44f1-9341-6ac7bbf853a3) of scale "1\*3" (ffee31a7-911a-4ce3-87b7-834739ab7509) is specified, but template "схема для пиццы" (2159bba6-f6a7-60ae-0161-e5985c7a0692) has scale "Для пиццы " (34bdcb68-c30c-44f0-a03d-1b02ffb43116).

\

Означает что к блюду выбрали неверную шкалу размеров или схему модификаторов, такое бывает когда изменили блюдо и синхронизацию с Чейном произвел только один RMS КЦ. Решением в данном случае будет выполнить экстренный обмен со всеми точками.

\

запись в логе:

\

ERROR [ 7] - Exception while converting server delivery (Id = c332b436-7241-4c74-b39d-dbbd5f14ae48, Number = 95626)

Resto.Front.Api.V6.Exceptions.CannotAddInactiveProductException: Product "котлета" (16ab60b2-1e8a-4a9b-8973-0c3a82433d35) is inactive. Only active products can be added to order.

\

означает что данное блюдо удалено на РМС. И его требуется восстановить, на RMS куда подключен IikoFront (Не путать подключение как терминал доставки). Бывает в случаях когда в сети не все РМС обменялись данными с Чейном

\

Запись в логе:

\

ERROR [ 7] - Exception while converting server delivery (Id = 2d2fea02-c8e0-438a-8916-cfeb17a0856e, Number = 49226)

Resto.Front.Api.V6.Exceptions.EntityNotFoundException: IDiscountCard with id c8128c97-bd06-4e05-abdc-5961f0aacb79 not found.

\

Означает что присвоили карту гостю, которой еще нет в РМС, требуется сделать экстренный обмен RMS КЦ -> Чейн, Чейн ->RMS куда подключен iikoFront

\

Запись в логе: 

\

ERROR [16] - Exception while converting server delivery (Id = cc1608bc-8232-4176-93f2-9a3ac43d7468, Number = 48042)

Resto.Front.Api.V6.Exceptions.EntityUsingException: Payment type Наличные 2 (b2391acc-5674-4d03-83b5-609f4277735a) is deleted.

\

Означает что у заказа выбран удаленный тип оплаты, нужно его сменить в iikoOffice у доставки или разрешить этот тип оплаты для RMS куда подключен iikoFront

\

Запись в логе 

\

ERROR [21] - Exception while converting server delivery (Id = 99001394-5a19-4438-9e16-4d1a85c579fa, Number = 84838)

Resto.Front.Api.V6.Exceptions.ConstraintViolationException: Product “блюдо1” (eccbe204-b6b5-4e84-8126-f278c3acfd7a) isn't included in menu for order's table 1 (3487447a-c525-4e40-a2c5-ac8e2df7294c)

\

Означает, что данное блюдо не включено в  продажу на данном iikoFront (RMS куда подключен iikoFront). Требуется выполнить экстренный обмен в Чейне со всеми точками и детально потом разбираться с блюдом. Так как могли сделать приказ на RMS

\

Запись в логе:

\

 INFO [20] - Create new deliveryOrder with Id = 99001394-5a19-4438-9e16-4d1a85c579fa, DeliveryId = 7ed2b5ac-464c-4cad-a90a-5aea3fbea051, Number = 84838, ServerRevision = 50384

[2018-08-28 21:18:59,855] ERROR [20] - Exception while converting server delivery (Id = 99001394-5a19-4438-9e16-4d1a85c579fa, Number = 84838)

Resto.Front.Api.V6.Exceptions.ConstraintViolationException: Mandatory simple modifier “мод1” (4af443bc-c991-415a-85f2-e5ad4cd6c7f1) with minimum amount 1 is missing.

\

Означает, что у блюда не выбрали обязательный модификатор. Проблема может быть в том же как и с проблемой со схемами и размерностями

\

Запись в логе:

\

ERROR [20] - Exception while converting server delivery (Id = 82b38292-647c-47cf-b253-a4d6feeded55, Number = 85)

System.ArgumentException: Survey item(s) with id {0} was/were not found.

Имя параметра: dbd37ba8-98d4-49b4-a340-949b09af08e1

\

Означает что, создали новый текст отзыва и он еще не передался на RMS куда подключен iikoFront. Выполнить экстренный обмен со всеми точками

\
\

Запись в логе:

\

ERROR [13] - Error while calling server method. ExceptionType = Resto.Framework.Common.RestoServerException, Message = Cannot find entity of class User with id b7224fb9-49d5-440a-99d2-fc4e844be493.

\

Означает что назначен курьер, которого нету на фронте (в RMS куда подключен iikoFront), для того чтоб исправить, требуется выполнит обмен RMS КЦ -> Чейн, Чейн ->RMS куда подключен iikoFront. Так же бывает и наоборот, тогда порядок синхронизации в обратном направлении

\

4. Запросы по агрегаторам доставки проходят очень долго.

Это статья базы знаний [[Долгие запросы по агрегаторам]]

\
\
\
\
\
\
\
