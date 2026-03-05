---
title: Как установить N серверов RMS (чейн) на одну машину
source: https://ru.iiko.help/articles/#!knowledgebase/119
publication: Knowledgebase
---

# Как установить N серверов RMS (чейн) на одну машину

**Как установить N серверов RMS (чейн) на одну машину**
-------------------------------------------------------

> [!WARNING]
> На Win7 и Server2008 необходимо запускать командную строку (или Far) "от имени администратора".

> [!WARNING]
> Каждому серверу нужна собственная лицензия! Работа двух серверов на одной лицензии более не поддерживается!

> [!NOTE]
> Для версий 7.X порядок разворота такой:

1. Установить RMS(Chain) на машину. Проверить, что установка прошла успешно и все работает.
2. Остановить службу сервера  IIKO - iikoTomcat.
3. В папке C:\Program Files\iiko\iikoRMS создать папку ServerN (N - номер сервера: 2, 3, ...).
4. Скопировать туда папки из Server: Tomcat, exploded и сonfig, остальные не нужно
5. В файле C:\Program Files\iiko\iikoRMS\ServerN\Tomcat\conf\server.xml поменять значение 8080 в строчке *<Connector port="8080">* на 808N, в строчке *<Server port="8005">* на <Server port="-1"> (Или поменять эти параметры в Java Options после установки службы)
6. Открыть консоль, выполнить\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` set JAVA_HOME= set JRE_HOME=C:\Program Files\iiko\iikoRMS\Server\Java8\jre ``` |
7. В той же консоли запустить: C:\Program Files\iiko\iikoRMS\ServerN\Tomcat\bin\service.bat install iikoTomcatN\
   cd C:\Program Files\iiko\iikoChain\Server3\Tomcat7\bin\
   service.bat install iikoTomcatN
