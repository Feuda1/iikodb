---
title: Данные при проблемах с Platius
source: https://ru.iiko.help/articles/#!knowledgebase/337
publication: Knowledgebase
---

# Данные при проблемах с Platius

Обязательные пункты для заведения заявки о неначислении бонусов и т.п.:

1. Дата заказа, сумма заказа, приблизительное время заказа, каталась ли карта (какая) или какой промокод, а также номер тел гостя для возможности начисления бонусов вручную
2. !!!Название точки и 4значный идентификационный код в iiko.net !!!
3. Логи с той кассы, где производилась оплата заказа, с указанием названия этого станции
4. Тип работы фронта (FastFood, TableService, Delivery)
5. Если используется POS-сервер, то бэкап его базы и его логи.
6. Если проблема с очередь на фронте, то базу данных с фронта.

Гле находится требуемая информация:

Логи POS-сервера: файлы типа iikonet-full.log, располагаются в папке ...iikoRms\Server\iikoNet.Pos.WinService\logs База данных POS-сервера: снимается бэкап через MS SQL Management Studio Логи фронта: файлы iiko-net.log, cash-server.log и virtual-printer.log, располагаются в ...CashServer\logs База данных фронта: iikoNetRequest.sdf, располагается в папке ...CashServer\EntitiesStorage\Plugins\Resto.CashServer.PaymentSystem.iikoNet\iikoNetRequest
