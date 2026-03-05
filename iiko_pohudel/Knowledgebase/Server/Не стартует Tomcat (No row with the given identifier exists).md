---
title: Не стартует Tomcat (No row with the given identifier exists)
source: https://ru.iiko.help/articles/#!knowledgebase/429
publication: Knowledgebase
---

# Не стартует Tomcat (No row with the given identifier exists)

Томкет не стартует, в логе запуска ошибки вида:

[2015-10-19 10:36:34,426] INFO [Resto Executor] (resto.db.loaders.HibernateEntityLoader) Loading instances of AccountingTransaction\
[2015-10-19 10:36:39,917] INFO [Resto Executor] (org.hibernate.event.def.DefaultLoadEventListener) Error performing load command\
org.hibernate.ObjectNotFoundException: не: [resto.back.employees.EmployeeAttendanceEntry#545d4c1d-93ef-402d-a3ea-4c91276d87f9]\
at org.hibernate.impl.SessionFactoryImpl$2.handleEntityNotFound(SessionFactoryImpl.java:419)\
at org.hibernate.event.def.DefaultLoadEventListener.load(DefaultLoadEventListener.java:171)

В базе оказались проводки начисления оплаты за явки, которых нет в базе.

Просто так такая ошибка не возникает.

Либо база повреждена, либо причиной может быть внезапная остановка томкета в процессе удаления явок в бек-офисе.

Для начала желательно выполнить статью 90 БЗ.

Если проблем в базе нет, то:

1.Снимите бекап базы

2. Выполните на базе скрипты:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` delete from AccountingTransaction where attendanceEntry_id is not NULL and attendanceEntry_id not in ( select id from EmployeeAttendanceEntry) ``` |

-- на версиях 4.х\
truncate table AccountingTransactionSumm

На версиях 5.5.х и выше

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` TRUNCATE TABLE ATransactionBalance; TRUNCATE TABLE ATransactionSum; TRUNCATE TABLE ATransactionSumSession; ``` |

\
\
Потом запускайте томкет.
