# Настройка - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/1802324

*   1 [Варианты конфигурации](#%D0%92%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82%D1%8B-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
*   2 [iikoCard5 базовый вариант](#iikoCard5-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D1%8B%D0%B9-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82)
    *   2.1 [Редактирование параметров](#%D0%A0%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2)
*   3 [iikoCard5 полный вариант](#iikoCard5-%D0%BF%D0%BE%D0%BB%D0%BD%D1%8B%D0%B9-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82)
    *   3.1 [Редактирование параметров](#%D0%A0%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2.1)
*   4 [Возможные ошибки](#%D0%92%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8)

Параметры настройки устанавливаются при помощи web-админки плагина (http://localhost:8105) на странице Settings.

Варианты конфигурации
---------------------

1.  Нативная iikoCard5 в чистом виде. Может быть не только лояльностью, но и депозитной системой (карта на входе).
    
    1.  Может быть настроена в базовом варианте, когда через вейтер можно просто зачекинить гостя БРД. Получаем только GuestInfo
        
    2.  Может быть настроена в полном варианте с подключением к POS серверу iikoCard5. Получаем GuestInfo, Балансы, Спецпредложения
        
2.  iikoCard5 комбинированная с wallet провайдером. CardPR. Не используют собственного плагина для работы. Вся авторизация идет через гостей БРД по чистому номеру карты.
    
3.  Альтернативные плагинные в чистом виде с http интеграцией. PrimeHill. [Loona.ai](http://Loona.ai "http://Loona.ai")
    
    1.  Могут быть в совсем усеченном варианте. Получаем только логического гостя.
        
    2.  Могут быть в усеченном варианте. Получаем только GuestInfo
        
    3.  Могут быть в расширенном варианте с Балансами и Спецпредложениями.
        
4.  Альтернативные плагинные в чистом виде через ExternalData. CardsPro. Эти плагины подписываются на изменение заказа
    

iikoCard5 базовый вариант
-------------------------

Для настройки базового варианта включите галочку Is IikoCard Enabled. Эта настройка достаточна, чтобы активировать в приложении кнопку чекина гостей. Сам чекин выполняется плагином iikoWaiter на уровне привязки Гостя БРД к заказу. Возможно использование только статического номера карты.

### Редактирование параметров

Доступ к настройкам плагина осуществляется по адресу: [http://localhost:8105/](http://localhost:8105/ "http://localhost:8105/")

Для вступления настроек в силу необходимо нажать на кнопку Save settings внизу страницы настроек. Данные настройки применяются “на лету”, не требуя перезагрузки плагина.

iikoCard5 полный вариант
------------------------

Расширяет возможности базового варианта, позволяя официанту в момент привязки сразу видеть доступные для данного Гостя общие или персональные маркетинговые предложения, а также доступные остатки на кошельках.

По согласованию с гостем официант может сразу добавить выбранный подарок в заказ.

Акции, спецпредложения и подсказки настраиваются в соответствующих разделах iikoCard 5 и подгружаются в моменте.

### Редактирование параметров

Доступ к настройкам плагина осуществляется по адресу: [http://localhost:8105/](http://localhost:8105/ "http://localhost:8105/")

Open image-20221019-114645.png

![](https://media-cdn.atlassian.com/file/b39037fd-e7f0-4008-8ff0-d40f14d1138f/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-1802324&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xODAyMzI0IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODkzNiwibmJmIjoxNzcwMjE2MDU2LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.UmtqUKleCHZ89J6sN5WBLOES8suLYQMbKXHR310iuTQ&width=702)

**Параметр**

**Описание**

**Параметр**

**Описание**

Server Address

Адрес и порт расположения POS сервера iikoCard5.

Enabled

Необходимо активировать, если в качестве системы лояльности используется iikoCard.

Данный параметр влияет на содержание экранов интерфейса iikoWaiter, связанных с функционалом чекина гостей. В случае активации на панели действий появляется кнопка “Чекин“.

Нельзя одновременно включать с параметром Is External Loyalty Enabled.

Bonus payment type

GUID идентификатор типа [оплаты бонусов iikoCard](https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/697827405 "https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/697827405")

Deposit payment type

GUID идентификатор типа оплаты депозитов iikoCard

После ввода значений параметров рекомендуется проверить работоспособность соединения с POS сервером iikoCard нажатием на кнопку Check connection.

Для вступления настроек в силу необходимо нажать на кнопку Save settings внизу страницы настроек. Данные настройки применяются “на лету”, не требуя перезагрузки плагина.

Open image-20210318-024502.png

![](https://media-cdn.atlassian.com/file/a90062dd-5589-43d0-a23f-107f5e614d77/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-1802324&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xODAyMzI0IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODkzNiwibmJmIjoxNzcwMjE2MDU2LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.UmtqUKleCHZ89J6sN5WBLOES8suLYQMbKXHR310iuTQ&width=762)

Возможные ошибки
----------------

Раздел находится в стадии доработки.