---
title: Баланс счет недостаточен для оплаты заказа (Plazius)
source: https://ru.iiko.help/articles/#!knowledgebase/411
publication: Knowledgebase
---

# Баланс счет недостаточен для оплаты заказа (Plazius)

> [!NOTE]
> Статья ниже скорее всего уже малоактуальная. Преднзначена для тех кто пользуется сторонней программой лояльности под названием Plazius.

При попытке оплатить часть заказа баллами *Plaziu**s*,получаем ошибку на Фронте: *"Баланс вашего счета недостаточен для оплаты данного заказа."*

в логе фронта iikonet.log:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2014-12-23 16:11:58,167] DEBUG [ 1] [[2014-12-23 16:12:01,754] DEBUG [19] [IikoNetPaymentItem:PerformTransaction] - Performing transaction. Card : [+79104881517], order id: [0a59e6a1-6c31-4edc-b71d-d0fe1e989fa5], sum: [6540.06], code: []  [2014-12-23 16:12:01,755] DEBUG [19] [IikoNetServiceFacade:Pay] - Pay, request [promo:, orderId:0a59e6a1-6c31-4edc-b71d-d0fe1e989fa5, orderSum:6540,06, fullSum:10640,00, org:, extId:+79104881517, extIdType:Phone]  [2014-12-23 16:12:02,105] DEBUG [19] [IikoNetCaller:InternalExecute] - Create and open channel: 0 Call: 0 Close: 0 Abort: 349  [2014-12-23 16:12:02,105] ERROR [19] [IikoNetCaller:Execute] - Ошибка при вызове метода сервиса. Не удалось провести оплату: гость +79104881517, промо-код , организация 2463, сумма 6540.06.(Too low balance: current balance 740.05750, change request -740.06000)  System.ServiceModel.FaultException`1[iikoNet.Service.Contracts.Front.Exceptions.IikoNetServiceFault]: Не удалось провести оплату: гость +79104881517, промо-код , организация 2463, сумма 6540.06. (Дополнительные сведения об ошибке — iikoNet.Service.Contracts.Front.Exceptions.IikoNetServiceFault).  [2014-12-23 16:12:02,106] DEBUG [19] [IikoNetCaller:Execute] - Callback failed with message "Баланс вашего счета недостаточен для оплаты данного заказа."  [2014-12-23 16:12:02,172] DEBUG [ 1] [[2014-12-23 16:12:02,173] DEBUG [ 1] [IikoNetServiceFacade:CancelPayment] - CancelPayment, request [promo:, orderId:0a59e6a1-6c31-4edc-b71d-d0fe1e989fa5, orderSum:6540,06, fullSum:0, org:, extId:+79104881517, extIdType:Phone]  [2014-12-23 16:12:02,505] DEBUG [ 1] [IikoNetCaller:InternalExecute] - Create and open channel: 0 Call: 331 Close: 0 Abort: 0  [2014-12-23 16:12:02,765] DEBUG [33] [IikoNetPluginContext:PingIikoNetServer] - Ping enabled [True] ``` |

После получения баланса кошелька в окне оплаты:

1. Выбрать тип оплаты iikoNet и вручную на цифровой клавиатуре набрать точную сумму без копеек,
2. Оставшуюся сумму добавить комбинируемым типом оплаты нажав точная сумма.
3. Оплатить.

Кассиры должны знать об этом воркераунде, но регулярно забывают.
