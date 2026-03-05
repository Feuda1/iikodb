---
title: AlfaUP
source: https://ru.iiko.help/articles/special-iiko/alfaup
publication: Специальные решения iiko
---

# AlfaUP

Разработчик плагина: iiko

Шаг 1. Установка и настройка плагина
------------------------------------

Состав плагина:

* Resto.Front.Api.AlfaUpPlugin.dll – основной файл
* Resto.Front.Api.AlfaUpPlugin.config – конфигурационный файл
* Остальное файлы - дополнительные библиотеки, нужные для корректной работы плагина.
* Создайте папку Resto.Front.Api.AlfaUpPlugin в C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ и поместите туда все файлы плагина

Отредактируйте конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>         <Resto.Front.Api.AlfaUpPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>https://dev-api.homeloyalty.ru:7723</value>             </setting>             <setting name="username" serializeAs="String">                 <value>admin@mail.ru</value>             </setting>             <setting name="password" serializeAs="String">                 <value>admin</value>             </setting>             <setting name="merchant_id" serializeAs="String">                 <value>a445cf66-e651-2389-b7e6-67b8e878532c</value>             </setting>             <setting name="shop_id" serializeAs="String">                 <value>1</value>             </setting>             <setting name="discount" serializeAs="String">                 <value>AlfaUP</value>             </setting>         </Resto.Front.Api.AlfaUpPlugin.Properties.Settings>     </applicationSettings> ``` |

Описание параметров конфигурационного файла:

* **server** - адрес сервера API, с которым работает плагин.
* **username** - логин для авторизации на сервере.
* **password** - пароль для авторизации.
* **merchant\_id** - уникальный идентификатор партнёра
* **shop\_id** - идентификатор торговой точки.
* **discount** -  укажите название скидки так, как она заведена в iikoOffice

Шаг 2. Проверка запуска плагина
-------------------------------

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение
* Проверьте корректность запуска по лог-файлу
* %appdata%\iiko\CashServer\Logs\Resto.Front.Api.AlfaUpPlugin.log

![](_media/alfaup-2025-09-09.png)

Шаг 3. Добавление скидки
------------------------

* Запустить iikoFront.
* В iikoOffice перейдите в Дисконтная система - Скидки и надбавки - Добавить.
* Название и название в пречеке можете указать любое. После нажимаем далее
* Добавьте скидку как указано на картинках
* Пропишите наименование скидки в параметре **discount\_type** файла конфигурации

![](_media/alfaup-2025-09-10.png)

Шаг 4. Настройка типа оплаты в iikoOffice
-----------------------------------------

* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «AlfaUP». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Проводить как скидку"
* В поле Скидка выберите заранее созданную скидку

![](_media/alfaup-2025-09-10-1.png)\

