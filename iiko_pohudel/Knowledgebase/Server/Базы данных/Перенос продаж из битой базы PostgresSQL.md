---
title: Перенос продаж из битой базы PostgresSQL
source: https://ru.iiko.help/articles/#!knowledgebase/508
publication: Knowledgebase
---

# Перенос продаж из битой базы PostgresSQL

1. В битой базе переименовываем схему public в public\_bad

![](_media/508-2020-01-24-7.png)

2. Заливаем исправный бекап.

Выбираем опции:

- "Восстановить в существующую БД". Опцию "Удалять объекты БД" не ставим.

- "Восстановить указанные объекты"

- "Восстановить все схемы". Выбираем схему public в правую часть.

![](_media/508-2020-01-24-8.png) ![](_media/508-2020-01-24-9.png)

![](_media/508-2020-01-24-10.png) ![](_media/508-2020-01-24-11.png)

Бекап зальётся в схему public и у нас будут две схемы.

![](_media/508-2020-01-24-12.png)

3. Выполняем скрипт перелива

insert into public.AccountingTransaction\
select \* from public\_bad.AccountingTransaction at\_bad\
where exists (select 1 from public\_bad.OrderPaymentEvent ope\_bad where at\_bad.orderId = ope\_bad."order"\
and not exists (select 1 from public.OrderPaymentEvent ope where ope\_bad.id = ope.id))\
and not exists (select 1 from public.AccountingTransaction at where at.id = at\_bad.id);

insert into public.AccountingTransaction\
select \* from public\_bad.AccountingTransaction at\_bad\
where not exists (select 1 from public.AccountingTransaction at where at.id = at\_bad.id)\
and at\_bad.dtype='PIOT';

insert into public.ItemSaleEvent\
select \* from public\_bad.ItemSaleEvent ise\_bad\
where exists (select 1 from public\_bad.OrderPaymentEvent ope\_bad where ope\_bad."order" = ise\_bad.orderId\
and not exists (select 1 from public.OrderPaymentEvent ope where ope.id = ise\_bad.id))\
and not exists (select 1 from public.ItemSaleEvent ise where ise.id = ise\_bad.id);

insert into public.OrderPaymentEvent\
select \* from public\_bad.OrderPaymentEvent ope\_bad\
where not exists (select 1 from public.OrderPaymentEvent ope where ope.id = ope\_bad.id);

insert into public.UserActionEvent\
select \* from public\_bad.UserActionEvent uae\_bad\
where not exists (select 1 from public.UserActionEvent uae where uae.id = uae\_bad.id);

insert into public.entity\
select \* from public\_bad.entity e\_bad\
where not exists (select 1 from public.entity e where e.id = e\_bad.id);

update public.DBversion\
set revision = (select revision from public\_bad.DBversion) + 1;

4. Переносим функции из схемы public\_bad

ALTER EXTENSION "uuid-ossp" SET SCHEMA "public";

5. Запустив томкат и убедившись, что всё хорошо, удаляем схему public\_bad

DROP SCHEMA public\_bad CASCADE;

================================================

При большом кол-ве побитых баз всё вышеперечисленное можно автоматизировать с помощью набора Восстановление Баз PgSQL.7z (прилагается)

Распаковать все файлы в одну папку, запускать \_RestoreDB.bat

- Необходим установленный SQL Manager for PostgreSQL

- Имя сервера SQL устанавливается в @SET DBSERV=HOSCLUSTER-09

- Путь к бекапам устанавливается в @SET BAKDIR=\\hosfiles\Быстрый\_обмен\hoscluster-09\20180615\_15\_00\

- Файл бекапа должен называться <ИМЯ БД>.backup

- Имя БД будет запрашиваться после запуска. Скопипастите имя из хосма.

- Если есть ошибки смотрим соответствующие логи RenameSchema.log, CreateSchema.log, TransferSales.log, TransferFunctions.log

- После отработки скриптов появится вопрос "ТОМКАТ ЗАПУСТИЛСЯ УСПЕШНО?". Запускаем томкат и смотрим startup.log. Если всё в порядке, говорим "Y" (после этого схема с битыми данными будет удалена)

Для корректной работы с кириллицей, установите кодировку "OEM 866" в Notepad++

![](_media/508-2020-01-24-13.png)
