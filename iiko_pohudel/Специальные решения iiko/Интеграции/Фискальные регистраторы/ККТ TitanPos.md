---
title: ККТ TitanPos
source: https://ru.iiko.help/articles/special-iiko/kkt-titanpos
publication: Специальные решения iiko
---

# ККТ TitanPos

### Разработчик плагина: iiko

### **Для начала работы с ККТ TitanPos необходимо:**

* Подключить токен к ПК
* Установить утилиту TitanPosSDK\_2.3.0.exe
* Подключить принтер к ПК

### 

### Шаг 1. Установка плагина

### Состав сборки

Resto.Front.Api.TitanPosPlugin.dll – основной файл

Resto.Front.Api.TitanPosPlugin.dll.config – конфигурационный файл

Для установки необходимо поместить все эти файлы в папку

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.TitanPosPlugin 

\

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <section name="QuantityTypeCompatibility" type="System.Configuration.DictionarySectionHandler" />         <section name="CashRegisterDriverParameters" type="System.Configuration.DictionarySectionHandler" />         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.TitanPosPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.TitanPosPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>     </configSections>       <!--      Параметры и возможности ФР, может принимать значение true или false      IsCancellationSupported - Поддерживает ли ФР операцию Аннулирования      ZeroCashOnClose - Обнуляет ли ККМ сумму наличных в кассе при закрытии смены       -->       <CashRegisterDriverParameters>         <add key="IsCancellationSupported" value="false" />         <add key="ZeroCashOnClose" value="true" />       </CashRegisterDriverParameters>         <!-- Сравнение единиц измерений из iiko (Товары и склады/Единицы измерений (Краткое название) ) и itemQuantityType       для каждого языка могут быть свои ед. измерения       “itemQuantityType” - products measuring units (optional)     - 0 - pices     - 1 - kilograms     - 2 - liters     - 3 - meters     - 4 - square meters     - 5 - cube meters     -->       <QuantityTypeCompatibility>         <add key="шт" value="0" />         <add key="порц" value="0" />         <add key="кг" value="1" />         <add key="л" value="2" />       </QuantityTypeCompatibility>     <applicationSettings>         <Resto.Front.Api.TitanPosPlugin.Properties.Settings>             <setting name="rest" serializeAs="String">                 <value>False</value>             </setting>             <setting name="init_session_key" serializeAs="String">                 <value />             </setting>             <setting name="cash_service_article" serializeAs="String">                 <value>777</value>             </setting>             <setting name="cashier_role" serializeAs="String">                 <value>Кассир</value>             </setting>         </Resto.Front.Api.TitanPosPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.TitanPosPlugin.Properties.Settings>             <setting name="session" serializeAs="String">                 <value />             </setting>             <setting name="userId" serializeAs="String">                 <value>00000000-0000-0000-0000-000000000000</value>             </setting>         </Resto.Front.Api.TitanPosPlugin.Properties.Settings>     </userSettings> </configuration> ``` |

### Шаг 2. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу %appdata%\iiko\CashServer\Logs\plugin-Resto.Front.Api.TitanPosPlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

### Шаг 3. Настройка наличных денежных средств для выдачи держателям банковских платежных карточек.

* Запустить iikoFront.
* В iikoOffice перейдите в **Товары и склад****→ Номенклатура **→**Добавить.**
* В открытом окне нужно будет указать:
  + Название
  + Тип номенклатуры (услуга)
  + Укажите любой артикул
  + Цена в прайс лист, нужно поставить чек бокс "Свободная цена"
* Перейдите на вкладку "Дополнительная информация" укажите предмет расчета "услуга."
* Сохраняем настройки.
* Далее открываем конфигурационный файл находим параметр "cash\_service\_article" и указываем артикул услуги

![](_media/kkt-titanpos-2024-12-27-4.png)\

### Шаг 4. Настройка кассы в iikoOffice

* Запустить iikoFront.
* В iikoOffice перейдите в **Администрирование******→** Настройки оборудования **→** Добавить.**
* Выберите из списка сетевое имя компьютера **→** Выбор типа устройства (ККМ, принтер чеков) **→** TitanPos

![](_media/kkt-titanpos-2024-06-24.png)

* В настройках устройств укажите название фискального регистратора и версию ФФД.
* В дополнительных настройках укажите **TitanPos IP,****Серийный номер СКО, Пин-код**
* Сохраните настройки. После нажмите ПКМ на недавно созданный ККТ и запустите его (Если при запуске появляется ошибка, проверьте, установлена ли служба "TitanPosSvc")

\
![](_media/kkt-titanpos-2024-06-24-2.png)

* В iikoOffice перейдите в **Администрирование **→ Настройки торгового предприятия.****
* В основной группе выберете заранее созданный фискальный регистратор, так же укажите принтер квитанций.
* Сохраните настройки

![](_media/kkt-titanpos-2024-06-24-3.png)

\

### Печать информации о заказах в z - отчетах

Для включения счетчиков перейдите в iikoOffice:

* Администрирование → Настройки оборудования
* Выберите нужный ККТ
* В открывшем окне перейдите на вкладку "Дополнительные настройки"
* Установите чек бокс "печать информации о заказах в z - отчетах"

![](_media/kkt-titanpos-2024-12-27-5.png)\

