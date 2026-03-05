---
title: Типовые проблемы Platius
source: https://ru.iiko.help/articles/#!knowledgebase/350
publication: Knowledgebase
---

# Типовые проблемы Platius

Для начала прочти инструкцию по подключению iiko.net - <http://www.iiko.ru/products/documentation/> - может что забыл?

Внимательно прочти!

##### Когда что-то не работает:

Проверьте интернет

Проверьте доступность адресов [www.iiko.net](http://www.iiko.net/) (и www.iiko.biz)

Проверьте, что бонусная программа активна

Если вы смелый - загляните в логи кассы, плагина iiko.net или POS сервера - там должны быть понятные слова про ошибки, которые вы можете вылечить сами.

Пример:

1. в логах кассы есть файл iikonet.log, но внутри файла нет содержимого\
\
Это значит, что кто-то стер плагины iikoNet из папки плагинов фронта

2 В логах кассы "IikoNet is disabled or unavailable: IikoNet PaymentType not found" -

    Это значит  тип оплаты iikoNet не настроен.

Если iikoNet на кассе нестабильно работает:

Включите галочку "Использовать POS-сервер" в типе оплаты iikoNET! (потребуется  настройка  если POS сервер установлен не на сервере iikoRMS)

#### Не печатается QR-код (а промо печатается):

 Проверьте, что принтер поддерживает печать QR-кодов.

<http://www.seiko-instruments.de/files/thermal_printer_e_20012_13_monitor_1.pdf> - описание печатающих мехнизмов Seiko - там видно, какие умеют нативно печатать QR, а какие нет.

Какой печатающий механизм используется в принтере можно уточнить в описании принтера.

##### Гостю не начислился бонус

Проверить, что заказ закрыт (только на закрытые заказы начисляется бонус).

Гость может это проверить сам через личный кабинет iiko.net (меню-Кошельки-операции за последние 7 дней).

В следующий раз пусть ресторан предложит гостю сделать самопроверку, но у гостя есть неудобство - нет журнала операций - только суммы за последние несколько дней.

Проверить по журналу операций в iikoBiz (или попросить об этом ресторатора), что операция начисления была.

Проверить, что в логах плагина iiko-net и pos-сервера нет ошибок, касающихся этой ситуации. Если есть ошибки - они подскажут причину.

Если ничего не понятно - создать задачу в ServiceDesk с описанием включающим:

* дата и время проблемы (приблизительно - чтобы в логах искать в нужном месте)

* логи плагина поса и фронта(ВСЕ) обязательно должны присутствовать - iikonet.log, virtual-printer.log, cash-server.log, error.log

* указать номер организации (ее код преприятия в iikoNet (лучше) или название (чуть хуже))

* указать номер телефона гостя

* если нужно доначислить бонусы за реально закрытые им заказы - то разработка должна знать на какие заказы не прошли начисления (дать нам либо суммы этих заказов, либо еще как-то мы должны понять сколько надо доначислить)

#### Не печатаются промо-коды

Бонусная программа неактивна.

Не настроен подвал чека-пречека в бонусной программе.

#### Ресторан или партнер пишет что-то про тестовую организацию

Это сделано намерено!

Все организации создаются с признаком "Тестовая организация".

Этот признак снимает только модератор iikoBiz после юридического оформления документов: Договора и регламента о присоединении к услуге iikoNet.

Необходимо создать заявку в ServiceDesk. В заявке надо указать не только название, но и код организации в iikoNet.

#### Если в логах плагина iikoNet написано про timeout:

Ошибка при вызове метода сервиса. Превышено время ожидания запроса к сервису.\
System.TimeoutException: The request channel timed out attempting to send after 00:00:04.

Если ошибка именно про 4 секунды, нужно увеличить timeout до 15 секунд. Для этого изменить ключ OperationTimeoutSeconds в файле CashServer\iikoNet.front.config.xml.

Также это может быть ошибкой связи касса-pos - в этом случае надо убедиться что ПОС стоит в ресторане, а не на хостинге и что между кассой и ПОСом хорошая связь.

Если промо-коды выходят не на все квитанции об оплате заказа, пречеках и не на всех фискальных чеках, а логах POS -сервиса есть строки \
"UNIQUE KEY constraint 'UQ\_\_PosUserI\_\_85FB4E382F10007B'. Cannot insert duplicate ":\
==

[ReplicationScheduler\_Worker-10] ERROR - Could not synchronize database state with session

NHibernate.Exceptions.GenericADOException: could not execute batch command.[SQL: SQL not available] ---> System.Data.SqlClient.SqlException: Violation of UNIQUE KEY constraint 'UQ\_\_PosUserI\_\_85FB4E382F10007B'. Cannot insert duplicate key in object 'dbo.PosUserInfo'.

The statement has been terminated.

   at System.Data.SqlClient.SqlConnection.OnError(SqlException exception, Boolean breakConnection, Action`1 wrapCloseInAction)

   at System.Data.SqlClient.TdsParser.ThrowExceptionAndWarning(TdsParserStateObject stateObj, Boolean callerHasConnectionLock, Boolean asyncClose)

==\
Необходимо\
1. остановить iikoNETPos сервис\
2. выполнить SQL-скрипт на базе iikoNetPOS\
\
Stop iikoNETPos service first! - - comment

/\* begin comments block

USE [iikoNetPOS]

GO

DELETE FROM [dbo].[PosUserInfo]

update [dbo].[DBVersion] SET [ImportedRevision] = 0

Если SQL база POS-сервера iikoNetPOS  побилась:

Перенастроить тип оплаты базе iikoNET на работу без использования POS сервера

Если без POS все работает в штатном режиме, то на сервере РМС (или на сервере iikoNETPOS если таковой отдельно настроен)

1)      остановите работу сервиса iikoNetPOS

2)      Переименуйте папку логов C:\Program Files (x86)\iikoRMS\Server\iikoNet.Pos.WinService\logs

3)      Создайте бекап БД iikoNetPos

4)      Удалите БД iikoNetPos

5)      Запустите сервис iikoNetPOS, которая создаст новую БД

6)      в типе оплаты iikoNET установите галку «Использовать POS сервер»  и сохранить
