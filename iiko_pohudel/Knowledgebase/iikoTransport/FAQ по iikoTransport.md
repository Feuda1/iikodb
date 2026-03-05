---
title: FAQ по iikoTransport
source: https://ru.iiko.help/articles/#!knowledgebase/554
publication: Knowledgebase
---

# FAQ по iikoTransport

* ***Какие логи смотреть при ошибках с iikoTransport?***

При проблемах с подключением к транспорту сначала нужно выяснить где проблема – на сервере / фронте или и там и там.

Проверяем подключение – если подключение на сервер не было установлено (красный кружок) – то нужны серверные логи: startup.log и full.log и лог серверного транспортного плагина  rms-integration.log (находится тут iikoRMS\Server\Tomcat9\logs)

Если проблема на фронте (оранжевый кружок) – все логи фронта.

![](_media/270-2021-05-17-1.png)

* ***Не запускается транспортный плагин на фронте:***
* [2022-08-24 13:28:36,020]  INFO [ 1] - Host terminal group: name ТПД, id d8cdca0f-14f5-4ec6-b45c-eeb8229ddfa3; Host terminal: name **192.168.10.50**, id d7502dcf-f3f2-33a4-016f-dce1009f474a; **Host terminal pos**: **name Точка продаж ТПД**, id 715f9a82-201c-41a8-a351-aaffa6af8847; **Main terminal**: name **192.168.10.1**, id 016cdce1-ccfc-6f8b-0166-67b0d0424040; Is this terminal main: False.

  [2022-08-24 13:28:36,020]  INFO [ 1] - **The terminal is not main terminal in the group** (this terminal id = d7502dcf-f3f2-33a4-016f-dce1009f474a, main terminal id = 016cdce1-ccfc-6f8b-0166-67b0d0424040).

  [2022-08-24 13:28:36,020]  INFO [ 1] - **Plugin requested for shutdown** (The terminal is not main terminal in the group (this terminal id = d7502dcf-f3f2-33a4-016f-dce1009f474a, main terminal id = 016cdce1-ccfc-6f8b-0166-67b0d0424040).)

  \

  Здесь 192.168.10.50 - название терминала и  Точка продаж ТПД название компьютера

  Необходимо проверить что фронт - ГК по логу cash-server.log.

  [2022-08-24 13:27:17,707]  INFO [LoadingScreenController] [MainCashService:PrintState] - **Is MainCash: True**

  Либо такие строки в логе:

  [2024-12-11 12:40:17,439] WARN [ 1] - **There is no point of sale in group.**

  [2024-12-11 12:40:17,439] INFO [ 1] - **The terminal is not main terminal in the group** (this terminal id = c502eaac-6864-7754-018f-7618822c9870, main terminal id = c502eaac-6864-7754-018f-7618822c414d).

  [2024-12-11 12:40:17,440] INFO [ 1] - Plugin requested for shutdown (The terminal is not main terminal in the group (this terminal id = c502eaac-6864-7754-018f-7618822c9870, main terminal id = c502eaac-6864-7754-018f-7618822c414d).)

  \

  **Решение:**

  нужно закрыть КС внутри группы и сменить главный терминал с 192.168.10.1,  на 192.168.10.50 (названия из примера). Выполнять при закрытых КС внутри группы т.к. будет инициирован сброс БД фронта (обязательно проверяйте дополнительно если ли банкеты и тд, сохраняйте копию БД фронта заранее)

  \

  ***Проблема: В логах ошибки подключения к очереди:***

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  Code |
  | ``` [2024-08-23 10:23:31,855] ERROR [16] - Problem consume: [queue: transport.front.in.b5769004-184e-4a1c-b736-357719accead] RabbitMQ.Client.Exceptions.OperationInterruptedException: The AMQP operation was interrupted: AMQP close-reason, initiated by Peer, code=404, text='NOT_FOUND - no queue 'transport.front.in.b5769004-184e-4a1c-b736-357719accead' in vhost '/'', classId=60, methodId=20 ``` |

  **Решение: Инструкции по восстановлению взаимодействия фронтов и РМСов с транспортом:**

  **Для РМС:**

  + определить наличие проблемы можно в ЛК, строка "Обмен серверного плагина с Cloud API" будет красной
  + в ЛК снять галочку "Разрешить выгрузку справочников в Cloud API"
  + нажать "Сохранить"
  + восстановить галочку "Разрешить выгрузку справочников в Cloud API" и все галочки для фронтов (для каких требуется обмен с транспортом), т.к. они слетят при снятии галочки "Разрешить выгрузку справочников в Cloud API"
  + опять нажать "Сохранить"

  **Для фронтов:**

  + определить наличие проблемы можно по тому, что отправляемые на него заказы не создаются, отмечаются как ошибочные по таймауту
  + перезапустить фронт. Если перезапуск не помог, то выполнить следующие шаги
  + в ЛК снять галочку для фронта
  + нажать "Сохранить"
  + восстановить галочку для фронта
  + опять нажать "Сохранить"***\***
