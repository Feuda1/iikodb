---
title: iikoWeb Radar
source: https://ru.iiko.help/articles/#!knowledgebase/614
publication: Knowledgebase
---

# iikoWeb Radar

Radar можно настроить с помощью [iikoWeb](https://ru.iiko.help/articles/iikoweb/radar) (transport);

Обмен данными происходит каждые 10 секунд (время опроса Radar).

Тонкости работы iikoWeb Radar.

В iikoWeb должны быть настроены «водители» (Общие настройки – Настройки – Основные параметры – Водители). Водители – это сотрудники, которые являются курьерами.

> [!NOTE]
> iikoWeb анализирует основную должность сотрудника и будет корректно работать, если у сотрудника задана только одна должность. При наличии у сотрудника нескольких назначенных должностей работа iikoWeb Radar будет не корректной.

Так же у сотрудника обязательна должна быть открыта личная смена (явка) в ресторане.

iikoDriver (ранее Delivery Man).

Для сети ресторанов, при работе iikoDriver (новая версия Delivery Man) через transport, заказы разных точек будут доступны к просмотру если:

1. Лицензии добавлены в iikoChain (модуль 2301 Courier and Cashier);
2. Добавлен API логин Delivery Man и включены все необходимые точки (в мобильном приложении выбрать любую из списка);
3. Открыть смены на каждом доставочном терминале из необходимых RMS;

Приложение iikoDriver для устройств на android корректно передает геолокацию при условии что на телефоне есть сервисы Google и если включено определения местоположения для данного приложения в настройках.

Проблемы при работе.

Если при работе с Radar вы столкнулись с проблемами отображения данных по расположению курьеров, статусам заказа или маршрутов, то в зависимости от способа подключения необходимо выполнить следующие действия.

**Шаги проверки:**

1. Проверяем что установлено приложение iikoDriver;
2. Проверяем логи приложения iikoDriver (описание [https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/blog/2021/06/17/752713736](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/blog/2021/06/17/752713736 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/blog/2021/06/17/752713736"));
3. Для iikoWEB - заданы ли водители (Общие настройки – Настройки – Основные параметры – Водители).

![](_media/614-2023-03-16-7.png)

У должности проставлен код, на фронте открыта смена у водителя.

4. Проверяем сохраняется ли проблема на радаре.

         Адрес радара: [https://\*\*\*.iikoweb.ru/radar/index.html#/](https://***.iikoweb.ru/radar/index.html#/) (вместо \*\*\* - web

         названия ресторана).

         Прописаны ли токены в настройках ресторанов на iikoWEB (доступно для тарифов Enterprise).

![](_media/614-2023-03-16-1.png)

   5. Проверить открытые смены у водителей (id курьера берем из лога iikoDriver или из запроса API) на точке, где подключен доставочный фронт.

> [!NOTE]
> Смены должны быть свежими

Проверка на фронте/беке для клиента:

![](_media/614-2023-03-16-2.png)

![](_media/614-2023-03-16-3.png)

   6. Проверить доставки по курьерам.

Запросы через TRN: \
Имена курьеров: *https://api-ru.iiko.services/**api/1/employees/couriers*\
Информация по курьерам по id *https://api-ru.iiko.services/**api/1/employees/couriers*\
Запрос координат (текущих и за период) должен быть не пустой *https://api-ru.iiko.services/**api/1/employees/couriers/locations/by\_time\_offset*

![](_media/614-2023-03-16-4.png)

![](_media/614-2023-03-16-5.png)

Список доставок *{{transportApiServerName}}**/api/1/deliveries/by\_delivery\_date\_and\_status*

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` {   "organizationIds": ["{{organization_id}}"],    "deliveryDateFrom": "2023-02-17T00:00:00Z", – текущее время на не более 3х дней выборки    "deliveryStatuses": [     "WaitCooking",     "ReadyForCooking",     "CookingStarted",     "CookingCompleted",     "Waiting",     "OnWay",     "Delivered"   ], } ``` |

\

![](_media/614-2023-03-16-6.png)\

\
