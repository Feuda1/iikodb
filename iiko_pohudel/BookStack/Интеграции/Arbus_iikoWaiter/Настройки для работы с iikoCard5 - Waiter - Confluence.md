# Настройки для работы с iikoCard5 - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/699269169/iikoCard5

Актуально для функционала:

*   [Чекин гостя](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/1802241 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/1802241")
    
*   [Пречек с чекаутом](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/645595146 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/645595146")
    
*   [Оплата бонусами и депозитами](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/697827405 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/697827405")
    
*   [Комбо-блюда](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/644153408 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/644153408")
    

*   1 [Краткий список шагов для подключения iikoCard к iikoWaiter](#%D0%9A%D1%80%D0%B0%D1%82%D0%BA%D0%B8%D0%B9-%D1%81%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D1%88%D0%B0%D0%B3%D0%BE%D0%B2-%D0%B4%D0%BB%D1%8F-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-iikoCard-%D0%BA-iikoWaiter)
*   2 [Включение iikoCard в плагине и подключение к POS-серверу](#%D0%92%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-iikoCard-%D0%B2-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B5-%D0%B8-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA-POS-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%83)
*   3 [Настройка типов оплат для бонусов и депозитов iikoCard](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-%D0%BE%D0%BF%D0%BB%D0%B0%D1%82-%D0%B4%D0%BB%D1%8F-%D0%B1%D0%BE%D0%BD%D1%83%D1%81%D0%BE%D0%B2-%D0%B8-%D0%B4%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D0%B2-iikoCard)
    *   3.1 [Тип оплат для бонусов](#%D0%A2%D0%B8%D0%BF-%D0%BE%D0%BF%D0%BB%D0%B0%D1%82-%D0%B4%D0%BB%D1%8F-%D0%B1%D0%BE%D0%BD%D1%83%D1%81%D0%BE%D0%B2)
    *   3.2 [Тип оплат для депозитов](#%D0%A2%D0%B8%D0%BF-%D0%BE%D0%BF%D0%BB%D0%B0%D1%82-%D0%B4%D0%BB%D1%8F-%D0%B4%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D0%B2)
*   4 [Сопоставление типов оплат и маркетинговых акций](#%D0%A1%D0%BE%D0%BF%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-%D0%BE%D0%BF%D0%BB%D0%B0%D1%82-%D0%B8-%D0%BC%D0%B0%D1%80%D0%BA%D0%B5%D1%82%D0%B8%D0%BD%D0%B3%D0%BE%D0%B2%D1%8B%D1%85-%D0%B0%D0%BA%D1%86%D0%B8%D0%B9)
*   5 [Настройки iiko.biz](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-iiko.biz)
*   6 [Замечания](#%D0%97%D0%B0%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D1%8F)

Данные настройки определяют интерфейс приложения iikoWaiter (доступность кнопок и сценариев работы) и внутреннюю работу плагина.

По умолчанию поддержка работы с лояльностью iikoCard5 выключена.

Настройка осуществляется через web-админку плагина или путем редактирования конфигурационного файла плагина.

Краткий список шагов для подключения iikoCard к iikoWaiter
----------------------------------------------------------

1.  Выбрать систему лояльности Card5 в веб-админке плагина
    
2.  Прописать настройки соединения с POS-сервером
    
3.  Создать дополнительные специальные типы оплат для iikoWaiter в iikoOffice
    
4.  Сопоставить (соединить) созданные типы оплат и маркетинговые программы из iikoBiz в веб-админке плагина
    
5.  Настроить iikoBiz
    

Включение iikoCard в плагине и подключение к POS-серверу
--------------------------------------------------------

Пропишите адрес POS сервера.

Open image-20250917-032053.png

![image-20250917-032053.png](https://media-cdn.atlassian.com/file/34d7eea7-28c9-4c9e-987b-643facf61ca9/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=701)

POS сервер iikoCard желательно размещать на главной кассе вместе с плагином iikoWaiter или в локальной сети предприятия.

Выберите в качестве системы лояльности Card5

Open image-20250917-032157.png

![image-20250917-032157.png](https://media-cdn.atlassian.com/file/93e18fb8-d9e4-4573-8121-df7088afc023/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=685)

После выполнения настроек проверьте соединение кнопкой Check connection.

При рабочих настройках должно появиться сообщение

Connected to POS server.

В случае появления сообщений об ошибке обратитесь к параграфу [Возможные ошибки](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/701366273/API+Delivery#%D0%92%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/701366273/API+Delivery#%D0%92%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8").

Настройка типов оплат для бонусов и депозитов iikoCard
------------------------------------------------------

*   _Платежный процессор_ - обрабатывает проведение платежа в iiko. Существует в единственном экземпляре на весь iikoRMS.
    
*   _Тип оплаты_ - “обертка“ над платежным процессором. Имеет настраиваемые свойства вроде фискальности, счетов перемещения и т.д. Можно настроить несколько типов оплаты для одного платежного процессора.
    
*   _Элемент оплаты_ – относится к заказам. Когда пользователь выбирает какой-либо тип оплаты, в заказ добавляется элемент оплаты этого типа оплаты.
    

Для осуществления безналичного расчета бонусами и депозитами iikoCard5 напрямую через iikoWaiter необходимо добавить и настроить соответствующие типы оплат. Они настраиваются в **дополнение** к безналичным оплатам, которые задействуют “Система iikoCard5” и используются при оплате заказов через стационарные терминалы iikoFront.

Необходимость добавления дополнительных ТО связана с ограничениями iikoFrontAPI на использование типов оплат, требующих внешнего процессинга.

Дополнительные типы оплаты iikoCard5 через iikoWaiter настраиваются как внешние и обрабатываются платежным процессором “iikoCard5 (iikoWaiter)”, который появляется после включения iikoCard в плагине iikoWaiter.

Бонусный и депозитный тип оплаты настраиваются отдельно ввиду требований 54-ФЗ. Бонусный тип оплаты не является фискальным и проводится в чеках как скидка на сумму списываемых бонусов. Депозитный тип является фискальным и в чеке проходит как постоплата. 

### Тип оплат для бонусов

Пример настройки типа оплаты для бонусов iikoCard.

В наименовании типа оплаты желательно указывать имя платежного процессора, который отвечает за проведение данных платежей.

Open image-20210520-122910.png

![](https://media-cdn.atlassian.com/file/7b3161fb-37a7-4428-acdd-ec09baa6b173/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=680)

Галочка “Запрещать вводить вручную” должна быть неактивна, чтобы данные типы оплаты могли быть автоматически добавлены плагином в заказ как несохраненные платежи. Ручное добавление данного типа оплат на фронте запрещено проверкой наличия в заказе сохраненных платежей на соответствующие ТО.

#### Настройка скидки под бонусы

Согласно требованиям 54-ФЗ бонусы должны проводиться как скидка. (название скидки для примера)

Open Ppv-vOgxQLsCbPlvqA762ATbQKrCAMV6zdenRoHjcFth0tgNdDIB1EnwczsNExjonyunIyHCZH8egDHe1ULMvuUp53SU8LUH5YDUx\_Dkkfv-p\_MUunZ9DNTecbxtVRivkQoXcIZP

![](https://media-cdn.atlassian.com/file/d26ea532-e35f-4cea-875d-57339829f3f2/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=401)

Open eKm0XbK\_bjabkyfPPIAVg17wbaLNBfgxJWaU5-h-jtT5Dzh0qtznX01T5TDk6RSwedn-7G0Oq3zW2GvyIy76ym8Y1D-pnYYYx5aLwkXuhGEsC7-4OnJHr4peYz\_71YAh0HLPUpj\_

![](https://media-cdn.atlassian.com/file/4407d233-03b5-43e3-90ce-82f67d13a9d5/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=399)

Open YSBWHgxov1xrhmBs2ZgHWgTX0k5dqBOeQ6AW5w8qK2-U6\_pzVgJoGaq7flEOGvCev3lKy-Xb\_DF-xxdr5hWjiGX2\_wi7g5DsxvMGtHZ7kAEvk-d2ZrpeXy5Mcyb2xlEtrSc75siH

![](https://media-cdn.atlassian.com/file/e37f46a8-2139-48d7-b53a-65f39ef46d6e/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=401)

### Тип оплат для депозитов

Пример настройки типа оплаты для депозитов iikoCard.

Open image-20210521-055635.png

![](https://media-cdn.atlassian.com/file/6435234f-f8e7-41bd-b10e-b6047c51c3f1/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=975)

Сопоставление типов оплат и маркетинговых акций
-----------------------------------------------

Чтобы Waiter отображал созданные и настроенные в iikoOffice бонусные и депозитные типы оплат, необходимо выбрать их в соответствующих выпадающих списках настройки iikoCard в админ панели WaiterServer и нажать на кнопку “Save settings“.

Open image-20250917-032232.png

![image-20250917-032232.png](https://media-cdn.atlassian.com/file/f23467b7-7ef2-4433-935e-29690efce94a/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=685)

Настройки iiko.biz
------------------

Опция “Синхронизировать только гостей, побывавших в ресторане” должна быть выключена (см. скриншот).

Open yHLXYd6G6OqXpHQEZ5oDIOClinVOMGpBwB9Q0RfARV-\_kuOH8vGUO8cCkKZDpXf0PMJrmW4jW6DjRiVmAe7ju1WeGhFVEoTEMTd4ABHFKi6vYEqFAwQXXVGXD2Stf1ZDeKdSYUGA

![](https://media-cdn.atlassian.com/file/a0eb4c13-44bd-452e-a4b8-40c4f4210501/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-699269169&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC02OTkyNjkxNjkiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE5MDYwLCJuYmYiOjE3NzAyMTYxODAsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.sOyYNkfAQ09PIT5DILqF42gz7iTZl1lHDDlALBtf50k&width=1600)

Замечания
---------

На практике со стороны iikoCard может быть настроено несколько маркетинговых программ бонусного или депозитного типа с действием оплаты. При этом со стороны iikoOffice добавляется только один дополнительный ТО под каждый тип МП. Через теги <BonusPaymentTypeId>  и  <DepositPaymentTypeId> МП привязываются к соответствующему типу оплат iikoOffice и при операциях их балансы будут суммироваться в рамках своего типа.

**Варианты размещения POS сервера**

Для общей локации с несколькими группами терминалов желательно все терминалы настроить на общий iikoCard POS Server.