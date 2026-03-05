# Разделение по точкам продаж (2 ФР) - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/932184068/2

Если продажи в зале ресторана осуществляются от разных ЮЛ (например, кухня с ИП, алкоголь с ООО), то оплата заказов через iikoWaiter будет выполняться с разделением по точкам продаж как и на основной кассе iiko (режим 2 ФР).    

Если оплачиваемый заказ содержит блюда, относящиеся к разным точкам продаж, то в момент инициирования операции оплаты официант получит уведомление о разделении заказа с запросом на подтверждение разделения исходного заказа.

Open 69B2B179-75D6-40C3-B29B-CC5A320BF47B\_1\_105\_c-20220527-074554.jpeg

![](https://media-cdn.atlassian.com/file/3463e196-6225-47cf-afb4-0ed5377ce066/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-932184068&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05MzIxODQwNjgiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE4OTg5LCJuYmYiOjE3NzAyMTYxMDksImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.VdOtMZmo21PZdAfmhQafbLx5TaFGaYV5W_saWY6KbWc&width=302)

Спрашивать кассира (Allowed)

Open 10F36C24-2923-47C7-96EF-BF09B6B833A9\_1\_105\_c-20220527-074618.jpeg

![](https://media-cdn.atlassian.com/file/3fbdea8c-0362-4857-bdca-a689948b9a08/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-932184068&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05MzIxODQwNjgiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE4OTg5LCJuYmYiOjE3NzAyMTYxMDksImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.VdOtMZmo21PZdAfmhQafbLx5TaFGaYV5W_saWY6KbWc&width=302)

Не спрашивать кассира (Required)

Если официант подтвердит разделение, то заказ будет разделен автоматически. После разделения каждый заказ оплачивается по отдельности в обычном режиме. Выбирать при оплате нужный кассовый аппарат не требуется. Маршрутизация произойдёт с учетом настроек соответствия типов мест приготовления точкам продаж.

Для включения в iikoWaiter поддержки режима 2ФР делать какие-то специальные настройки не требуется. Настройка разделения заказа определяется соответствующими параметрами в iikoOffice.

Если в настройках iikoOffice активирована опция «Спрашивать кассира о разделении на несколько мест печати», то официант при запросе о разделении может выбрать вариант оплатить весь заказ целиком через точку продаж по умолчанию.

Open image-20251215-104446.png

![image-20251215-104446.png](https://media-cdn.atlassian.com/file/fd15ce15-ff7a-4130-90a1-f29d37b4348e/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-932184068&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC05MzIxODQwNjgiOlsicmVhZCJdfSwiZXhwIjoxNzcwMjE4OTg5LCJuYmYiOjE3NzAyMTYxMDksImh0dHBzOi8vaWQuYXRsYXNzaWFuLmNvbS9hcHBBY2NyZWRpdGVkIjpmYWxzZX0.VdOtMZmo21PZdAfmhQafbLx5TaFGaYV5W_saWY6KbWc&width=507)

Настройка iikoOffice для группы станций

Чтобы быстро рассчитать гостя переходите к оплате через быстрые действия с заказом на экране со всеми заказами.

При вызове функции оплаты с экрана списка заказов после подтверждения разделения в приложении открывается экран оплаты по одной из точек продаж.

При вызове функции оплаты с экрана редактирования заказа (изнутри заказа) после подтверждения разделения официант будет перенаправлен на страницу списка заказов, с которой он далее может оплатить заказы по отдельности.

Новый чекаут
------------

После объединения кнопок Пречек и Оплата в единую кнопку Расчет на экране Заказа запрос разделения по кассам будет активироваться на экране Чекаута при нажатии на кнопку Оплата.