* ******Проблема:***Не работает обмен Chain/RMS с ЕЦО. В  rms-integration-updater.log повторяется запись вида:***\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2021-10-21 18:29:47,221 [ERROR] [ask-scheduler-2] <To6wq7Jc> [.u.NewVersionChecker]: Exception occurred while getting token java.lang.RuntimeException: Token request failed. Method: 'RmsTokenClient#login(String,String)', response: HTTP/1.1 403 access-control-allow-credentials: true access-control-allow-headers: origin, content-type, accept, authorization, X-Resto-CorrelationId access-control-allow-methods: GET, POST, PUT, DELETE, OPTIONS, HEAD access-control-allow-origin: * content-type: text/plain;charset=UTF-8 date: Thu, 21 Oct 2021 13:29:47 GMT vary: Accept-Encoding  feign.httpclient.ApacheHttpClient$1@31630032 at resto.token.RmsTokenClientErrorDecoder.decode(RmsTokenClientErrorDecoder.java:10) at feign.SynchronousMethodHandler.executeAndDecode(SynchronousMethodHandler.java:138) at feign.SynchronousMethodHandler.invoke(SynchronousMethodHandler.java:76) at feign.ReflectiveFeign$FeignInvocationHandler.invoke(ReflectiveFeign.java:103) at com.sun.proxy.$Proxy231.login(Unknown Source) at resto.token.RmsTokenClient.login(RmsTokenClient.java:16) at java.lang.invoke.MethodHandle.invokeWithArguments(Unknown Source) at feign.DefaultMethodHandler.invoke(DefaultMethodHandler.java:60) at feign.ReflectiveFeign$FeignInvocationHandler.invoke(ReflectiveFeign.java:103) at com.sun.proxy.$Proxy231.login(Unknown Source) at resto.update.NewVersionChecker.getToken(NewVersionChecker.java:165) at resto.update.NewVersionChecker.check(NewVersionChecker.java:79) at resto.StartupBootstrapper.checkForNewVersion(StartupBootstrapper.java:74) at org.springframework.scheduling.support.DelegatingErrorHandlingRunnable.run(DelegatingErrorHandlingRunnable.java:54) at java.util.concurrent.Executors$RunnableAdapter.call(Unknown Source) at java.util.concurrent.FutureTask.runAndReset(Unknown Source) at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(Unknown Source) at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(Unknown Source) at java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source) at java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source) at java.lang.Thread.run(Unknown Source) ``` |

\

\

***Решение:***

Для клиентов не в iikoCloud нужна лицензия iikoCloud API на каждый ресторан. Проверить наличие модулей в лицензии - REST\_API(2000) и REST\_API\_V3(2400) для каждого ресторана. Выдать недостающие лицензии.

> [!NOTE]
> Тариф **iikoCloud 2014 Start** и тп тарифы 2014 года не содержит лицензий для работы Web и Transport. Модули REST\_API(2000) и REST\_API\_V3(2400) докупаются отдельно.

\

* ********Проблема:***В логе транспортного плагина на фронтеTerminal group with ExternalId=\*\*\*\* doesn't exist:*****

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2021-04-29 15:53:39,907]  INFO [ 1] - Trying to connect to iikoTransport. [2021-04-29 15:53:40,008]  INFO [ 1] - Call: https://ts-ru.iiko.services/api/ExternalSystem/Handshake. Try: 1 of 1. Request: {  "appType": 0,  "fingerPrints": "cd68bbcacfb325436a69589627d2edfe7d53da2b416606b33ff1ebe0ca295ad6;994e2da2-df95-4e41-88e2-14a467ac95d9",  "secret": "passFront",  "version": "7.3.6017.0",  "timeZoneInMinutes": 180 } [2021-04-29 15:53:40,086]  INFO [ 1] - Instance of “Resto.Front.Api.iikoTransport.IikoTransportPlugin” created [2021-04-29 15:53:40,087]  INFO [ 1] - Initialized as V7 plugin. [2021-04-29 15:53:40,509] ERROR [ 8] - Call: https://ts-ru.iiko.services/api/ExternalSystem/Handshake. Try 1 of 1. UserException type: iikoTransport.TransportService.Contracts.Exceptions.ExchangeDisabledException. Message: Terminal group with ExternalId=994e2da2-df95-4e41-88e2-14a467ac95d9 doesn't exist.. ``` |

