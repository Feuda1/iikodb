---
title: PBF Aisino (POSConnector)
source: https://ru.iiko.help/articles/special-iiko/pbf-aisino
publication: Специальные решения iiko
---

# PBF Aisino (POSConnector)

Разработчик плагина: iiko

Шаг 1. Установка POSConnector
-----------------------------

> [!WARNING]
> Если плагин при вызове терминала дает ошибку «Не удалось получить фабрику класса COM для компонента с CLSID {CE1D5C7D-4E4A-408C-95A4-FF074D6A3E95} из-за следующей ошибки: 80040154 Класс не зарегистрирован.. > значит, либо POSConnector не установлен, либо стоит 64-битная версия. Плагин поддерживает только 32-битный вариант. Удалите неподдерживаемую версию через «Программы и компоненты» и установите рекомендованную из инструкции.

* Скачайте и запустите установку [POSConnector](_media/POSConnector-0.1.16_x86.zip) - библиотеки для работы с терминалом
* Отметьте все галочки и нажмите далее\
  ![](_media/pbf-aisino-2024-08-07-1.png)
* Укажите пусть к месту размещения POSConnector (рекомендуется оставить без изменений)![](_media/pbf-aisino-2024-08-07-2.png)
* Нажмите Install\
  ![](_media/pbf-aisino-2024-08-07-6.png)
* дождитель установки и появления окна настройки порта, выберите **Да**\
  ![](_media/pbf-aisino-2024-08-07-7.png)
* Подключите терминал
* В окне укажите номер com порта, на который установился терминал и нажмите **Далее**\
  ![](_media/pbf-aisino-2024-08-07-8.png)
* Завершите устаноку.
* если используется терминал AISINO, то в файле C:\POSConnector\PbfProxy\config.ini  измените значение параметра **bufferSize** на 4096 и перезапустите сервис **PBF Proxy Service**\
  ![](_media/pbf-aisino-2025-10-13.png)

Шаг 2. Установка плагина
------------------------

Состав плагина:

* Resto.Front.Api.AisinoPaymentPlugin.dll – библиотека плагина
* Resto.Front.Api.AisinoPaymentPlugin.dll.config – конфигурационный файл

Поместитн все файлы в папку C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.AisinoPlugin

Настроите конфигурационный файл. Ниже приведен **пример** **заполнения** конфигурационного файла. 

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ```         <Resto.Front.Api.AisinoPaymentPlugin.Properties.Settings>             <setting name="tid" serializeAs="String">                 <value>demo0001</value>             </setting>             <setting name="currency" serializeAs="String">                 <value>643</value>             </setting>             <setting name="timeout" serializeAs="String">                 <value>180000</value>             </setting>         </Resto.Front.Api.AisinoPaymentPlugin.Properties.Settings></span> ``` |

Описание параметров:

* **tid** - идентификатор терминал (предоставляется банком);
* **currency** - код валюты;
* **timeout** - таймаут проведения оплаты (в милисекундах)\

Шаг 3. Запуск плагина
---------------------

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\plugin-Resto.Front.Api.AisinoPaymentPlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

Шаг 4. Настройка типа оплаты в iikoOffice
-----------------------------------------

Запустите iikoOffice

Перейдите в Розничные продажи - Типы оплат - Добавить. Настройте плагин, как показано на картинке

![](_media/pbf-aisino-2024-08-07.png)\

Как оплатить заказ.
-------------------

После всех настроек, тип оплаты будет в разделе банковские карты, используйте его, как обычный тип оплаты – указывая сумму и нажимая «Оплатить».

