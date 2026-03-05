---
title: Halyk
source: https://ru.iiko.help/articles/special-iiko/halyk
publication: Специальные решения iiko
---

# Halyk

Шаг 1. Установка и настройка плагина
------------------------------------

Состав плагина:

* Resto.Front.Api.HalykPaymentPlugin.dll – основной файл
* Resto.Front.Api.HalykPaymentPlugin.config – конфигурационный файл
* Остальное файлы - дополнительные библиотеки, нужные для корректной работы плагина.
* Скопируйте папку "Resto.Front.Api.HalykPaymentPlugin" в C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ и поместите туда все файлы плагина

Отредактируйте конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <Resto.Front.Api.HalykPaymentPlugin.Properties.Settings>             <setting name="websocket_server" serializeAs="String">                 <value>wss://halyk.iikoreserve.online</value>             </setting>             <setting name="connect_to_socket" serializeAs="String">                 <value>True</value>             </setting>             <setting name="print_precheque" serializeAs="String">                 <value>True</value>             </setting>             <setting name="precheque_url" serializeAs="String">                 <value />             </setting>         </Resto.Front.Api.HalykPaymentPlugin.Properties.Settings> ``` |

Описание параметров конфигурационного файла:

* **websocket\_server** - Адрес WebSocket-сервера, через который осуществляется обмен с платёжным терминалом.
* **connect\_to\_socket** - Включает или отключает подключение к сокету. При значении True плагин устанавливает соединение с сервером.
* **print\_precheque** - Определяет, нужно ли печатать предчек перед оплатой.
* **precheque\_url** - URL для загрузки или отображения предчека. Если не используется — оставляется пустым.

Шаг 2. Проверка запуска плагина
-------------------------------

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение
* Проверьте корректность запуска по лог-файлу
* %appdata%\iiko\CashServer\Logs\Resto.Front.Api.HalykPaymentPlugin.log

Пример успешного запуска плагина

![](_media/halyk-2025-10-06.png)

Шаг 3. Настройка типа оплаты в iikoOffice
-----------------------------------------

* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «HalykPayment». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Является фискальным"
* Сохранить изменения

![](_media/halyk-2025-10-06-1.png)\

