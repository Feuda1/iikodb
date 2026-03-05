---
title: Разворот бэкап со старой на новую версию SQL Server
source: https://ru.iiko.help/articles/#!knowledgebase/457
publication: Knowledgebase
---

# Разворот бэкап со старой на новую версию SQL Server

При переносе базы на новую инсталляцию с установленным SQL 2014 не стартует сервер

Решили установить с нуля сервер на версии 5.0 ( с установкой SQL 2014 из комплекта инсталлятором iiko).

Развернули бекап, снятый на SQL 2008 или 2012 в SQL 2014

Томкет не стартует, в логах на этапе подключения к базе ошибка вида:

[2016-08-03 13:22:18,486] INFO [Resto Executor] (resto.RestoRuntimeManager) <><> Server state is STARTING\
[2016-08-03 13:22:18,627] INFO [Resto Executor] (resto.db.upgrade.UpgradeManager) <><> Resto database url: jdbc:jtds:sqlserver://./Resto;instance=RESTO;user=resto;password=resto#test;namedPipe=true;bufferMaxMemory=16384;bufferMinPackets=64;lobBuffer=1048576\
[2016-08-03 13:22:18,658] INFO [Resto Executor] (resto.db.upgrade.UpgradeManager) <><> SQL Server database found: true\
[2016-08-03 13:22:18,658] INFO [Resto Executor] (resto.db.upgrade.UpgradeManager) <><> SQL Server database found: Resto\
[2016-08-03 13:22:18,955] WARN [Resto Executor] (resto.db.upgrade.UpgradeManager) <><> Failed to create or find database\
resto.RestoException: Cannot execute query:\
USE [Resto]; SELECT COUNT(\*) FROM information\_schema.tables\
.........\
Caused by: java.sql.SQLException: The server principal "resto" is not able to access the database "Resto" under the current security context.

Нужно зайти в SQL Management Studio , сменить владельца базы на resto и сохранить.

Вариант 1: Открыть студию с Windows авторизацией\
Правый клик на базе - свойства\
На закладке Files в поле owner прописать resto ( или выбрать его из списка поиском)

Вариант 2: Залогиниться как sa или прописанный windows user как член SQL DBA\
Выполнить:

USE resto

EXEC sp\_change\_users\_login @Action='update\_one', @UserNamePattern='resto',@LoginName='resto';

\
Проблема действительно в том, что в базе, которую разворачивают из бекапа был задан owner resto, он отличается от пользователя resto в SQL

Также смотрите <https://msdn.microsoft.com/en-us/library/ms175475.aspx>
