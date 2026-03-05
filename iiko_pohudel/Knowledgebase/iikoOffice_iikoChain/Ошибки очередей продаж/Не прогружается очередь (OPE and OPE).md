---
title: Не прогружается очередь (OPE and OPE)
source: https://ru.iiko.help/articles/#!knowledgebase/236
publication: Knowledgebase
---

# Не прогружается очередь (OPE and OPE)

Данные с кассы не прогружаются на сервер, при этом в логах фронта ошибка вида (в зависимости от версии программы см. логи cash-server.log или update-tasks-queue.log) :

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR [23] [UpdateTasksQueueRx:SendUpdatesToServer:265] - Exception raised on updates processing: Resto.Framework.Common.RestoServerException: Unique constraint violation for 2012-02-26 00:00:00.000 OrderPaymentEvent@f944e359-b9d5-4c81-b20f-ee2c1d66f428 and 2012-02-26 00:00:00.000 OrderPaymentEvent@fbae3f1e-1f89-4486-9109-3ae131606352 at resto.utils.Exceptions.illegalState(Exceptions.java:93) ``` |

Возможная причина: при оплате заказа касса была внезапно выключена (сбой питания или кнопкой). При запуске касса восстановила заказ, который затем и оплачивался. В этом случае могут сформироваться два одинаковых события оплаты одного и того же заказа.

В конфигурационном файле фронта установить значение параметра в единицу:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <updateQueueMergedServerUpdateCount>1</updateQueueMergedServerUpdateCount> ``` |

Если очередь так и не прогружается, оформите заявку в службу тех.поддержки, прикрепите к заявке логи кассы и содержимое папки *%appdata%\iiko\CashServer\UpdateQueue*

После проверки не забудьте вернуть параметр обратно
