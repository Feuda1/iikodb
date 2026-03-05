---
title: Реализация SQL и Apache Tomcat на разных ПК
source: https://ru.iiko.help/articles/#!knowledgebase/sql-apache-tomcat
publication: Knowledgebase
---

# Реализация SQL и Apache Tomcat на разных ПК

> [!WARNING]
> Прежде чем производить работы на базе у клиента, протестируйте рекомендации, данные ниже, на демо-стенде!  SQL-Server устанавливайте на новой машине (сервере).

\

1. Скачайте дистрибутив SQL Server 2008 R2 Express с сайта [Microsoft](http://www.microsoft.com/download/en/details.aspx?displaylang=en&id=26729). Начните установку.
2. Задайте имя инстанса Resto.
3. Установите SQL Management Studio (предпочтительно версии 2008 R2 [Eng]).
4. Создайте пользователя для SQL-авторизации **resto** с паролем **resto#test**.
   \
   Отключите политики смены пароля и задайте роли **dbcreator**, **processadmin**, **public** и **sysadmin.**
5. Убедитесь, что служба SQL Browser установлена и работает.
6. Остановите iikoApacheTomcat/iikoChainTomcat (на машине с Tomcat).
7. Если перенастраиваете действующее Торговое предприятие с боевой БД, снимите бэкап-базы Resto/Chain (на машине с Tomcat).
8. Отключите службу SQL Server'a (на машине с Tomcat).
9. Создайте папку C:\Program Files\iikoRMS\Server\Config (на машине с Tomcat) / или C:\Program Files\iikoChain\Server\Config
10. Создать в папке C:\Program Files\iikoRMS\Server\Config файл resto.properties (на машине с Tomcat).
11. В файле resto.properties внести настройки:

    |  |
    | --- |
    | [Copy Code](javascript:void(0))  Code |
    | ``` sqlserver-use-named-pipes=false sqlserver-host=New_Server_Name # Возможна ситуация, когда SQL поставили с дефолтным именем инстанса или иным чем Resto.Можно попробовать # оставить пустым имя инстанса, если SQL установлен на дефолтный инстанс или задать имя инстанса. # для присвоения имени инстанса, раскомментировать строку ниже #sqlserver-instance=  #The amount of LOB data to buffer in memory before caching to disk. #The value is in bytes for Blob data and chars for Clob data. #1Mb sqlserver-jdbc-lobBuffer = 1048576 ``` |

12. Создайте вручную на новом сервере с установленным SQL Server'ом базу данных, такую же, как на старом, указав пути расположения файлов \*.mdf и \*.ldf. / развернуть в нее бэкап или сразу развернуть бэкап в базу, указав имя и пути хранения файлов.
    \

    > [!WARNING]
    > Помните, что при старте служба iikoApacheTomcat не сможет автоматически создать пути расположения файлов, так как она не имеет прав на сервере SQL.
13. На старом сервере запустите iikoApacheTomcat с новыми настройками.
14. По startup.log отследите успешный запуск сервера и убедитесь, что сервер создал таблицы.

P.S: Статья дополнена с учетом замечаний партнера Гитинов Дибир.
