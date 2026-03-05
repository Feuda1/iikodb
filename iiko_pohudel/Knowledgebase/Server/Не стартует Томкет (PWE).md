---
title: Не стартует Томкет (PWE)
source: https://ru.iiko.help/articles/#!knowledgebase/280
publication: Knowledgebase
---

# Не стартует Томкет (PWE)

В startup.log'e наблюдается ошибка вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR <        ><><>[Resto Executor](r.RestoRuntimeManager) Failed to start resto.RestoException: Cannot load entities of class resto.back.accounting.AccountingTransaction Caused by: org.hibernate.ObjectNotFoundException: No row with the given identifier exists: [resto.back.store.ProductWriteoffEvent#071ccba5-a14f-efc1-017a-89fcb7f33cc5] ``` |

Это означает, что при загрузке проводок по Акту реализации обнаружилось, что нет ссылок на события списания продуктов.\
\
Решение:

1. Сделать бекап базы из менеджмент студии
2. Найти проблемные проводки скриптом:

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  PL/SQL |
   | ``` select * from AccountingTransaction where writeoff_id not in (select ID from ProductWriteoffEvent) ``` |
3. Посмотреть в них номер документа и записать его (поле num)

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  PL/SQL |
   | ``` select distinct num from AccountingTransaction where writeoff_id not in (select ID from ProductWriteoffEvent) ``` |
4. Удалить проводки скриптом:

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  PL/SQL |
   | ``` delete from AccountingTransaction where writeoff_id not in (select ID from ProductWriteoffEvent) ``` |
5. Запустить службу iikoTomcat
6. Перепровести Акт реализации с номером из пункта 3
