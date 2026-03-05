---
title: UCS Shelter
source: https://ru.iiko.help/articles/special-iiko/ucsshelter
publication: Специальные решения iiko
---

# UCS Shelter

Установка плагина
-----------------

Состав плагина:
\
![](_media/topic-img000111.png)

Чтобы установить плагин:

1. Скопируйте все файлы в папку C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.UcsShelterPlugin.
2. Настройте конфигурационный файл Resto.Front.Api.UCSSHelterPlugin.dll.config.

* UnitNum — номер точки.
* Server — адрес сервера.
* PublicKey, PrivatKey — публичный и приватный ключ.
* UseMultipleTransactions — выбор кода транзакции в зависимости от точки оплаты.
* DefaultTransaction — код транзакции, когда выбор выключен или точка оплаты не найдена.
* Transactions — массив значения имя POS|код транзакции, используется только, когда включен выбор кода транзакции.
* IikoServer, IikoLogin, IikoPassword — используется только, если включена галка UseMiltipleTransactions.

![](_media/topic-img000210.png)

3. Запустите iikoFront.

После запуска фронта создайте тип оплаты в iikoOffice:

![](_media/topic-img00037.png)

После создания типа оплаты можно работать.

Принцип работы
--------------

1. При выборе нужного типа оплаты, необходимо выбрать действие:
![](_media/topic-img00042.png)2. В зависимости от выбранного действия, введите необходимый идентификатор.
![](_media/topic-img00052.png)3. Если гостей больше одного, выберите нужного гостя.
4. Подтвердите гостя, сверив его фотографию (при наличии).
5. Закройте заказ так же, как и любым другим типом оплаты.

