# Быстрый старт Карта на входе - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/2981889

Настройка
=========

Режим Карта на входе настраивается централизовано для всех мобильных устройств, подключаемых к одному плагину. Для этого в настройках плагина через web-админку включите галочку “Is Card On Enter Enabled“ в разделе General Settings. Сохраните настройки.

Open image-20191030-042818.png

![](https://media-cdn.atlassian.com/file/529ccd62-1c4a-4295-8513-d4e7e48cf8fd/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=760)

Активация настройки не требует перезапуск плагина, достаточно выполнить перелогин на смартфонах.

Порядок работы
==============

После логина в режиме Карта на входе стартовый экран приложения будет переведен в режим считывания идентификатора. Создать новый заказ с iikoWaiter в таком режиме нельзя.

В качестве идентификаторов могут использоваться:

*   QR-коды (через камеру)
    
*   Штрих-коды (через камеру)
    
*   NFC - метки (NFC считыватель).
    

Open image-20191030-043600.png

![](https://media-cdn.atlassian.com/file/f1976996-8b99-4c9a-8315-57e46b4a39f8/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=360)

QR или штрих-код

Open image-20191030-043623.png

![](https://media-cdn.atlassian.com/file/d4f6441e-a261-4bc6-98a7-7f79ed22840c/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=360)

NFC браслет

Open image-20210324-070523.png

![](https://media-cdn.atlassian.com/file/bc08235a-74a2-496f-9a83-984d3ed1e707/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=296)

После успешного считывания идентификатора происходит автоматический переход на экран редактирования заказа. Если заказ, привязанный к считанному идентификатору найден, то он будет открыт и отображен на экране. В противном случае будет показано сообщение об ошибке.

Возможные ошибки
================

Неверный идентификатор

Если считанные с идентификатора данные не прошли проверку формата данных.

Клиент не найден

Такой карты нет с справочники гостей БРД. Это означает, что такая карта даже не выпускалась.

Заказ не найден

К карте не привязан ни один заказ.

Использование бесконтактных браслетов
=====================================

В качестве идентификатора iikoWaiter для браслетов без доп. текста (метки 1K) использует серийный номер в HEX формате c “перевернутым” порядком выдачи байтов номера.

Open image-20220422-060549.png

![](https://media-cdn.atlassian.com/file/0bf1e277-2d39-4dd1-9442-674bcada1d51/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=296)

Open image-20220422-060605.png

![](https://media-cdn.atlassian.com/file/f7657023-734d-4d3e-bd0d-12e3f3092bdc/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-2981889&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0yOTgxODg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTAxOSwibmJmIjoxNzcwMjE2MTM5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.bJsMPR9pkDTUeQYbYu4dtmKnV4eiC9xuww7srXjb2gI&width=296)

Метка Mifare Classic 1k

В приложении NFC Tools серийный номер будет выглядеть как C5:C2:EA:BE, а приложение iikoWaiter отдавать это значение справа - налево BEEAC2C5

Подробнее про NFC метки по [ссылке](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/768966661 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/768966661")