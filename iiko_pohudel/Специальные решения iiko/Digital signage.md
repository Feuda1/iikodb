---
title: Digital signage 
source: https://ru.iiko.help/articles/special-iiko/digital-signage
publication: Специальные решения iiko
---

# Digital signage 

Разработчик  плагина: iiko

**Digital signage** - это решение, которое позволяет настроить и запустить рекламный монитор (aka customer screen) на кассе.

Схема работы
------------

* На кассу кладётся плагин Resto.Front.Api.DigitalSignage ([Скачать](http://rapid.iiko.ru/plugins/Resto.Front.Api.DigitalSignage)).
* При запуске плагин создаст конфигурационый файл appsettings.json в  каталоге %appdata%\iiko\CashServer\PluginConfigs\Resto.Front.Api.DigitalSignage с параметрами. При необходимости отредактируйте его и перезапустите iikoFront.\
  Описание параметров:

| Параметр | Описание | Значение по умолчанию |
| --- | --- | --- |
| ServiceAddress | Адрес запуска CustomerScreen | http: //\*-9150 |
| ShowCustomerScreenWindow | Запускать внешнее приложение CustomerScreen | true |
| AllowSingleDisplayForCustomerScreen | При true плагин сможет запускать окно CustomerScreen на дисплее, на котором запущен iikoFront | false |
| DisplayNumber | Номер монитора для отображения |  |
| DefaultCallTimeout | Время ожидания, перед первым запрос для получения настроек iikoWeb | "00:00:30" |
| UpdateFrequencylnSeconds | Периодичность запроса настроек iikoWeb | "00:05:00" |
| TernimalMode  (в версии V8.8.7.3 и выше параметр переименован в TerminalMode) | Ul\_mode - Приложениие реалирует только на действия в UI Front (переход к заказу, добавление элементов)  API\_mode - Приложениие реалирует на заказы измененные через API | Ul\_mode |
| LogPerformance | Включить дополнительное логирование (для случаев неправильной работы приложения) | false |
| InactivityChangeScreenTimeout | Таймаут перехода на "экран ожидания" при неактивности со стороны пользователя | 00:02:00 |
| UseExternalDataToHideOrder | Экран на основании данного объекта после оплаты заказа перейдет на "экран итого" Содержит IsActive и Key. (Используется только при TernimalMode = API\_mode) |  |
| IsActive | Если true, то объект UseExternalDataToHideOrder включен | false |
| Key | Наименование ключа в ExternalData заказа, на который ориентируется плагин. Если значение ключа становится не пустым, то экран перейдет на "экран ожидания" | "SaveTime" |
| UseExternalDataToShowPaymentScreen | Экран на основании данного объекта переходит на "экран итого" и обратно на "экран заказа". Содержит 3 параметра: IsActive, Key и Value. (Используется только при TernimalMode = API\_mode) |  |
| IsActive | Если true, то объект UseExternalDataToShowPaymentScreen включен | false |
| Key | Наименование ключа в ExternalData заказа, на который ориентируется плагин. | "ORDER\_TOTAL\_SCREEN" |
| Value | Значение ключа, при котором экран перейдет на "экран ожидания". Если значаение ключа меняет на противоположное, то будет выполнен возврат на "экрна заказа" | true |
| KeepConfirmationScreenAfterBack | Используется при включеном "экране итого".   * Если true, то при нажатии кнопки "назад" из режима "экран итого" на экране покупателя будет отображаться "экран итого", т.е. возврата на "экран заказа" не произойдет. При этом если заказ будет изменен, то эти изменения отобразятся на "экране итого" * Если false, то при нажатии кнопки "назад" будет возврат экрана покупателя на "экран заказа". | false |

* При запуске фронта плагин регистрирует кассу в iikoWeb (через подключение к iikoCloud).

* После регистрации в iikoWeb в приложении "Экран покупателя" в разделе "Настройка касс" (customer-screen/index.html#/theme-mapping) появится зарегистрированная касса.

* Пользователь настраивает тему и кампанию, ассоциирует кампанию с кассой.

* Плагин на кассе периодически (раз в 10 секунд) запрашивает у iikoWeb настройки.

* Плагин кеширует ресурсы, полученные из настроек, в папке %appdata%\iiko\CashServer\EntitiesStorage\Plugins\Resto.Front.Api.DigitalSignage

* Плагин запускает отдельное окно на втором мониторе, где отображает содержимое согласно полученным настройкам.

### API

Плагин реализует API для сторонних разработчиков. API доступно по порту 9150.

|  |  |  |  |
| --- | --- | --- | --- |
| **uri** | **http verb** | **описание** | **пример** |
| api/qr/hide | POST | Скрыть отображаемый QR код. |  |
| api/qr/show | POST | Показать QR код указанного типа. | {  "qrType": "SberPayQR",  "parameters": {  "bottomSign": "as;dlfkjas;dflkajsd;lfkj",  "sum": "1000 рублей",  "topLogo": "data:image/png;base64, ... iVggg==",  "qr": "data:image/gif;base64,R0lGODdhZAFkAYAAAP///wAAACwAAAAAZAFkAQAC/oSPqc ... 85ttXAAAOw=="  }  } |

### FAQ

***Как определить, подключен ли плагин к iikoCloud?***

Диагностика производится по логу плагина.

\

Сообщение "UpdateSettings: call handshake" говорит о начале подключения плагина к iikoCloud; сообщение "Handshake finished successfully." об успешном подключении. Если при handshake произошла ошибка - создайте заявку на разработку.

Сообщение "UpdateSettings: request terminal settings." говорит о начале получения настроек терминала из iikoWeb; сообщение "UpdateSettings: got terminal settings." об успешном окончании. Если при UpdateSettings произошла ошибка - создайте заявку на разработку.

### Проблемы

| Проблема | Описание | Решение |
| --- | --- | --- |
| ``` TerminalNotFoundException ``` | Вероятнее всего, нарушилась структура подчинения группа/терминал в ЕЦО. | Завести SPRT на команду "External (Ruslan)" для сброса ревизии по проблемной организации. |
| Не запускается плагин:  ``` IikoWebAddressNullException ``` | Для организации, от имени которой производится работа, не установлен соответствующий адрес лк в iikoWeb. | Обратиться в команду iikoWeb для принудительной простановки адреса. |
| ``` ExchangeDisabledException ``` | Для терминальной группы выключен обмен с iikoCloud (в приложении настроек iikoTransport: integration-management/ru-RU/index.html/settings/transport). | Поставить галочку напротив нужной терминальной группы в секции "Включение терминальных групп для работы через iikoTransport" приложения настроек iikoTransport. |
| Не запускается фронтовый плагин:  Couldn't create plugin instance, constructor thrown an exception:  Could not parse the JSON file. Error on line number '1': ' | Повреждённый файл конфигурации appsettings.json.  Подробнее в [комменте](https://jira.iiko.ru/browse/SPRT-24891?focusedCommentId=493914&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-493914) к SPRT-24891.  Проблема решена в TRN-1047. Плагин собран и выложен на [rapid.iiko.ru](http://rapid.iiko.ru/). | Взять последнюю версию плагина. |

