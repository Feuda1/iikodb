---
title: KaspiSmartPos
source: https://ru.iiko.help/articles/special-iiko/kaspismartpos
publication: Специальные решения iiko
---

# KaspiSmartPos

Разработчик плагина: iiko

Шаг 1. Установка и настройка плагина
------------------------------------

Состав плагина:

* *Resto.Front.Api.KaspiSmartPosPaymentPlugin.dll* – основной файл
* *Resto.Front.Api.KaspiSmartPosPaymentPlugin.config* – конфигурационный файл
* Остальное файлы - дополнительные библиотеки, нужные для корректной работы плагина.

* Создайте папку Resto.Front.Api.KaspiSmartPosPaymentPlugin в *C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\* и поместите туда все файлы плагина

После необходимо отредактировать конфигурационный файл. Ниже приведен **пример** **заполнения** конфигурационного файла.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8"?> <configuration>     <configSections>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">             <section name="Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>     </configSections>     <userSettings>         <Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>http://192.168.1.100:8080</value>             </setting>             <setting name="servers" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>Kaspi|http://192.168.1.100:8080</string>                     </ArrayOfString>                 </value>             </setting>         </Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings>     </userSettings>   <applicationSettings>     <Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings>       <setting name="use_multiple_terminals" serializeAs="String">         <value>False</value>       </setting>       <setting name="interval" serializeAs="String">         <value>00:00:01</value>       </setting>     </Resto.Front.Api.KaspiSmartPosPaymentPlugin.Properties.Settings>   </applicationSettings> </configuration> ``` |

Описание параметров конфигурационного файла:

* **server -**Адрес сервера для подключения.
* **use\_multiple\_terminals** - Флаг использования нескольких терминалов.
* **interval** - Интервал для выполнения операций

Шаг 2. Проверка запуска плагина
-------------------------------

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение
* Проверьте корректность запуска по лог-файлу
* %appdata%\iiko\CashServer\Logs\Resto.Front.Api.KaspiSmartPosPaymentPlugin.log

Пример успешного запуска плагина

![](_media/kaspismartpos-2025-05-28.png)

Шаг 3. Настройка типа оплаты в iikoOffice
-----------------------------------------

* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип  выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «KaspiSmartPos». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Является фискальным"

![](_media/kaspismartpos-2025-05-28-2.png)

Настройка терминала в iikoFront

1. **Добавление терминала в iikoFront:**

* Откройте **iikoFront,** перейдите во вкладку **«Дополнения»**
* Найдите «**KaspiSmartPos: Задать адрес терминала**» и нажмите на неё.
* В открывшемся окне введите **IP-адрес терминала** (пример, `[https://192.168.1.1:8080`](https://192.168.1.1`/)).
* Нажмите кнопку **«ОК».**

2. **Подключение нескольких терминалов к одному рабочему месту:**

* Вконфигурационном файле найдите параметр**"useMultipleTerminals"**и установите значение**"true".**
* В **iikoOffice** добавьте **новый тип оплаты** (аналогично шагу 3 основной инструкции).

    3. **Настройка нескольких терминалов в iikoFront:**

* ЗапуститеiikoFront, откройте вкладку **«Дополнения» → "**KaspiSmartPos: Задать адрес терминала"**.**
* ВведитеIP-адрес первого терминала, (пример, `[https://192.168.1.1:8080`](https://192.168.1.1`/)) нажмите **«ОК».**
* Затем введитеIP-адрес второго терминала(пример, `[https://192.168.1.2:8080`](https://192.168.1.1`/))и снова нажмите **«ОК».**\

\

\
 

