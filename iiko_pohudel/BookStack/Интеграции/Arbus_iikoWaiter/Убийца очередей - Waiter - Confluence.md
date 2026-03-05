# Убийца очередей - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/9535489

Решение по приему заказов из очереди для предприятий формата QSR (Quick Service Restaurants, рестораны быстрого обслуживания, fast food). В часы пиковой нагрузки помогает не терять потенциальных покупателей и принимать заказы прямо из очереди без установки и оборудования полноценных кассовых мест.

Сотрудник с обычным смартфоном подходит к гостю в очереди, принимает заказ через приложение iikoWaiter и сразу отправляет заказ на печать (в производство). Заказ фиксируется в кассовой системе, а гостю сообщается цифровой номер его заказа (не столика!). Оплата может быть произведена сразу же при приеме заказа или позже на кассе.

В случае, если заказы из очереди оплачиваются непосредственно в очереди, то гостю остается забрать свой заказ на линии выдачи по номеру заказа. Фискальный чек в этом случае печатается на терминале главной кассы в момент платежа и сборщик заказов прикладывает его к заказу.

В случае, если заказы из очереди оплачиваются на кассе, то гость подходит к кассе, называет номер своего заказа, оплачивает его и получает собранный заказ через кассира или на линии выдачи. При этом к моменту оплаты заказ может быть уже готов, так как производство узнало о нем заранее.

Данный режим можно использовать и как режим **быстрого чека**, например, для работы в баре. Тогда у бармена не будет появляться диалог выбора стола и среди возможных действий будут только кнопки Оплата и Печать. При этом сами терминалы могут быть настроены в режиме Ресторана.

Порядок работы
==============

Сценарий работы сотрудника в очереди
------------------------------------

Ниже пошагово описывается порядок работы сотрудника, принимающего заказы из очереди при помощи приложения iikoWaiter.

Open image-20200130-162237.png

![](https://media-cdn.atlassian.com/file/a7f21eef-d306-49e4-b5e6-4ff1d31f3bec/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=680)

**Создание нового заказа**

После ввода ПИН кода открывается экран со списком заказов. Если открытых заказов нет, то будет выведено сообщение “У вас нет открытых заказов“.

Для начала обслуживания и ввода заказа необходимо нажать на кнопку “+”. Шаг выбора отделения и стола в таком режиме работы пропускается. На терминале ГК и в мобильном приложении будет создан и новый пустой заказ на отделении и столе, указанном в настройках плагина iikoWaiter.

Open image-20200130-162602.png

![](https://media-cdn.atlassian.com/file/39f3cf4b-1d24-4f48-8a61-765ec0d90af6/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=680)

**Редактирование и сохранение заказа**

В заголовке экрана будет отображаться номер текущего заказа, который нужно будет сообщить гостю.

Чтобы номера заказов были короткими и легко запоминались рекомендуется включить настройку ТП в iikoOffice “Начинать с 1 нумерацию заказов в каждой кассовой смене“.

После ввода в заказ, выбранных гостем блюд и напитков, заказ можно:

*   сохранить
    
*   отпечатать на кухню
    
*   оплатить и закрыть (требуются дополнительные настройки)
    

Open image-20200130-162733.png

![](https://media-cdn.atlassian.com/file/f90f8c26-6d25-4e68-b221-4a0abaa11ee1/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=680)

**Просмотр и изменение существующих заказов**

После выхода из режима редактирования заказа он появится в списке сохраненных заказов (если заказ не оплачивается сразу с мобильного терминала iikoWaiter). На плитке заказа также виден его порядковый номер (не номер стола) и начальные позиции заказа.

При необходимости такой заказ можно открыть заново и, например, дополнить какими-то блюдами.

Open image-20200130-162807.png

![](https://media-cdn.atlassian.com/file/c78cb1e7-1abc-479d-a895-0ad9882ed189/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=680)

**Обновление списка**

В списке может быть несколько открытых заказов. Заказы упорядочиваются по времени создания. В начале списка отображаются заказы, созданные последними.

Заказы могут иметь разные статусы, отображаемые разными цветами с текстовой подсказкой.

Список обновляется автоматически при выходе из режима редактирования заказа. Для ручного обновления списка нужно “потянуть“ его вниз до появления визуального признака обновления.

Сценарий работы кассира на главной кассе
----------------------------------------

В случае, если заказы из очереди оплачиваются на кассе, то гость подходит к кассе, называет номер своего заказа. Кассир переходит в список открытых неоплаченных заказов через режим доп. меню и выбирает нужный заказ по номеру.

Также переход на заказ из очереди планируется сделать через Табы, присваивая заказу Таб с его номером.

Далее кассир принимает оплату и закрывает заказ на главной кассе стандартным способом с распечаткой фискального чека. После оплаты заказ становится закрытым и уходит из списка заказов на iikoWaiter.

Настройка режима
================

Режим рекомендуется использовать при включенном режиме фаст-фуд у группы в бэк-офисе.

Open Снимок экрана 2022-08-04 132934.png

![](https://media-cdn.atlassian.com/file/0c94aee4-4893-4714-988a-bb7744130dec/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=680)

Отключите отображение курсов для отделений. Для этого:

1.  Временно переключите группу в режим ресторана
    
2.  Переключите галочки “Показывать панель курсов“ у отделений
    
3.  Верните режим фаст-фуда
    
4.  Перезагрузите фронт
    

Open Снимок экрана 2022-08-04 133027.png

![](https://media-cdn.atlassian.com/file/5b5e08f0-9fa3-4065-ac3a-61582b485eac/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=733)

Чтобы кассир, работающий на главной кассе, и сотрудник, принимающий заказы из очереди через iikoWaiter, не мешали друг другу в работе, необходимо заказы из очереди оформлять на стол, отличный от стола по умолчанию для кассира FF, определённого в настройках ТП в iikoOffice.

Это определяется настройками на плагине iikoWaiter.

**Default section name.** Имя отделения по умолчанию. Имя отделения задается строковым значением названия отделения. Можно использовать тоже самое отделение, что и для стола по умолчанию в настройках iikoOffice, но задать другой номер стола. Можно создать отдельное отделение под источник заказов из очереди.

**Default table number.** Номер стола по умолчанию. Данный номер стола должен существовать в списке столов отделения, заданного в Default section name.

Open image-20200130-050822.png

![](https://media-cdn.atlassian.com/file/d948927a-1c73-423e-9ffa-458600253601/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-9535489&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05NTM1NDg5IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODU3OCwibmJmIjoxNzcwMjE1Njk4LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.8yxB_Rpv6CZ82uXkquG3Praz5oUGCkesgfNdv79fmd4&width=722)

### Совместимость с другими режимами и настройками

Активная настройка обязательного ввода количества гостей игнорируется. Диалог запроса не появляется, количество гостей автоматом задается равным 1.

Возможные проблемы
==================

**Ошибка "Cannot use course ..." в режиме фастфуда**

Причина - не отключено отображение курсов у отделений

Решение - [Убийца очередей | Настройка режима](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/9535489#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%80%D0%B5%D0%B6%D0%B8%D0%BC%D0%B0)Preview

**Режим не активируется**

Возможные причины:

*   Некорректные параметры Default section name и Default table number (не указаны, или неверно указано имя отделения, или в отделении нет нужного номера стола). Проверьте настройки и сохраните их. Выполните после этого перелогин в приложении.  
      
    
*   Версия мобильного приложения не соответствует минимальным требованиям. Обновите мобильное приложение.