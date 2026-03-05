---
title: getDiscountsAndAdditions must not return null
source: https://ru.iiko.help/articles/#!knowledgebase/155
publication: Knowledgebase
---

# getDiscountsAndAdditions must not return null

Очередь продаж не уходит на сервер.

В логе ошибка вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2020-09-15 18:15:10,222] ERROR [45] [SendUpdatesToServer] - Exception raised on updates processing. Resto.Data.RestoServiceInternalException: java.lang.IllegalStateException: @NotNull method resto/salesdata/OrderSalesData.getDiscountsAndAdditions must not return null java.lang.IllegalStateException: @NotNull method resto/salesdata/OrderSalesData.getDiscountsAndAdditions must not return null ``` |

> [!NOTE]
> Причиной ошибки является обновеление с непустой очередью, нельзя обновлять не убедившись что папка UpdateQueue не пуста!

\

> [!NOTE]
> С версии iiko 7.3.6 появилась таблица в базе entities.sdf- UploadQueue, отвечающая за очередь. Ниже описано решение для новый версий iiko!

Из-за ограничений SQL CE массовая замена в базе является проблемой.

1. Закрываете фронт
2. [Утилитой отсюда](_media/SQLToolBox.zip) подключаетесь к базе фронта ( ПКМ - Add SQL ... connection картинки)

         ![](_media/sql1.png)

![](_media/sql2.png)

     3. Раскрываете список таблиц 

     4. Правый клик мышкой на таблице UploadQueue и выбрать Script as REPLACE for            ntext ( скрин sql3)

![](_media/sql3.png)\

         Заполняете поля как на картинке ниже: 

![](_media/sql4.png) \
       Данные для заполнения текстом:

|  |
| --- |
| [Copy Code](javascript:void(0))  MySQL |
| ``` </items> </items><discountsAndAdditions /> type='OrderSalesDataContainer' and xml not like '%<discountsAndAdditions />%' ``` |

      5. Выполняете запрос

      6. Отключаетесь от базы фронта и закрываете утилиту 

 ![](_media/sql5.png)

       7. Запускаете фронт 

       8. Проверяете что очередь пришла на сервер 

> [!WARNING]
> Ниже решение для версии iiko ДО версии 7.3.6

1. Сделать бэкап папки UpdateQueue по другой директории.
2. Все вхождения в очереди (*xml в папке UpdateQueue*):

*&lt;/items&gt;*заменить на

*&lt;/items&gt;&lt;discountsAndAdditions&gt;&lt;/discountsAndAdditions&gt;*

\

\

\
