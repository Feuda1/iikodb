---
title: Повреждена база фронта entities.sdf
source: https://ru.iiko.help/articles/#!knowledgebase/496
publication: Knowledgebase
---

# Повреждена база фронта entities.sdf

> [!NOTE]
> Смотрите также [[SqlCeRepairTools (автоисправление БД фронта)]] статью для восстановления фронтовых баз через утилит RepairTools с графическим UI

Повреждена база фронта entities.sdf

Сообщение об ошибке может быть, например, такое:

> [!WARNING]
> "FATAL [ 1] [MainController:UnhandledException] - Unhandled exception System.Data.SqlServerCe.SqlCeException (0x80004005): The current row was deleted"

Исправление:

1. Скачиваем (или берём из прикреплённого к статье файла) утилиту [SqlCeCmd](/resources/Storage/knowledgebase/SqlCeCmd40.exe)   <https://github.com/ErikEJ/SqlCeCmd/releases>
2. Рядом кладём повреждённую *entities.sdf*
3. Выполняем команды: проверить базу на ошибки, утилита запускается через CMD от администратора

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` SqlCeCmd40.exe  -d "Data Source=entities.sdf" -e verify ``` |

Для начала попробовать лечение без потери данных, может помочь, если повреждения не критичные.

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` SqlCeCmd40.exe -d "Data Source=entities.sdf" -e repairrecover ``` |

\
Если результат вернулся- "Database successfully repaired", значит починили.\
\
Если не починит - то чиним с потерей данных

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` SqlCeCmd40.exe -d "Data Source=entities.sdf" -e repairdelete ``` |

\
Database successfully repaired должен вернуться в ответ\
\
И потом проверить базу на ошибки:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` SqlCeCmd40.exe -d "Data Source=entities.sdf" -e verify ``` |

Если исправна, возвращается ответ "Database successfully verified"

Если после лечения базы фронта с потерей данных фронт не запускается с ошибкой вида

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` Unhandled exception Resto.Framework.Common.XmlSerialization.SerializerException: Exception on deserializing xml to Resto.CashServer.Data.Deliveries.DeliveryOrder: ---> System.Xml.XmlException: Отсутствует корневой элемент. ``` |

\

Значит данные побиты и их нужно удалить

Подключиться к базе фронта можно бесплатной утилитой [DatabaseNet4](_media/DatabaseNet4.zip)

Далее выполнить скрипт

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` DELETE FROM [FrontEntities] WHERE xml NOT LIKE '<r%' OR xml NOT LIKE '%/r>' ``` |

\
