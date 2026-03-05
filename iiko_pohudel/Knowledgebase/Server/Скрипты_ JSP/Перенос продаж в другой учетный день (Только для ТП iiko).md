---
title: Перенос продаж в другой учетный день (Только для ТП iiko)
source: https://ru.iiko.help/articles/#!knowledgebase/504
publication: Knowledgebase
---

# Перенос продаж в другой учетный день (Только для ТП iiko)

-- ПУНКТ 1\
select \* from UserActionEvent\
where date between '2018-03-17' and '2018-03-18'\
and dtype='CSE';

--- ПУНКТ 2\
DO $$\
declare v\_date timestamp without time zone = '2018-03-17 00:00:00.000'; -- дата учетного дня, в который надо перенести смену (берется по аналогии записи из поля date таблицы UserActionEvent)\
declare v\_id uuid = 'dc6e00bf-2780-4364-9f4a-0d5c833c0f88'; -- id записи события о закрытии переносимой смены, найденный в первом запросе\
declare v\_revision integer;\
declare v\_session\_id uuid;\
BEGIN\
select revision + 1 into v\_revision from DBVersion;\
select session\_id into v\_session\_id from UserActionEvent where id=v\_id;

update UserActionEvent\
set date=v\_date\
,revision=v\_revision\
where session\_id=v\_session\_id;

update OrderPaymentEvent\
set date=v\_date\
,revision=v\_revision\
where session\_id=v\_session\_id;

update ItemSaleEvent\
set date=v\_date\
,revision=v\_revision\
where session\_id=v\_session\_id;

update AccountingTransaction\
set date=v\_date\
,revision=v\_revision\
where session\_id=v\_session\_id;\
END $$

-- ПУНКТ 3\
update UserActionEvent \
set closeDate='2018-03-17 21:08:10.515', -- взять данные из поля closeDate для переносимой смены и изменить на дату, куда переносим продажи\
openDate='2018-03-17 08:37:46.547', -- взять данные из поля openDate для переносимой смены и изменить на дату, куда переносим продажи\
revision=(Select revision+1 from DBVersion) -- необходимо, если РМС подключен к Чейн, иначе смена не прогрузится\
where dtype='CSE' and \
id='dc6e00bf-2780-4364-9f4a-0d5c833c0f88' -- id записи события о закрытии переносимой смены, найденный в первом запросе\
;