из стартап лога:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2021-04-23 19:35:06,189  INFO <        ><><>[Resto Executor](r.RestoRuntimeManager) Server summary info: Company name: Название РМС на партнерс CRM ID: 6****0 Installation id: 190856199365026228472219390130899236698 ``` |

***Installation id*** должен быть в виде гуида в нижнем регистре, в примере - это строка:

*Installation id: 190856199365026228472219390130899236698****\***

*решение:*\
UPDATE entity\
SET xml = replace(CAST(xml AS nvarchar(max)), '190856199365026228472219390130899236698', LOWER(NEWID())),\
revision = (select revision from DBVersion) +1\
WHERE xml LIKE '%<installationId>190856199365026228472219390130899236698</installationId>%'

* ******Проблема:***HTTP/1.1 400***

Ошибка в логе серверного плагина rms-integration.war (Лог тут: iikoRMS\Server\Tomcat9\logs\rms-integration.log): 

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2020-06-09 23:04:15,736 [ERROR] [ask-scheduler-1] <SUjwLnBF> [.u.NewVersionChecker]: Exception occurred while getting token java.lang.RuntimeException: Token request failed. Method: 'RmsTokenClient#login(String,String)', response: HTTP/1.1 400 connection: close content-language: ru content-type: text/html;charset=utf-8 date: Tue, 09 Jun 2020 20:04:15 GMT transfer-encoding: chunked vary: accept-encoding  feign.httpclient.ApacheHttpClient$1@4968c4d4 at resto.token.RmsTokenClientErrorDecoder.decode(RmsTokenClientErrorDecoder.java:10) at feign.SynchronousMethodHandler.executeAndDecode(SynchronousMethodHandler.java:138) at feign.SynchronousMethodHandler.invoke(SynchronousMethodHandler.java:76) at feign.ReflectiveFeign$FeignInvocationHandler.invoke(ReflectiveFeign.java:103) at com.sun.proxy.$Proxy235.login(Unknown Source) at resto.token.RmsTokenClient.login(RmsTokenClient.java:16) at java.lang.invoke.MethodHandle.invokeWithArguments(Unknown Source) at feign.DefaultMethodHandler.invoke(DefaultMethodHandler.java:60) at feign.ReflectiveFeign$FeignInvocationHandler.invoke(ReflectiveFeign.java:103) at com.sun.proxy.$Proxy235.login(Unknown Source) at resto.update.NewVersionChecker.getToken(NewVersionChecker.java:165) at resto.update.NewVersionChecker.check(NewVersionChecker.java:79) at resto.StartupBootstrapper.checkForNewVersion(StartupBootstrapper.java:44) ``` |

Может возникать из-за того что плагин rms-integration.war (который находится тут iikoRMS\Server\Tomcat9\webapps) не может подключиться к самому серверу, так как подключение идет по имени компьютера.

В примере в имени компьютера были запрещённые символы, которые уже запрещены в windows 10.

Если попытаться перейти по адресу компьютеру <http://deputy_chief:8080/resto> - то вместо привычного веб-интерфейса будет ошибка:

![](_media/270-2021-05-17-2.png)

***Решение:***

Убрать из имени компьютера все символы (оставив только буквы) и перезапустить компьютер.

\

* ***Проблема: Не отображаются изменения статусов доставочных заказов через транспорт, Delivery Man не получает сведения об актуальных доставках***

Разбираем лог фронтового транспортного плагина plugin-Resto.Front.Api.iikoTransport.**V7Preview6**.log (находится в ~\AppData\Roaming\iiko\CashServer\Logs)\
 Проверяем что версия плагина **Preview6**

```
[2021-11-16 09:32:47,231] INFO [ 1] - Starting iikoTransport plugin for group Основная группа (здесь указывается id терминальной группы).\
[2021-11-16 09:32:47,750] INFO [ 1] - Api [Resto.Front.Api.V7Preview6] version [7.6.6015.0].\
[2021-11-16 09:32:47,750] INFO [ 1] - Plugin [Resto.Front.Api.iikoTransport] version [7.600.10.31063].
```

Далее ищем по фразе  

**Request to send DeliveryOrders updates starting from revision** xxxxxxx to iikoCloud.

где xxxxxxx  - неизменное значение на протяжении всего лога

***Решение:***

Автосброс зависшей ревизии исправлен для Resto.Front.Api.V7**Preview7**с версии 7.7. и выше

Для версий ниже - задачу с указанием id терминальной группы - берем значение из лога трн плагина фронта как в примере

\

* ***Проблема: Не отображаются доставки в приложении Driver App и на радаре iikoWeb***

Обмен с Driver App не будет работать если в транспорте для api логина Driver App задан специальный маркер ("**источник заказа**" или SourseKey). Данный маркер работает как фильтр и транспорт возвращает только те заказы которые были созданы данным api логином. Так как api логин Driver App никогда не создает заказы, а только работает с уже созданными, то приложение получит пустой список при наличии источника заказа в api логине.

Иными словами, поле "источник заказа" нужно чтобы ограничить видимость заказов для внешней интеграции (например для DC (DeliveryClub), который должен видеть только свои заказы).\
В остальных случаях **"источник заказа" указывать не нужно**.\
 В логах DM ошибка вида:

```
11/15/2021 23:59:58.381: [Warning] [iikoConnectionService] [HTTP] - Response status code: Unauthorized. URL: https://api-ru.iiko.services/api/1/mobile/sync. Content:\
{\
"correlationId": "38cec594-b309-42bc-b763-456e5bba1577",\
"errorDescription": "There is no session with id = 15434f8a-9d3d-4166-945b-a46032272843 or session belongs to another ApiClient."
```

\
***Решение:*** Для ApiLogin'а Driver App в iikoWeb в разделе настроек iikoTransport очистить поле "источник заказа".
