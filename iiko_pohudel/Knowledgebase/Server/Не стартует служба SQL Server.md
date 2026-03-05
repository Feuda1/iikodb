---
title: Не стартует служба SQL Server
source: https://ru.iiko.help/articles/#!knowledgebase/209
publication: Knowledgebase
---

# Не стартует служба SQL Server

В результате аппаратного сбоя (пропало электропитание, сбой НDD) повреждена одна из ключевых баз SQL Server, в которой хранятся все настройки (база master)

Симптомы:

В логах сервера iikoTomcat ошибки вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2012-01-18 15:00:13,825] WARN [Thread-4] (resto.watchdog.SystemWatchDog) Watch dog 'Checker: resto.watchdog.DatabaseChecker@145e670 (id=DatabaseChecker), last result: NORMAL' task failed resto.RestoException: Can't create JDBC connection. Url: jdbc:jtds:sqlserver://./master;instance=RESTO;bufferMaxMemory=16384;namedPipe=true;lobBuffer=1048576;bufferMinPackets=64, userName: resto ...  Caused by: java.sql.SQLException: Network error IOException: \\.\pipe\MSSQL$RESTO\sql\query (The system cannot find the file specified) ...  Caused by: java.io.FileNotFoundException: \\.\pipe\MSSQL$RESTO\sql\query (The system cannot find the file specified) ... 20 more ``` |

В Управлении компьютером - Службы видим , что служба SQL Server остановлена и не запускается

При попытке запуска в логе ошибок приложений виндовс получаем ошибку вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` Log Name: Application  Source: MSSQL$RESTO  Date: 1/18/2012 11:04:09 AM  Event ID: 9003  Task Category: Server  Level: Error  Keywords: Classic  User: N/A  Computer: Server  Description:  The log scan number (209:64:1) passed to log scan in database 'master' is not valid. This error may indicate data corruption or that the log file (.ldf) does not match the data file (.mdf). If this error occurred during replication, re-create the publication. Otherwise, restore from backup if the problem results in a failure during startup. ``` |

Данные ошибки говорят о том, что системная база данных *master* повреждена. До ее восстановления запуск SQL Server невозможен.\
Решение:

Системную базу данных master нужно пересоздать . Показано на примере SQL 2008R2 ( для других версий пути соответственно изменятся)

1. Делаем копии mdf и ldf файла базы Resto в безопасное место

2. Запускаем командную строку ( от имени Администратора в ОС Windows 7 или Windows 2008 Server)

3. Переходим в папку инсталлятора установленного SQL командой \
cd "c:\Program Files\Microsoft SQL Server\100\Setup Bootstrap\SQLServer2008R2>"

4. Запускаем инсталлятор SQL Server в режиме пересоздания системных баз с указанием пароля пользователя SA и пользователя Windows, который будет добавлен в группу SQL Администраторов:                                                                *setup.exe /ACTION=REBUILDDATABASE /QUIET /INSTANCENAME=RESTO /SAPWD=resto#test /SQLSYSADMINACCOUNTS=Имя пользователя Windows*

5. После того, как инсталлятор отработает успешно (без ошибок), запускаем службу SQL Server

6. Логинимся в менеджмент студию пользователем sa с заданным нами     (пункт 4) паролем resto#test

7. Создаем пользователя resto (Security - Logins - New Login) с паролем resto#test и снимаем галки с политик ограничения паролей. На закладке Server Roles даем пользователю права dbcreator, processadmin, public и sysadmin

8. Присоединяем базу Resto (Databases - Attach ) и указываем путь к файлу resto.mdf: (*%iikoRMS%\Server\DatabaseData\Resto.mdf*)

9. Проверяем базу, что она корректно подключилась:

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` DBCC CHECKDB ('Resto') WITH NO_INFOMSGS, ALL_ERRORMSGS ``` |

10. Если скрипт не выдал ошибок, запускаем службу iikoTomcat. Убедившись, что все работает корректно останавливаем iikoTomcat и SQL Server и делаем копию системных баз SQL( master,model, msdb) в безопасное место. Базы по умолчанию лежат в *c:\Program Files\Microsoft SQL Server\MSSQL10\_50.RESTO\MSSQL\DATA\* После этого снова запускаем сначала SQL Server и iikoTomcat

Возможные проблемы:

Если при выполнении пункта 4 выходит ошибка вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` Error result: 1152035024  Result facility code: 1194  Result error code: 43216  Please review the summary.txt log for further details  c:\Program Files\Microsoft SQL Server\100\Setup Bootstrap\SQLServer2008R2>  В файле вида Summary_Srv_ХХХХХ_20130627_140926_ComponentUpdate.txt  будет ошибка вида Microsoft.SqlServer.Setup.Chainer.Workflow.ActionInvocation.ExecuteActionHelper(TextWriter statusStream, ISequencedAction actionToRun) Inner exception type: System.ArgumentNullException Message:  Значение не может быть неопределенным. Имя параметра: InstallMediaPath ``` |

то это похоже на баг *MS SQL Server 2008R2*, он всегда пытается искать свой инсталлятор только на CD носителе.

В этом случае можно удалить *MS SQL Server* из панели управления, развернуть пререквизит:

*prereq\_x64\_microsoft\_sql\_server\_express.7zip* из дистрибутива iiko и установить SQL инсталлятором из *prereq\_x64\_microsoft\_sql\_server\_express\mFileBagIDE.dll\bag\*

При установке указать имя Инстанса *RESTO*, авторизация *-смешанная*. Остальное по умолчанию

Потом выполнить эту же статью, начиная с пункта 5 заново.

Обходной путь:

1. Делаем копии mdf и ldf файла базы Resto в безопасное место
2. Переустанавливаем SQL Server
3. Приаттачиваем базу Resto и проверяем [[БД в аварийном режиме]]

\
\
