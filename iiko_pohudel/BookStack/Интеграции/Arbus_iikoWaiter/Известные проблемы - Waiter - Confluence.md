# Известные проблемы - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/821133313

Versioned entity was modified before actions execution
------------------------------------------------------

`Versioned entity Resto.Front.Api.V6.Data.Orders.Order was modified before actions execution. Expected version 0, actual version: ***`

**Причина:** Главный терминал установлен в режим “Не синхронизировать”.

RestaurantSectionItemExtensions
-------------------------------

System.ArgumentNullException Resto.Front.Api.V6.Extensions.**RestaurantSectionItemExtensions**.<>c.<ImageElementsToApiImageElements>b\_\_1\_0(IRestaurantSectionImage item).

**Причина:** В настройках ресторана используются схемы залов. Одна из схем залов не имеет столов. (Баг iikoFront).

**Решение:** удалить схему залов без столов. iiko 7.6.7003.0. Если не помогло, то в любом случае что-то со схемой зала. Ошибка возникает на стороне iikoFront.

Как вариант попробуйте следующее:

1.  В списке схем залов скопируйте текущую схему. Она добавится в список как неактивная.
    
2.  Удалите текущую активную схему зала
    
3.  Перегрузите фронт и проверьте стартанул ли плагин
    

System.InvalidOperationException: Section for table \*\*\* not found.
---------------------------------------------------------------------

`System.InvalidOperationException: Section for table (Id = GUID, Number = ...) not found.`

**Причина:** Баг в Office RMS-53323, приводящий к ошибке в Resto.Front.Api.V7.

**Решение:**

1.  Обновить Front/Office до 8.0.6 и выше.
    
2.  На БД Front выполнить скрипт ниже чтобы найти удаленный объект. GUID взять из сообщения об ошибке в логе WaiterServer.
    
3.  Восстановить отделение стола.
    
4.  Удалить отделение через Office.
    

`SELECT [Id] ,[Type] ,[Xml] FROM [Entities] where xml like '%GUID%'`

Template “…“ has scale “…“, therefore product size must be specified.
---------------------------------------------------------------------

Для блюд со схемой модификаторов на экране выбора модификаторов не отображается группа с размерами блюда. Воспроизводится на версиях iiko 7.7.7, 7.9.1.

Open image-20211215-122931.png

