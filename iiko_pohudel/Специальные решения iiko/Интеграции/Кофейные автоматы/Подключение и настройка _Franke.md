---
title: Подключение и настройка "Franke"
source: https://ru.iiko.help/articles/special-iiko/podklyuchenie-i-nastroyka-franke
publication: Специальные решения iiko
---

# Подключение и настройка "Franke"

Разработчик плагина: iiko

Шаг 1. Установка плагина

**Состав сборки**

Resto.Front.Api.FrankoPlugin.dll – основной файл

Resto.Front.Api.FrankoPlugin.dll.config – конфигурационный файл

Для установки необходимо поместить все эти файлы в папку

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.FrankoPlugin

Потом необходимо отредактировать конфигурационный файл.

\

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.FrankoPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.FrankoPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.FrankoPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>https://stage.telemetry.work</value>             </setting>             <setting name="login" serializeAs="String">                 <value>User</value>             </setting>             <setting name="password" serializeAs="String">                 <value>RtOaN7EP</value>             </setting>             <setting name="devices" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>71|Кофемашина71</string>                         <string>210|Кофемашина210</string>                         <string>2130|Кофемашина2130</string>                         <string>391|Кофемашина391</string>                         <string>395|Кофемашина395</string>                         <string>402|Кофемашина402</string>                         <string>1812|Кофемашина1812</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="deinks" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>343|101</string>                         <string>460|102</string>                         <string>409|103</string>                         <string>816|104</string>                         <string>592|105</string>                         <string>9543|106</string>                         <string>9542|107</string>                         <string>339|108</string>                         <string>422|109</string>                         <string>769|110</string>                         <string>271|111</string>                         <string>593|112</string>                         <string>743|113</string>                         <string>600|114</string>                         <string>273|115</string>                         <string>331|116</string>                         <string>9544|117</string>                         <string>862|118</string>                         <string>742|119</string>                         <string>747|120</string>                         <string>490|121</string>                         <string>421|122</string>                         <string>438|123</string>                         <string>10890|124</string>                         <string>10891|125</string>                         <string>10892|126</string>                         <string>10893|127</string>                         <string>10894|128</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="timeout" serializeAs="String">                 <value>00:05:00</value>             </setting>             <setting name="default_start_datetime" serializeAs="String">                 <value>05/15/2024 01:00:00</value>             </setting>             <setting name="table" serializeAs="String">                 <value>1</value>             </setting>             <setting name="pin" serializeAs="String">                 <value>1111</value>             </setting>             <setting name="order_type" serializeAs="String">                 <value>Обычный заказ</value>             </setting>         </Resto.Front.Api.FrankoPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.FrankoPlugin.Properties.Settings>             <setting name="last_update" serializeAs="String">                 <value />             </setting>         </Resto.Front.Api.FrankoPlugin.Properties.Settings>     </userSettings> </configuration> ``` |

\

Основные настройки:

Server – Должен быть указан https://stage.telemetry.work

Login – Логин пользователя в tewo

Password – Пароль пользователя в tewo

Devices – Указать id кофемашины и название (слева id, справа название)

Drinks – Артикулы напитков (слева артикулы из tewo, справа артикулы из iiko)

Timeout – Таймер опроса кофемашин на наличие новой продажи

Default\_start\_datetime – Дату можно поставить сегодняшнюю, время можно не трогать.

Table – номер стола на котором будут закрываться заказы

Pin – пин пользователя в iiko

Шаг 2. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\ Resto.Front.Api.FrankoPlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно

\

Шаг 3. Настройка типа оплаты в iikoOffice

* Запустить iikoFront.
* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип  выберите "Банковские карты"
* Каждую кофемашину нужно будет добавлять отдельно

![](_media/podklyuchenie-i-nastroyka-franke-2024-05-23.png)

\

Шаг 4. Добавление товара в iikoOffice\

* Запустить iikoFront.
* В iikoOffice перейдите в Товары и склад - Блюда - Добавить.
* В карточке блюда укажите:

1. Название товара.
2. Артикул товара.
3. Укажите Тип места приготовления
4. Установить галку «свободная цена»
5. Сохранить изменения

Все артикулы необходимо будет так же записать в конфигурационный файл

\

![](_media/podklyuchenie-i-nastroyka-franke-2024-05-23-1.png)

\

Шаг 5. Продажа

* Открыть кассовую смену
* Через несколько минут товары начнут попадать в iiko
* Если некоторые продажи не попали в iiko, зайдите в дополнения, «Tewo: Выгрузить все продажи с начала дня»

![](_media/podklyuchenie-i-nastroyka-franke-2024-05-23-2.png)\

