---
title: Platius: Ошибки плагина на фронте
source: https://ru.iiko.help/articles/#!knowledgebase/343
publication: Knowledgebase
---

# Platius: Ошибки плагина на фронте

**Ошибка "Плагин iiko.net получил некорректные настройки"**

|  |
| --- |
| `[``2013``-``07``-``15` `11``:``34``:``02``,``615``] ERROR [``27``] [IikoNetServiceFacade:Execute] - Ошибка при вызове метода сервиса. iikoNet service name not defined`  `Resto.CashServer.PaymentSystem.iikoNet.IikoNetConfigurationException: iikoNet service name not defined`  `` at Resto.CashServer.PaymentSystem.iikoNet.IikoNetServiceFacade.IikoNetChannelFactory.GetNewIikoNetServiceChannel(Nullable` ```1` `operationTimeout)`  `` at Resto.CashServer.PaymentSystem.iikoNet.IikoNetServiceFacade.<>c__DisplayClass5e` ```1``.<Execute>b__5d()`  `` at Resto.CashServer.PaymentSystem.iikoNet.IikoNetServiceFacade.InternalExecute[TService,TResult](Func` ```1` `` channelEvaluator, Func` ```2` `func, Boolean executeTransacted)`  `` at Resto.CashServer.PaymentSystem.iikoNet.IikoNetServiceFacade.Execute[T](Func` ```2` `func, Boolean executeTransacted)` |

Фронт получил настройки ТипаОплаты iikoNet, в них указано, что нужно использовать POS-сервер, но в настройках не указан адрес (url), куда обращаться.

Обычно происходит, когда плагинов iikoNet подключено несколько штук (например, один из плагинов был переименован, но расширение dll оставлено.) Лечится удалением дублированных dll-файлов плагинов из папки iikoRMS\Front.Net\Plugins

**Ошибка "Плагин iiko.net получил некорректные настройки"**

|  |
| --- |
| `[``2013``-``08``-``01` `14``:``50``:``08``,``583``] ERROR [Event Loop` `3``] [IikoNetCaller:Execute] - Ошибка при вызове метода сервиса. Unexpected exception. Value cannot be` `null``.`  `Parameter name: organizationExternalId` |

На фронт пришли некорректные настройки подключения к iikoNet.\
Необходимо заново настроить тип оплат iikoNet в бекофисе.

Если проблема воспроизводится после заполнения данных, завести заявку с описанием ошибки и логами фронта и POS сервера, если настроена работа через POS- server.

**Ошибка: "Нет связи/закрытые порты"**

|  |
| --- |
| `[``2013``-``07``-``07` `21``:``35``:``03``,``375``] ERROR [``20``] [IikoNetServiceFacade:Execute] - Ошибка при вызове метода сервиса. Ошибка соединения с сервисом. Прослушивание на http:``//iiko.net:9000/ не выполняла ни одна конечная точка, которая могла бы принять сообщение. Среди прочих причин это могло быть вызвано неправильным адресом или действием SOAP. Подробнее см. в описании InnerException (если имеется).`  `Невозможно разрешить удаленное имя:` `'iiko.net'`  `System.ServiceModel.EndpointNotFoundException: Прослушивание на http:``//iiko.net:9000/ не выполняла ни одна конечная точка, которая могла бы принять сообщение. Среди прочих причин это могло быть вызвано неправильным адресом или действием SOAP. Подробнее см. в описании InnerException (если имеется). ---> System.Net.WebException: Невозможно разрешить удаленное имя: 'iiko.net'` |

Нет связи с POS сервера по одному из портов 9000-9003 с сервером iikoNet или не настроен DNS в свойствах сетевого адаптера.

Необходимо открыть порты и проверить их доступность (например, при помощи telnet-клиента: *telnet iiko.net 9000*).

**Ошибка: "Нет связи/закрытые порты"**

|  |
| --- |
| `[``2013``-``07``-``30` `18``:``55``:``43``,``741``] ERROR [` `8``] [IikoNetServiceFacade:Ping] - Ping error: The request channel timed out attempting to send after` `00``:``00``:``15``. Increase the timeout value passed to the call to Request or increase the SendTimeout value on the Binding. The time allotted to` `this` `operation may have been a portion of a longer timeout.` |

Нет связи с Pos сервером по 9000 порту. Необходимо открыть порты и проверить их доступность (например, при помощи telnet-клиента).

**Ошибка с прерыванием связи.**

|  |
| --- |
| `[``2013``-``07``-``07` `01``:``38``:``19``,``483``] ERROR [``16``] [IikoNetServiceFacade:Execute] - Ошибка при вызове метода сервиса. Превышено время ожидания запроса к сервису.`  `System.TimeoutException: Клиенту не удалось завершить согласование безопасности в течение заданного периода ожидания (``00``:``00``:``59.9979999``). Текущим сегментом согласования является` `1` `(``00``:``00``:``59.9969999``). ---> System.TimeoutException: Тайм-аут канала запроса во время ожидания ответа после истечения` `00``:``00``:``59.9959998``. Увеличьте значение времени тайм-аута, передаваемое вызову при Request или увеличьте значение SendTimeout в Binding. Время, назначенное для выполнения этой операции, может быть составной частью более длинного тайм-аута. ---> System.TimeoutException: Во время запроса HTTP в "http:``//iiko.net:9000/" было превышено выделенное время ожидания для 00:00:59.9960000. Время, выделенное для выполнения этой операции, может быть частью более длительного тайм-аута. ---> System.Net.WebException: Запрос был прерван: Время ожидания операции истекло.` |

Обычно это временная ошибка, возникающая перед тем, как сервер станет недоступным. Если она воспроизводиться постоянно, и POS сервер и iiko.net доступны, то имеет смысл переместить POS сервер на другую машину. (С сервера на кассу, например. Другого решения этой сетевой проблемы пока не было найдено.)

**Ошибка "Unsecured fault"**

|  |
| --- |
| `[``2013``-``07``-``18` `16``:``39``:``24``,``119``] ERROR [` `4``] [IikoNetCaller:Execute] - Ошибка при вызове метода сервиса. Ошибка соединения с сервисом. An unsecured or incorrectly secured fault was received from the other party. See the inner FaultException` `for` `the fault code and detail.`  `An error occurred when verifying security` `for` `the message.`  `System.ServiceModel.Security.MessageSecurityException: An unsecured or incorrectly secured fault was received from the other party. See the inner FaultException` `for` `the fault code and detail. ---> System.ServiceModel.FaultException: An error occurred when verifying security` `for` `the message.` |

Время на машине с фронтом и главным сервером iiko.net различается более чем на 2 часа. Необходимо выставить корректное время.

**Ошибка "Сервис приложений в кластере недоступен"**

|  |
| --- |
| `[``2013``-``07``-``22` `09``:``49``:``51``,``576``] ERROR [``19``] [IikoNetCaller:Execute] - Ошибка при вызове метода сервиса. Непредвиденная ошибка при вызове метода сервиса.`  `` System.ServiceModel.FaultException` ```1``[System.ServiceModel.ExceptionDetail]: Could not connect to net.tcp:``//127.0.0.1:19000/. The connection attempt lasted for a time span of 00:00:01.0156250. TCP error code 10061: No connection could be made because the target machine actively refused it 127.0.0.1:19000. (Fault Detail is equal to An ExceptionDetail, likely created by IncludeExceptionDetailInFaults=true, whose value is:`  `System.ServiceModel.EndpointNotFoundException: Could not connect to net.tcp:``//127.0.0.1:19000/. The connection attempt lasted for a time span of 00:00:01.0156250. TCP error code 10061: No connection could be made because the target machine actively refused it 127.0.0.1:19000. ----> System.Net.Sockets.SocketException: No connection could be made because the target machine actively refused it 127.0.0.1:19000` |

Завести задачу и сообщить  о проблеме c сервером iiko.Net

**Ошибка "TCP error code 10061"**

|  |
| --- |
| `[``2013``-``07``-``23` `23``:``59``:``03``,``008``] ERROR [``21``] [IikoNetServiceFacade:Ping] - Ping error: Could not connect to http:`[`//192.168.0.26:9100/IikoNetPosConfiguration/`](http://192.168.0.26:9100/IikoNetPosConfiguration/)`. TCP error code 10061: Подключение не установлено, т.к. конечный компьютер отверг запрос на подключение 192.168.0.26:9100.` |

Либо пос-сервер не работает на этом порту, либо брендмауэр режет соединение.

Проверить, что служба POS-сервера запущена и доступна по соответствующему адресу при помощи telnet-клиента.

**Ошибка "Запрос исполняется слишком долго"**

|  |
| --- |
| `[``2013``-``08``-``05` `11``:``46``:``22``,``698``] ERROR [``53``] [IikoNetCaller:Execute] - Ошибка при вызове метода сервиса. Превышено время ожидания запроса к сервису.`  `System.TimeoutException: The request channel timed out` `while` `waiting` `for` `a reply after` `00``:``00``:``15``. Increase the timeout value passed to the call to Request or increase the SendTimeout value on the Binding. The time allotted to` `this` `operation may have been a portion of a longer timeout. ---> System.TimeoutException: The HTTP request to` `'http://192.168.1.20:9000/IikoNetPos'` `has exceeded the allotted timeout of` `00``:``00``:``15``. The time allotted to` `this` `operation may have been a portion of a longer timeout. ---> System.Net.WebException: The operation has timed out` |

Сервер доступен, но не может обработать запрос за 15 секунд (тормозит). Нужно завести задачу, указав название точки и кассу (на POS сервере как правило всё хорошо и пинги проходят).