8. Запустить C:\Program Files\iiko\iikoRMS\ServerN\Tomcat\bin\tomcat7w.exe //ES//iikoTomcatN
9. Выставить там на вкладке Java все те же настройки, что и у Server. Только везде, где Server, записать ServerN, за исключением пути к jvm.dll - его нужно оставить без изменений.
10. Запуск iiko Apache Tomcat N
11. Запуск SQL Server management Studio
12. Проверка, что создалась база данных RestoN.
13. Запуск офиса, коннект к [localhost:808N](http://localhost:808N/), путь не менять, проверка, что работает.
14. В меню Пуск\Все программы\iikoRMS 2009 скопировать папку «Настройка сервера» в «Настройка сервера N» и поменять в ее ссылках Server на ServerN.

Перед обновлениями нужно остановить все Tomcat и можно обновлять обычным образом, после обновления запустить все Tomcat.

\

> [!NOTE]
> Особенности установки на версии 5.0:

В *server.xml* используется переменная для номера порта

Запись по умолчанию выглядит так: *<Connector port="${resto.http.port}" protocol="HTTP/1.1"*

Порт можно задать в конфигураторе томкет переменной в настройках Java - Java Options:

*-Dresto.http.port=8088*

Или просто прописать порт вмесо переменной:

Connector port="8088" protocol="HTTP/1.1"

> [!NOTE]
> Для версий до 7.X порядок разворота такой:

Чтобы установить вторую базу на том же сервере, на котором уже установлена одна база, необходимо проделать следующие действия.

1. Создать папку "C:\Program Files (x86)\iikoRMS2"

2. Создать в ней папку «Server»

3. Скопировать в нее из "C:\Program Files (x86)\iikoRMS\Server":

*a. config*

*b. exploded*

*c. Tomcat7*

*d. notificationConfiguration.xml*

4. В файле "C:\Program Files (x86)\iikoRMS2\Server\config\resto.properties" добавить/исправить параметр sqlserver-dbname=Resto2

5. В файле "C:\Program Files (x86)\iikoRMS2\Server\Tomcat7\conf\server.xml" исправить значения портов:

a. *<Server port="8005" shutdown="SHUTDOWN"> - 8005* исправить на *-1* ( так <Server port="-1" shutdown="SHUTDOWN"> )

b. *<Service name="Catalina">*\
<Connector port="8080" – исправить на *809N*

6. Запустить "C:\Program Files (x86)\iikoRMS2\Server\Tomcat7\bin\service.bat" с параметрами *install iikoTomcat2* (service install iikoTomcat2)\
Это установит сервис Tomcat (32-битную версию).

7. Если система установлена на 64-битной системе, то надо запустить программу *regedit* и исправить в разделе HKEY\_LOCAL\_MACHINE\SYSTEM\CurrentControlSet\services\iikoTomcat2

a. Заменить в значении ключа ImagePath «tomcat7.exe» на «tomcat7\_x64.exe»

b. Удалить ключ «WOW32»

8. В меню Start в папке “Start Menu\Programs\iikoRMS\iikoTomcat” создать копию ссылки «Конфигурирование iikoTomcat»:

a. назвать ее «Конфигурирование iikoTomcat2»

b. исправить ссылку на "C:\Program Files (x86)\iikoRMS2\Server\Tomcat7\bin\tomcat5w.exe" //ES//iikoTomcat2

9. Запустить конфигуратор второго томкет

10. Выставить там на вкладке Java все те же настройки, что и у Server. Только везде, где Server, записать Server2, за исключением пути к jvm.dll - его нужно оставить без изменений.

11. Добавить в настройки (Java Options) строчки:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` -Dsqlserver-dbname=RestoN -Dredefine.resto.home=C:\Program Files (x86)\iikoRMS2\Server -Dbroadcast-server-port=809N ``` |

12. Если устанавливается чейн, а не РМС, добавить строчку:\
*-Dedition=chain*

13. Запустить второй Tomcat

a. Это создаст базу Resto2 в папке "C:\Program Files (x86)\iikoRMS2\Server\DatabaseData"

14. Запустить бек и подключиться к порту 809N . Ввести лицензию ( возможно до 4.2) или получить лицензию онлайн по iikoUID ( 4.2 и выше)

15. Остановить второй Tomcat

16. Запустить MS SQL Management Studio и востановить базу Resto2 из любого бэкапа базы Resto

17. Запустить второй Tomcat опять

18. Готово!

> [!NOTE]
> Обновление таких установок описано в [[N томкетов на одном ПК, как обновить]]

\

> [!WARNING]
> Самая часто встречающая ошибка, при которой настроенный по статье томкэт не стартует, - это неправильная настройка конфигуратора томкэта на вкладке Java, блок Java Options: а) неверно прописанный путь в одной из строк; б) лишние пробелы в конце строк (их быть не должно!)

\

> [!NOTE]
> При проблемах запуска второго сервера Tomcat c характерной ошибкой

В логе второго томката вот такие сообщения

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2013-01-10 13:19:43] [info] Procrun (2.0.4.0) started  [2013-01-10 13:19:43] [info] Running Service...  [2013-01-10 13:19:43] [info] Starting service...  [2013-01-10 13:19:43] [994 prunsrv.c] [error] Failed creating java  [2013-01-10 13:19:43] [1269 prunsrv.c] [error] ServiceStart returned 1  [2013-01-10 13:19:43] [info] Run service finished.  [2013-01-10 13:19:43] [info] Procrun finished. ``` |

Проверьте настройки Java-машины в настройках параметров

Особенности установки на версиях 3.6 и выше, когда мы перешли на Java 7 и Tomcat7:\
При попытке установки второго томкет на шаге 7 если вы получаете ошибку вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` The JAVA_HOME environment variable is not defined correctly  This environment variable is needed to run this program  NB: JAVA_HOME should point to a JDK not a JRE ``` |

То нужно сделать следующее:

*Computer - Settings-advanced system settings-Environment Variables*

Удалите переменную *JAVA\_HOME*

\
