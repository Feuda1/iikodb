---
title: Обновление/ Установка старого iikoCard
source: https://ru.iiko.help/articles/#!knowledgebase/15
publication: Knowledgebase
---

# Обновление/ Установка старого iikoCard

> [!WARNING]
> Информация относится к старому iikoCard'у. На сегодняшний день не обновляется и не поддеривается!

Процедура обновления сервера iikoCard равносильна просто новой установке сервера.

Примерные шаги перехода:

1. Выполнить uninstall.bat в каталоге <iikoCard>.

2. Сделать резервную копию базы iikoCard.

3. Сделать резервную копию всего каталога <iikoCard> (каталог <iikoCard\_old>).

4. Удалить все файлы из каталога <iikoCard> и скопировать новую версию.

5. !!! До версии 2.0 !!! В файле <iikoCard\_old>\Config\Hibernate\hibernate.cfg.xml посмотреть строку подключения к SQL Server (параметр connection.connection\_string) и запомнить значение Data Source (например Data Source=localhost\CARD).

6. В файле <iikoCard>\Resto.Card.Host.Main.WinService.exe.config найти блок <DatabaseConfiguration> и для параметров db.connection\_string и db.connection\_string.master установить верный Data Source (можно взять из предыдущей версии в <iikoCard\_old>).

7. Выполнить install.bat в каталоге <iikoCard>.

8. Убедиться в работе сервиса iikoCard.

9. Не забыть обновить плагины для фронта и бэкофиса.

Переход также может затронуть взаимодействие касс и сервера (из-за MSDTC). Для проверки необходимо выполнить тестовую оплату с кассы. Для регистрации и настройки MSDTC необходимо выполнить register.bat в каталоге WSATRegistration.
