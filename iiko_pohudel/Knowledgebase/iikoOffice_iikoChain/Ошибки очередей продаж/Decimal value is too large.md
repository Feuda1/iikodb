---
title: Decimal value is too large
source: https://ru.iiko.help/articles/#!knowledgebase/198
publication: Knowledgebase
---

# Decimal value is too large

> [!NOTE]
> Ниже решение для версий iiko МЛАДШЕ 7.3.6

Ошибка возникает из-за сбоя Фискального регистратора - в один из вызовов он вернул неправильную сумму наличных в кассе.

Это можно отследить в логах агента:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [INFO-1512] CAtolDriver has completed a cash operation, s/n: 0100237, session: 1, sum: 1599.00, document: 26 (AtolDriver.cpp:220) .. [INFO-1512] CAtolDriver has completed a cash operation, s/n: 0100237, session: 1, sum: 12410000300.00, document: 27 (AtolDriver.cpp:220) .. [INFO-1512] CAtolDriver has completed a cash operation, s/n: 0100237, session: 1, sum: 1674.00, document: 27 (AtolDriver.cpp:220) ``` |

В логах CashServer будут ошибки такого содержания (значение actual: может меняться):

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR [UpdateTasksQueue] [UpdateTasksQueue:SendUpdatesToServer:263] - Exception raised on updates processing: Resto.Framework.Common.RestoException: entity: attributes: [3]: Decimal value is too large: valueNumber. Upper bound: 1.0E10, actual: 12309985630.0000 ``` |

Поиском во всех файлах ищем в UpdateQueue XML-ки, содержащие указанную сумму в рассматриваемом примере "12309985630.0000" после "*valueNumber*" (В зависимости от версии название поля может быть другим)

> [!WARNING]
> Необходимо забэкапить этот файл.

В найденном файле находим контейнер содержащий информацию об автокоррекции суммы в ФР.

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <i> <id>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</id> <type>UserEvent</type> <xml><?xml version="1.0" encoding="utf-8"?><r eid="416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c"><eventType>cashAutoCorrection</eventType><attributes><i><id><userEvent>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</userEvent><name>user</name></id><type>User</type><valueGuid>8431cd18-63a5-47b2-aa3b-a15e23b12cfd</valueGuid></i><i><id><userEvent>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</userEvent><name>terminal</name></id><type>Terminal</type><valueGuid>10ee7d03-4b53-6ee9-0126-80fff91d0c30</valueGuid></i><i><id><userEvent>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</userEvent><name>session</name></id><type>Int32</type><valueNumber>112</valueNumber></i><i><id><userEvent>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</userEvent><name>cashRegister</name></id><type>CashRegister</type><valueGuid>805dd52d-75ab-4158-af95-6933d580bbaf</valueGuid></i><i><id><userEvent>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</userEvent><name>sum</name></id><type>Decimal</type><valueNumber>12309985630.0000</valueNumber></i></attributes><xmlVideoData /><date>2010-05-18T13:54:09.058+05:00</date><revision>0</revision><id>416e8f3f-dc86-4f27-8f6b-e1f38ce15c6c</id></r></xml> <deleted>false</deleted> </i> ``` |

Вместо суммы 12309985630.0000 пишем 0

Сохраняем файл.

Исправленный файл подкладываем в *UpdateQueue* на кассе, заменяя оригинальный. Очередь должна начать подгружаться на сервер.
