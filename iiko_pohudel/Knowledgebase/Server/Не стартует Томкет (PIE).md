---
title: Не стартует Томкет (PIE)
source: https://ru.iiko.help/articles/#!knowledgebase/279
publication: Knowledgebase
---

# Не стартует Томкет (PIE)

Служба iikoTomcat не стартует, в startup.log ошибка вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2012-09-07 19:03:01,854] INFO [Resto Executor] (resto.db.loaders.HibernateEntityLoader) Loading 144930 instances of class resto.back.accounting.AccountingTransaction [2012-09-07 19:03:12,586] INFO [Resto Executor] (org.hibernate.event.def.DefaultLoadEventListener) Error performing load command org.hibernate.ObjectNotFoundException: No row with the given identifier exists: [resto.back.store.ProductInventoryEvent#2b897b64-01bd-c6f4-0139-8072e9ec4211] ``` |

Ошибка говорит о том, что при загрузке проводок по инвентаризации обнаружилось, что нет ссылок на события инвентаризации.\
\
Решение:

1. Сделать бекап базы из менеджмент студии
2. Найти проблемные проводки скриптом:

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  PL/SQL |
   | ``` select * from AccountingTransaction where inventoryEvent_id not in(select id from ProductInventoryEvent) ``` |
3. Посмотреть в них номер документа и записать его ( поле num)
4. Удалить проводки скриптом:

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  PL/SQL |
   | ``` delete from AccountingTransaction where inventoryEvent_id not in(select id from ProductInventoryEvent) ``` |
5. Запустить службу iikoTomcat
6. Перепровести инвентаризацию с номером из пункта 3