![](https://media-cdn.atlassian.com/file/f7c1addd-8f4a-4494-9a39-45dab83b764d/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-821133313&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC04MjExMzMzMTMiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE4OTI2LCJuYmYiOjE3NzAyMTYwNDYsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.MoHADsP4xZEDgLJeKVkFhyZnf3Nt-R4GbIjPpSNILyM&width=640)

**Причина:** не установлена.

**WA:** Попробуйте в карточке блюда для разных размеров выставить разные коэффициенты. Не забываем обновить кэш меню плагина (WaiterServer: Обновить меню).

Не приходят push-уведомления о готовности блюд
----------------------------------------------

Проверка: В браузере [iikoWaiter.ru](http://iikowaiter.ru "http://iikowaiter.ru") не открывается через https.  
Причина: Старая необновлённая **Windows 7**, у которой 30.09.2021 истёк корневой сертификат "DST root ca x3".

Решение: [windows 7 dst root ca x3](https://www.google.ru/search?q=windows+7+dst+root+ca+x3&sxsrf=AOaemvJROik0-uy8cG40SGhMvrGmNgM-EA%3A1637140786293&ei=MsmUYYGZEYbrrgSdsYSQAQ&oq=windows+7+dst&gs_lcp=Cgdnd3Mtd2l6EAMYADIFCAAQgAQyBQgAEIAEMgUIABDLATIFCAAQgAQyBQgAEIAEMgUIABCABDIFCAAQgAQyBQgAEIAEMgUIABCABDIGCAAQFhAeOgQIIxAnOgQIABBDOgcIABCxAxBDOggIABCABBCxAzoNCAAQgAQQhwIQsQMQFDoOCC4QgAQQsQMQxwEQowI6BwgjELECECc6BwgAEIAEEAo6BwgAELEDEAo6BwgjEOoCECc6CggAEIAEEIcCEBQ6BwgAEAoQywFKBQg8EgE2SgQIQRgAUABY1y5gnzpoB3ACeACAAfoBiAGxDpIBBjEuMTIuMZgBAKABAbABCsABAQ&sclient=gws-wiz "https://www.google.ru/search?q=windows+7+dst+root+ca+x3&sxsrf=AOaemvJROik0-uy8cG40SGhMvrGmNgM-EA%3A1637140786293&ei=MsmUYYGZEYbrrgSdsYSQAQ&oq=windows+7+dst&gs_lcp=Cgdnd3Mtd2l6EAMYADIFCAAQgAQyBQgAEIAEMgUIABDLATIFCAAQgAQyBQgAEIAEMgUIABCABDIFCAAQgAQyBQgAEIAEMgUIABCABDIGCAAQFhAeOgQIIxAnOgQIABBDOgcIABCxAxBDOggIABCABBCxAzoNCAAQgAQQhwIQsQMQFDoOCC4QgAQQsQMQxwEQowI6BwgjELECECc6BwgAEIAEEAo6BwgAELEDEAo6BwgjEOoCECc6CggAEIAEEIcCEBQ6BwgAEAoQywFKBQg8EgE2SgQIQRgAUABY1y5gnzpoB3ACeACAAfoBiAGxDpIBBjEuMTIuMZgBAKABAbABCsABAQ&sclient=gws-wiz")

Другие способы решения проблем: [Уведомления | Решение проблем](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/2457681#%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC)Preview

PaymentActionFailedException: The order was not paid. Cannot perform remote payment
-----------------------------------------------------------------------------------

**Причина:** Если режим обслуживания ресторан и в отделениях выставлена сервисная печать до/после оплаты происходит проблема оплаты заказа через апи фронта.  
**Решение:** В настройках отделения, на котором не закрывается заказ, нужно выставить параметр “автоматическая сервисная печать - отключена”. Проблема исправлена в 8.0.6

Ошибка подключения к POS серверу iikoCard
-----------------------------------------

В веб-админке плагина при выполнении Check connection для Card5 возвращается сообщение об ошибке.

Wrong user name \[ \] or password \[6\*\*\*6\]

**Решение:**

1.  Выполнить диагностику POS сервера на предмет установленной последней всерии
    
2.  Выполнить обновление подключений в списке приложений [iiko.biz](http://iiko.biz "http://iiko.biz")
    
3.  Сбросить БД POS сервера
    

Ошибка подключения приложения под iOS 18.0
------------------------------------------

При попытке подключения приложения к кассе через QR-код после установки приложения на телефон выходит сообщение

**Ошибка.** Вероятно соединение с интернетом прервано.

**Причина:**

Cбой в применении разрешения на работу приложения в локальной сети со стороны операционной системы iOS телефона. Характерно для версии iOS 18.

**Решение:**

Проверьте, что в настройках приложения разрешено использование локальной сети. Разрешение необходимо при работе через внутренний Wi-Fi.

Open image-20250123-044141.png

![image-20250123-044141.png](https://media-cdn.atlassian.com/file/f38508eb-ef95-4760-bef6-1f41d8b5b3f5/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-821133313&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC04MjExMzMzMTMiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE4OTI2LCJuYmYiOjE3NzAyMTYwNDYsImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.MoHADsP4xZEDgLJeKVkFhyZnf3Nt-R4GbIjPpSNILyM&width=280)

Перегрузите телефон и попробуйте выполнить процедуру подключения по QR снова.

Ошибка “Cashier not set yet” или “Failed to reserve cashier”
------------------------------------------------------------

При попытке печати фискального чека выходит ошибка.

**Причина:**

Не хватает лицензии 19043118 WaiterPlugin.

**Решение:**

Проверить, что есть свободная лицензия 19043118 WaiterPlugin и при необходимости добавить ее.