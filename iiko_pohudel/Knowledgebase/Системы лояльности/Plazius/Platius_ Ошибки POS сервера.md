---
title: Platius: Ошибки POS сервера
source: https://ru.iiko.help/articles/#!knowledgebase/342
publication: Knowledgebase
---

# Platius: Ошибки POS сервера

**Проблемы на стороне POS-сервера**

**Ошибка: "SQL сервер недоступен"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``15` `17``:``27``:``55``,``885` `(``263542156``) [ReplicationScheduler_Worker-``10``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.RequestPromoCodesPoolJob`  `Resto.Card.Domain.Exceptions.DataAccessException: Can't get singleton entity of type iikoNet.Pos.Domain.PosSettings. ---> Spring.Transaction.CannotCreateTransactionException: Could not open Hibernate Session` `for` `transaction ---> System.Data.SqlClient.SqlException: A network-related or instance-specific error occurred` `while` `establishing a connection to SQL Server. The server was not found or was not accessible. Verify that the instance name is correct and that SQL Server is configured to allow remote connections. (provider: SQL Network Interfaces, error:` `26` `- Error Locating Server/Instance Specified)` |

Проверить, что windows-служба SQL Server обслуживающая БД iikoNetPOS запущена. (по умолчанию SQL Server (RESTO))

**Ошибка: "Невозможно создать файл БД"**

|  |  |
| --- | --- |
| 1  2  3  4  5  6 | `2013``-``07``-``15` `14``:``33``:``23``,``981` `(``16542980``) [``6``] DEBUG - DB is not available. Continue waiting` `for` `connection...`  `2013``-``07``-``15` `14``:``33``:``28``,``989` `(``16547987``) [``6``] DEBUG - Checking connection to DB`  `2013``-``07``-``15` `14``:``33``:``28``,``989` `(``16547987``) [``6``] DEBUG - Trying to open connection to master DB: Data Source=localhost\RESTO;Initial Catalog=master;Integrated Security=True`  `2013``-``07``-``15` `14``:``33``:``28``,``989` `(``16547987``) [``6``] DEBUG - Creating database: iikoNetPOS (create database iikoNetPOS)`  `2013``-``07``-``15` `14``:``33``:``28``,``989` `(``16547987``) [``6``] DEBUG - Cannot connect to DB: Cannot create file` `'c:\Program Files\Microsoft SQL Server\MSSQL10_50.RESTO\MSSQL\DATA\iikoNetPOS.mdf'` `because it already exists. Change the file path or the file name, and retry the operation.`  `CREATE DATABASE failed. Some file names listed could not be created. Check related errors.` |

SQL База данных POS сервера отсутствует, но создать он её не может, потому что файл с таким именем уже существует.

Решение - переместить не актуальные файлы БД и логов БД из папки, указанной в логах (например, 'c:\Program Files\Microsoft SQL Server\MSSQL10\_50.RESTO\MSSQL\DATA\iikoNetPOS.mdf').

**Ошибка: "Нет связи/закрытые порты"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``15` `04``:``47``:``11``,``932` `(``217898203``) [ReplicationScheduler_Worker-``8``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.RequestPromoCodesPoolJob`  `System.ServiceModel.EndpointNotFoundException: Could not connect to net.tcp:``//iiko.net:9002/iikoNetReplication. The connection attempt lasted for a time span of 00:00:21.0156250. TCP error code 10060: A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond 178.63.204.147:9002. ---> System.Net.Sockets.SocketException: A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond 178.63.204.147:9002` |

Нет связи по одному из портов 9000-9100. Необходимо открыть порты и проверить их доступность с машины с POS-сервером (например, при помощи telnet-клиента).

**Ошибка: "Отсутствуют DNS-записи для узла iiko.net"**

|  |  |
| --- | --- |
| 1 | `2012``-``12``-``14` `19``:``42``:``32``,``444` `(``19255967``) [ReplicationScheduler_Worker-``4``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.ImportNomenclatureJob System.ServiceModel.EndpointNotFoundException: Отсутствуют DNS-записи для узла iiko.net. ---> System.Net.Sockets.SocketException: Запрошенное имя верно, но данные запрошенного типа не найдены в System.Net.Dns.GetAddrInfo(String name) в System.Net.Dns.InternalGetHostByName(String hostName, Boolean includeIPv6) в System.Net.Dns.GetHostEntry(String hostNameOrAddress) в System.ServiceModel.Channels.DnsCache.Resolve(String hostName)` |

Машина с POS сервером не может найти dns-запись, соответствующую домену "iiko.net". Проходит само или лечится настройкой сетевого интерфейса. В качестве DNS сервера можно указать IP адреса публичных Google DNS-серверов: 8.8.8.8 и 8.8.4.4.

**Ошибка: "Неправильный код точки/пароль"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``15` `14``:``45``:``15``,``131` `(``60184``) [ReplicationScheduler_Worker-``2``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.RequestPromoCodesPoolJob`  `System.ServiceModel.Security.MessageSecurityException: An unsecured or incorrectly secured fault was received from the other party. See the inner FaultException` `for` `the fault code and detail. ---> System.ServiceModel.FaultException: Не верно указан пользователь/пароль.` |

Пароль, введённый в настройках типа оплат, не совпадает с паролем, введённым на сайте iiko.biz или неправильно введён 4 значный код торгового предприятия (код ТП), назначенный в iiko.Biz при подключении к услуге.

Необходимо привести в соответствие данные для подключения в iiko.biz (код точки + пароль) данным в типе оплат iikoNet (код точки + пароль). Узнать код ТП можно в личном кабинете или у менеджера с которым заключали договор.

**Ошибка: "Unsecured fault"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``18` `14``:``58``:``14``,``685` `(``600873774``) [ReplicationScheduler_Worker-``10``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.RequestPromoCodesPoolJob`  `System.ServiceModel.Security.MessageSecurityException: An unsecured or incorrectly secured fault was received from the other party. See the inner FaultException` `for` `the fault code and detail. ---> System.ServiceModel.FaultException: An error occurred when verifying security` `for` `the message.` |

Время на машине с посом и главным сервером iiko.net различается более чем на 2 часа. Необходимо выставить корректное время, проверить часовые пояса. (Чтобы время по UTC совпадало.)

**Ошибка: "Пустой код организации"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``15` `17``:``35``:``12``,``416` `(``443218``) [ReplicationScheduler_Worker-``6``] ERROR - Error` `while` `processing job iikoNet.Pos.Dal.Hibernate.PeriodicalTasks.Replication.ImportNomenclatureJob`  `System.ArgumentException: The username cannot be empty.` |

4значный код организации пустой. Так бывает, когда тип оплат iikoNet реплицируется из Чейна. Лечится заполнением настроек типа оплат в РМС корректными данными.

**Ошибка: "Смена кода организации"**

|  |  |
| --- | --- |
| 1  2 | `2013``-``07``-``15` `17``:``49``:``57``,``697` `(``341796``) [``6``] WARN - Не удалось обновить настройки.`  `Resto.Card.Domain.Exceptions.BusinessProcessException: OrganizationId changing not supported. To change id remove POS database first.` |

POS сервер уже был настроен на работу с точкой с другим кодом. Для продолжения работы остановить службу пос сервера iikoNetServer, удалить БД, и настроить тип оплаты iikoNet заново.

**Ошибка: Нулевой ID организации в заказе, застряла очередь**

2013-09-02 11:28:14,488 (11055176) [23] WARN  - Cannot save order payed event\
Resto.Card.Domain.Exceptions.DataAccessException: Can't save or update entity iikoNet.Pos.Domain.PosOrderInfo. ---> Spring.Dao.DataIntegrityViolationException: not-null property references a null or transient value iikoNet.Pos.Domain.PosOrderInfo.PromoCode ---> NHibernate.PropertyValueException: not-null property references a null or transient value iikoNet.Pos.Domain.PosOrderInfo.PromoCode\

Завести заявку с указанием ошибки и подключений к кассам и POS серверу.

**Предупреждение: не настроен POS**

|  |  |
| --- | --- |
| 1  2 | `2013``-``08``-``13` `16``:``02``:``38``,``041` `(``138666730``) [ReplicationScheduler_Worker-``1``] DEBUG - Pos settings not found. Perform POS-server configure first.`  `2013``-``08``-``13` `16``:``02``:``38``,``041` `(``138666730``) [ReplicationScheduler_Worker-``4``] DEBUG - Pos settings not found. Perform POS-server configure first.` |

POS не получил настройки

0)     На фронте должны быть плагины iiko.Net

1)      Фронт должен быть запущен (POS получает настройки от него)

2)      Проверить связь между сервером RMS и фронтом (синий глаз) и при помощи telnet-клиента связь с машины фронта до POS-сервера по порту 9100. Если связи нет - восстановить.

3)      Изменить один параметр не типа оплаты iikoNet, а настроек iikoNet, которые в GUI выглядят как часть типа оплат. Например, галочку «Использовать POS-сервер»

* Снять галочку использовать POS в настройках типа оплаты, сохранить тип оплаты
* Поставить галочку, сохранить тип оплаты
* Подождать пару минут. (при перезагрузке фронта происходит принудительное обновление настроек POS)

4)      Если не заработало – смотреть логи, сначала CashServer, что фронт получал update c одним объектом.  Затем – лог плагина iikoNet, что он попытался сконфигурировать POS-сервер с новыми параметрами.

Если в логах не найдено таких записей, значит предыдущие шаги были выполнены неправильно. ==> При появлении этих записей iikoNet заработает или возникнет новая ошибка.

**Только для версий выше 3.8.5:**

**POS настроен, заказы медленно обрабатываются, в логах POS проявляются ошибки**:\
В логе POS-сервера \
YYYY-MM-DD 17:28:14,664 [60] DEBUG - Calling TryActivateKeyword()...\
YYYY-MM-DD 17:28:29,683 [60] ERROR - Exception occurred: \
System.TimeoutException: The request channel timed out while waiting for a reply after 00:00:05.6967873. Increase the timeout value passed to the call to Request or increase the SendTimeout value on the Binding. The time allotted to this operation may have been a portion of a longer timeout. ---> System.TimeoutException: The HTTP request to 'http://iiko.net:9000/' has exceeded the allotted timeout of 00:00:05.6960000. The time allotted to this operation may have been a portion of a longer timeout. ---> System.Net.WebException: The operation has timed out

[102] ERROR - Exception occurred: \
System.ServiceModel.ServerTooBusyException: Server 'http://iiko.net:9000/' sent back a fault indicating it is too busy to process the request. Please retry later. Please see the inner exception for fault details. ---> System.ServiceModel.FaultException: There are too many active security negotiations or secure conversations at the service. Please retry later.

В качестве решения можно попробовать изменить порт подключения POS <-> основной сервер с 9000 на 9003:

1. перейти в папку конфигов в POS-сервера по пути : C:\Program Files (x86)\iikoRMS\Server\iikoNet.Pos.WinService\Config
2. создать бекап (копию) файла  serviceModel.Client.config
3. отредактировать файл serviceModel.Client.config
4. Нужно раскомментировать узел, помеченный "Debug mode" и закомментировать узел, что над ним (IikoNetService):\
   \
   <endpoint address="http://iiko.net:9000/" binding="customBinding" bindingConfiguration="SecuredBinding" contract="iikoNet.Service.Contracts.Front.IIikoNetService" name="IIikoNetService" behaviorConfiguration="SecuredBehavior">\
   <identity>\
   <certificate encodedValue="AwAAAAEAAAAUAAAA8U5jpRDh+N949ufXtg2lig5ZDNkgAAAAAQAAAB8CAAAwggIbMIIBhKADAgECAhABRTv6XxkHj02V6KZmWMFqMA0GCSqGSIb3DQEBBAUAMBMxETAPBgNVBAMTCGlpa28ubmV0MB4XDTEwMTIwMzE1MDAyN1oXDTM5MTIzMTIzNTk1OVowEzERMA8GA1UEAxMIaWlrby5uZXQwgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBALUtbuxd+zC4Qywq1hXmHfYpVdr7Q1zlieDHqgaI+BClTazYmNcCEvYNNFAV6n9qEDsMZnSxuir8OA9LyIlol9wGxXcI5ZJGMynvAdW1eiyeN9WIkDMyCkP93qgxSNoWC7X3CuwIbrnXjdRPvsFTgFDjb/rTYCV/k0WtTniSQhHBAgMBAAGjcDBuMCYGCisGAQQBgjcCAQoEGDAWoBSAEmh0dHA6Ly93d3cuaWlrby5ydTBEBgNVHQEEPTA7gBCOG3rvLMHzEalZlK6jSmtNoRUwEzERMA8GA1UEAxMIaWlrby5uZXSCEAFFO/pfGQePTZXopmZYwWowDQYJKoZIhvcNAQEEBQADgYEAkmHTsCcLRvRTjBtVv+x9KfE4H6rVRcP6mvYyc1IUFvyrhueqkoKpxyGPy5BPFrfTPiTQ8PMohZcXqBv5wcI70oLjlruG9euYrrGQnay8WpdX/ZLIYid14/hhubBuWBRZI8QOrduPIIMdu5thw7GaMCh8R7jFzYzLBL1WT3sXxr8="/>\
   </identity>\
   </endpoint>

             должно получиться:

    <!-- Debug mode -->\
    <!--\
    <endpoint address="<http://iiko.net:9000/>" binding="customBinding" bindingConfiguration="SecuredBinding" contract="iikoNet.Service.Contracts.Front.IIikoNetService" name="IIikoNetService" behaviorConfiguration="SecuredBehavior">\
        <identity>\
            <certificate encodedValue="AwAAAAEAAAAUAAAA8U5jpRDh+N949ufXtg2lig5ZDNkgAAAAAQAAAB8CAAAwggIbMIIBhKADAgECAhABRTv6XxkHj02V6KZmWMFqMA0GCSqGSIb3DQEBBAUAMBMxETAPBgNVBAMTCGlpa28ubmV0MB4XDTEwMTIwMzE1MDAyN1oXDTM5MTIzMTIzNTk1OVowEzERMA8GA1UEAxMIaWlrby5uZXQwgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBALUtbuxd+zC4Qywq1hXmHfYpVdr7Q1zlieDHqgaI+BClTazYmNcCEvYNNFAV6n9qEDsMZnSxuir8OA9LyIlol9wGxXcI5ZJGMynvAdW1eiyeN9WIkDMyCkP93qgxSNoWC7X3CuwIbrnXjdRPvsFTgFDjb/rTYCV/k0WtTniSQhHBAgMBAAGjcDBuMCYGCisGAQQBgjcCAQoEGDAWoBSAEmh0dHA6Ly93d3cuaWlrby5ydTBEBgNVHQEEPTA7gBCOG3rvLMHzEalZlK6jSmtNoRUwEzERMA8GA1UEAxMIaWlrby5uZXSCEAFFO/pfGQePTZXopmZYwWowDQYJKoZIhvcNAQEEBQADgYEAkmHTsCcLRvRTjBtVv+x9KfE4H6rVRcP6mvYyc1IUFvyrhueqkoKpxyGPy5BPFrfTPiTQ8PMohZcXqBv5wcI70oLjlruG9euYrrGQnay8WpdX/ZLIYid14/hhubBuWBRZI8QOrduPIIMdu5thw7GaMCh8R7jFzYzLBL1WT3sXxr8="/>\
        </identity>\
    </endpoint -->

    <endpoint address="net.tcp://iiko.net:9003/"\
              binding="customBinding"\
              bindingConfiguration="CustomUnsecuredTcpBinding"\
              contract="iikoNet.Service.Contracts.Front.IIikoNetService"\
              name="IIikoNetService"\
              behaviorConfiguration="UnsecuredTcpServiceBehavior">\
    </endpoint>

     5. Перезапустить POS сервер

Если Вы не нашли описания своей ошибки, то Вам крупно повезло и есть шанс дать ошибке собственное имя, но для этого необходимо завести задачу, описать сценарий возникновения ошибки и приложить логи.

**Ошибка: не пишутся логи POS-сервера (только для 3.9.2):** Логи пишутся в директорию C:\Logs\IikoNetPos

===

2015-03-16 16:37:20,249 (116103) [3] ERROR - Истекло время ожидания (Timeout). Время ожидания истекло до завершения операции или сервер не отвечает.\
2015-03-16 16:37:20,249 (116103) [3] WARN  - System.ComponentModel.Win32Exception (0x80004005): Время ожидания операции истекло\
2015-03-16 16:37:20,249 (116103) [3] ERROR - Время ожидания операции истекло\
2015-03-16 16:37:20,252 (116106) [3] WARN  - System.Data.SqlClient.SqlException (0x80131904): Истекло время ожидания (Timeout). Время ожидания истекло до завершения операции или сервер не отвечает. ---> System.ComponentModel.Win32Exception (0x80004005): Время ожидания операции истекло\
   в System.Data.SqlClient.SqlConnection.OnError(SqlException exception, Boolean breakConnection, Action`1 wrapCloseInAction)

\
