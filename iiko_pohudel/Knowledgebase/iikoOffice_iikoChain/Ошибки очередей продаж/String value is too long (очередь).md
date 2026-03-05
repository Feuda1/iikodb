---
title: String value is too long (очередь)
source: https://ru.iiko.help/articles/#!knowledgebase/299
publication: Knowledgebase
---

# String value is too long (очередь)

> [!WARNING]
> Руководство ниже актуально для версий iiko до 7.3.6

Ошибка вызвана тем, что на номер карты слишком длинный и не проходит валидация на сервере.

Проблема возникает как правило с дисконтными картами, номер которых заведен с использованием масок.

Смотрим ошибку в логах:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2012-11-13 00:00:11,635] INFO [29] [SendUpdatesToServer ] - Try send update to RMS Server. [2012-11-13 00:00:11,635] INFO [29] [SendUpdatesToServer ] - Merge update 00d0fa0f-6778-4170-82fd-03f752801212. [2012-11-13 00:00:11,637] INFO [29] [SendUpdatesToServer ] - Merge update c81538e8-dc47-45ea-89d4-fae52ddb875e. [2012-11-13 00:00:11,638] INFO [29] [SendUpdatesToServer ] - Merge update ac9bad8e-f27c-4f57-a4a1-fb2a4ddecb78. [2012-11-13 00:00:11,639] INFO [29] [SendUpdatesToServer ] - Merge update d1154f84-363f-4f6e-be15-3c0a62bea7c1. [2012-11-13 00:00:11,640] INFO [29] [SendUpdatesToServer ] - Merge update a01516fe-af04-47c1-8360-f51b2ec478a2. [2012-11-13 00:00:11,873] ERROR [29] [SendUpdatesToServer ] - Exception raised on updates processing. Resto.Framework.Common.RestoServerException: this(resto.back.sales.OrderPaymentEvent:e24cc0ee-6bb9-4b35-b89d-b8c7157c8cb3): discount(resto.front.order.discount.DiscountCardItem): rolledCard(resto.front.card.Card): String value is too long: slip. Max len: 64, actual: 85. String: 4276849018138023=140412161940000000000825000000?4276849018138023=14041211619482500000 ``` |

Некорректная информация , как правило будет в первом файле очереди.

Открываем этот файл ( удобнее всего с помощью Notepad++)

И в контейнере *<type>OrderSalesDataContainer</type><xml>........*

ищем прокатку карты:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` slip&gt;4276849018138023=140412161940000000000825000000?4276849018138023=14041211619482500000&lt;/slip ``` |

Вторая часть номера очевидно задублирована и не нужна. Верезаем из номера часть от ? и далее, чтобы получилось:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` slip&gt;4276849018138023=140412161940000000000825000000&lt;/slip ``` |

Сохраняем файл и заменяем им исходный в очереди папка UpdateQueue.

Очередь пойдет на сервер.

По версии разработке исправлять это не предоставляется возможным, так как вероятнее всего это косяк считывателя магнитных карт.
