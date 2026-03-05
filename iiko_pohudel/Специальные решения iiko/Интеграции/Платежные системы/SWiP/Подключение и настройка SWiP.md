---
title: Подключение и настройка SWiP
source: https://ru.iiko.help/articles/special-iiko/podklyuchenie-i-nastroyka-swip
publication: Специальные решения iiko
---

# Подключение и настройка SWiP

Подключение и настройка SWiP
============================

**Шаг 1. Загрузка плагина SWiP**
--------------------------------

> [!NOTE]
> Перед выполнением загрузки плагина SWiP необходимо закрыть iikoFront.

Скачайте файлы плагина с ftp и скопируйте в рабочую директорию, отвечающую за функционирование плагина (обычно это «C:\Program Files\iiko\iikoRMS\[Front.Net](http://front.net/ "http://front.net/")\Plugins»).

![](blob:https://swipsw.atlassian.net/2c0b909b-727b-4237-a8ec-c4a067d9cf07#media-blob-url=true&id=4c398b28-fdda-44e7-8238-dfb7cd80251b&collection=contentId-3768502&contextId=3768502&height=320&width=863&alt=)

![](_media/image-20221124-153232.png)\

Пример распакованного плагина SWiP

**Шаг 2. Подготовка конфигурационного файла**
---------------------------------------------

Отредактируйте файл конфигурации [Resto.Front.Api.SwipPlugin.dll.config](/resources/Storage/special-iiko/Resto.Front.Api.SwipPlugin.dll.config). Параметры, который он содержит, описаны в таблице.

> [!NOTE]
> Актуальную версию шаблона конфигурационного файла предоставляет сервисное подразделение SWiP. Конфигурационный файл должен иметь свои уникальные настройки для каждой кассы.

Параметры, который он содержит, описаны в таблице:

[+]
Описание параметров конфигурационного файла

[-]
Описание параметров конфигурационного файла

| **Название** | **Тип** | **Значение по умолчанию** | **Описание** |
| --- | --- | --- | --- |
| ***Connection params*** | | | |
| `Host` | String | [https://capi1](https://capi1.smartwallet.ru/ "https://capi1.smartwallet.ru")[.](https://capi1.smartwallet.ru/ "https://capi1.smartwallet.ru")  [smartwallet.ru](https://capi1.smartwallet.ru/ "https://capi1.smartwallet.ru") | Сервер SWiP. |
| `Port` | Integer | 443 | Порт сервера. |
| `HeartBeat` | Integer | 60 |  |
| ***Authentication and authorization*** | | | |
| `AccessToken` | Guid |  | Уникальный токен мерчанта, единый для всех его точек.   |  |  | | --- | --- | | Warning | Токен предоставляет сервисное подразделение SWiP.  ВАЖНО: проверить его идентичность! | |
| `MerchantId` | String |  | Уникальный ID мерчанта.   |  |  | | --- | --- | | Warning | ID мерчанта предоставляет сервисное подразделение SWiP.  ВАЖНО: проверить его идентичность! | |
| `MerchantStore` | String |  | Наименование точки так, как оно заведено в SWiP.   |  |  | | --- | --- | | Information | Значение указывается без скобок и прочих символов, только буквы или цифры латиницей. |  |  |  | | --- | --- | | Warning | MerchantStore предоставляет сервисное подразделение SWiP.  ВАЖНО: проверить его идентичность! | |
| `MerchantCash` |  | 1 | Номер POS-терминала на конкретной точке.   |  |  | | --- | --- | | Information | Порядковый номер кассы: 1,2,3 и.т.д. | |
| ***Plugin configuration params*** | | |  |
| `QRCodePrefix` | String | [https://swip.one/?qr=](https://swip.one/?qr= "https://swip.one/?qr=") | Используется если QR код - это наклейка на кассе (IsCustomerIdentity=False, IsFastFood=True).  Если QR прикреплен сканером, то это значение игнорируется, если же он прикрепляется вручную, то QR будет составлен из этого префикса плюс введенного значения.  Например, вводим 1234 - QR получается в виде [https://swip.one/?qr=1234](https://swip.one/?qr=1234 "https://swip.one/?qr=1234") |
| `Timeout` | Integer | 90 | Время ожидания оплаты в секундах.   |  |  | | --- | --- | | Warning | Timeout предоставляет сервисное подразделение SWiP. | |
| `PrintPrecheck` | Boolean (True/False) | True | Следует ли печатать QR-код для оплаты по SWiP на пречеке. |
| `IsCustomerIdentity` | Boolean (True/False) | False | Определяет, кто сканирует QR-код:   * True - кассир сканирует QR с телефона покупателя; * False - покупатель сканирует QR на кассе или в пречеке.  |  |  | | --- | --- | | Warning | В режиме ресторана значение всегда должно быть False. | |
| `IsFastFood` | Boolean (True/False) | False | Должно совпадать с настройкой торгового предприятия в iikoOffice. |
| `SendAllPayments` | Boolean (True/False) | True | Если True, то на сервер SWiP отправляются все заказы, независимо от способа оплаты (наличные, банковские карты)   |  |  | | --- | --- | | Information | Этот параметр используется для сбора и отображения полноценной статистики в Личном кабинете SWiP | |
| ***Plugin configuration custom params*** | | |  |
| `PaymentType` | String | SWIP | Название платежной системы в iikoFront. |
| `DiscountName` | String | SWIP discount | Название платежной системы в iikoFront. В SWiP реализована система лояльности. Если была скидка, то часть чека будет показана, как оплачена SwipDiscount |
| `SwipPayText` | String | Для оплаты по SWiP просканируйте следующий QR код. Итоговая сумма отобразится в мобильном приложении | Текст на пречеке для оплаты по QR. |
| `SwipPaidText` | String | Заказ уже оплачен при помощи Swip | Текст сообщения при повторном вызове оплаты SWiP |
| `SwipPayShortCodeText` | String | Так же вы можете использовать короткий код: | Текст на пречеке для оплаты по короткому коду. |
| `UseIikoCardBonus` | Boolean (True/False) | False | Использование карты лояльности iiko. |
| `RegisterPaymentSystem` | Boolean (True/False) | True | Должна быть True.  Если False, то оплата SWiP не будет включена. Эта настройка нужна для случая, когда нужно отправлять все ордера (SendAllPayments=True), но не включать оплату SWiP |
|  |  |  |  |
| `QRCode` | String | sw,h,mtest,  h26,tsbb | Значение QR-кода при инициализации. |
| `qrSize` | String | tiny | Размер QR-кода |
| `qrCorrection` | 0 | Integer | Режим коррекции |

[+]
Пример файла конфигурации

[-]
Пример файла конфигурации

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8"?> <configuration>     <configSections>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">             <section name="Resto.Front.Api.SwipPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false"/>         </sectionGroup>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">             <section name="Resto.Front.Api.SwipPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false"/>         </sectionGroup>     </configSections>     <userSettings>         <Resto.Front.Api.SwipPlugin.Properties.Settings>             <!--             <setting name="QRCode" serializeAs="String">                 <value>sw,h,mtest,h26,tsbb</value>             </setting>             -->         </Resto.Front.Api.SwipPlugin.Properties.Settings>     </userSettings>     <applicationSettings>         <Resto.Front.Api.SwipPlugin.Properties.Settings>          <!-- Connection params -->             <setting name="Host" serializeAs="String">                 <value>capi1.smartwallet.ru</value>             </setting>             <setting name="Port" serializeAs="String">                 <value>443</value>             </setting>          <!-- Authentication and authorization -->             <setting name="AccessToken" serializeAs="String">                 <value>c6776780-1471-46f1-8be2-c534ff58b505</value>             </setting>             <setting name="MerchantId" serializeAs="String">                 <value>UQRG</value>             </setting>             <setting name="MerchantStore" serializeAs="String">                 <value>TestStoreId</value>             </setting>             <setting name="MerchantCash" serializeAs="String">                 <value>1</value>             </setting>          <!-- Plugin configuration params -->             <setting name="QRCodePrefix" serializeAs="String">                 <value>https://swip.one/?qr=</value>             </setting>             <setting name="Timeout" serializeAs="String">                 <value>90</value>             </setting>             <setting name="PrintPrecheck" serializeAs="String">                 <value>True</value>              </setting>             <setting name="IsCustomerIdentity" serializeAs="String">                 <value>False</value>             </setting>             <setting name="IsFastFood" serializeAs="String">                 <value>True</value>             </setting>             <setting name="UseIikoCardBonus" serializeAs="String">                 <value>False</value>             </setting>             <setting name="SendAllPayments" serializeAs="String">                 <value>True</value>             </setting>                      <!-- Plugin configuration custom params -->             <setting name="PaymentType" serializeAs="String">                 <value>SWIP</value>             </setting>             <setting name="DiscountName" serializeAs="String">                 <value>SWIP discount</value>             </setting>             <setting name="SwipPayText" serializeAs="String">                 <value>Для оплаты по SWiP просканируйте следующий QR код. Итоговая сумма отобразится в мобильном приложении</value>             </setting>             <setting name="SwipPayShortCodeText" serializeAs="String">                 <value>Так же вы можете использовать короткий код: </value>             </setting>             <setting name="SwipPaidText" serializeAs="String">                 <value>Заказ уже оплачен при помощи Swip</value>             </setting>             <setting name="RegisterPaymentSystem" serializeAs="String">                 <value>True</value>             </setting>             <setting name="qrSize" serializeAs="String">                 <value>tiny</value>             </setting>             <setting name="qrCorrection" serializeAs="String">                 <value>0</value>            </setting>             <setting name="HeartBeat" serializeAs="String">                 <value>60</value>             </setting>         </Resto.Front.Api.SwipPlugin.Properties.Settings>     </applicationSettings>     <startup>         <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5.2"/>     </startup> </configuration> ``` |

**Шаг 3. Проверка запуска плагина в iikoFront**
-----------------------------------------------

Запустите iikoFront и посмотрите в лог-файл плагина: «*C:\Users\cash\AppData\Roaming\iiko\CashServer\Logs\plugin-Resto.Front.Api.SwipPlugin.log*».

Лог-файл должен выглядеть следующим образом:

* версия плагина последняя актуальная (если нет иного требования под определенного мерчанта), пример обозначения версии: `Resto.Front.Api.SwipPlugin.dll v1.0.16.10373`;

* плагин должен быть запущен корректно, пример: `Initialized as V6 plugin`;
* Должна присутствовать запись о синхронизации QR-кода, пример:

  + `[2022-11-23 12:26:36,208] INFO [ 1] - Response: {"value":"https://swip.one/?qr=4153"}`
  + `[2022-11-23 12:26:36,285] INFO [ 1] - Writing setting to file: C:\Users\swipuser\AppData\Roaming\iiko\CashServer\PluginConfigs\Resto.Front.Api.SwipPlugin\Resto.Front.Api.SwipPlugin.dll.config`
  + `[2022-11-23 12:26:36,401] INFO [ 1] - Получили QR код: https://swip.one/?qr=4153`

* должны присутствовать хартбиты, пример:

  + `[2022-11-23 12:27:33,645] INFO [12] - hearbeat`
  + `[2022-11-23 12:27:34,019] INFO [12] - Response:`

![](blob:https://swipsw.atlassian.net/c7ce817d-cf2a-4842-951e-aefbba22f89b#media-blob-url=true&id=bf7cf534-11ed-4067-9377-c11bd9279c15&collection=contentId-3768502&contextId=3768502&height=488&width=1607&alt=)

![](_media/image-20221123-093502.png)\

> [!WARNING]
> ВАЖНО! Если плагин успешно запустился, то переходим к следующему шагу.

**Шаг 4. Настройка iikoOffice**
-------------------------------

### 1. Создание типа оплаты SWIP

Зайдите в раздел **Розничные продажи → Типы оплат** и нажмите **Добавить**.

![](_media/добавить тип оплаты.png)\

![](blob:https://swipsw.atlassian.net/92dd864f-9047-41ee-9921-1b8b38d7809b#media-blob-url=true&id=4f0b21bd-8b32-474a-87d8-010fdbfa032e&collection=contentId-3768502&contextId=3768502&height=718&width=1012&alt=)

В открывшемся окне введите поля **Наименование** и **Название в чеке**, выберите из выпадающего списка Внешний тип оплаты, отметьте необходимые чек-боксы и нажмите Сохранить.\

> [!WARNING]
> **Важно!** Наименование типа оплаты и наименование в конфигурационном файле совпадали. Правильное значение **SWIP** (смотреть раздел — **создание конфигурационного файла, параметр PaymentType**).

![](blob:https://swipsw.atlassian.net/84217673-6594-4a08-856f-1a0025b95c04#media-blob-url=true&id=7aa6b124-72de-4c14-a18c-06ce43d9e951&collection=contentId-3768502&contextId=3768502&height=604&width=840&alt=) Если тип оплаты SWIP был установлен ранее, необходимо убедиться, что в iikoOffice стоят правильные настройки для него. Для этого зайдите в **Розничные продажи → Типы оплат** и выберите тип оплаты SWiP. Проверьте, чтобы наименования на вкладке Тип оплаты и в конфигурационном файле совпадали.2. Создание дисконтной системы SWIP

> [!WARNING]
> **Важно!** Если у мерчанта используется печать квитанций с номерами заказов или альтернативный функционал, требующий печати дополнительной информации на квитанциях, обязательно должна стоять галочка напротив настройки **Печатать товарный чек.**

### 

Если тип оплаты SWIP был установлен ранее, необходимо убедиться, что в iikoOffice стоят правильные настройки для него. Для этого зайдите в **Розничные продажи → Типы оплат** и выберите тип оплаты SWiP. Проверьте, чтобы наименования на вкладке Тип оплаты и в конфигурационном файле совпадали.

### 2. Создание дисконтной системы SWIP

> [!NOTE]
> Настройка механик лояльности согласуется с мерчантом.

### 

#### 2.1. Создание скидки

Для создания скидки зайдите в раздел **Дисконтная система → Скидки и надбавки и** нажмите **Добавить.**

**![](_media/добавить скидки и надбавки.png)\**

![](blob:https://swipsw.atlassian.net/07e953af-6293-45b3-95dc-e6ef0accb9ad#media-blob-url=true&id=1b9d192a-75f4-4fb7-8e48-578c469453ac&collection=contentId-3768502&contextId=3768502&height=735&width=1002&alt=)

#### **2.2.** Основные параметры скидки

В открывшемся окне введите **Название** и **Название****в пречеке** SWIP loyalty, выберите тип Скидки и надбавки и нажмите **Далее**.

![](_media/добавление скидки.png)\

![](blob:https://swipsw.atlassian.net/c9e27d8e-6e21-41a9-b78b-88e4b97752d4#media-blob-url=true&id=39674d12-9ba2-47c3-b713-d2fc77df7c18&collection=contentId-3768502&contextId=3768502&height=672&width=430&alt=)

#### **2.3.** Настройки скидки

Укажите настройки скидки и нажмите **Далее**.

> [!NOTE]
> Проверьте, что дисконтная система SWiP будет включена для всех необходимых точек.

![](blob:https://swipsw.atlassian.net/5ad5e689-8c05-442e-81fa-1524ba302699#media-blob-url=true&id=f3c19694-1475-4ab0-9942-60d6e26066c6&collection=contentId-3768502&contextId=3768502&height=697&width=440&alt=)

![](_media/добавление скидки 2.png)

#### **2.4.** Размер и тип скидки

Укажите размер и тип скидки и нажмите **Далее.** В поле **Процент** указывается максимально допустимый порог скидки.

![](blob:https://swipsw.atlassian.net/0eb6f5a6-e521-4981-92e4-75f023bc8e4b#media-blob-url=true&id=103f9e9a-d124-48e9-9207-778e18412994&collection=contentId-3768502&contextId=3768502&height=692&width=440&alt=)

![](_media/добавление скидки 3.png)

#### **2.5.** Статус скидки

Нажмите чек-бокс **Активировать скидку**, а потом кнопку **ОК**.

![](blob:https://swipsw.atlassian.net/aed83612-cd54-45e0-ac0c-d085ad8fd5d4#media-blob-url=true&id=2a5b8f10-f548-4d2c-9c71-8e4222246940&collection=contentId-3768502&contextId=3768502&height=690&width=440&alt=)

![](_media/добавление скидки 4.png)

### 3. Создание типа оплаты SWIP discount (применение скидок) и настройка параметров, необходимых для использования системы скидок

Зайдите в раздел **Розничные продажи → Типы оплат** и нажмите **Добавить**.

![](_media/добавить тип оплаты (1).png)\

![](blob:https://swipsw.atlassian.net/92dd864f-9047-41ee-9921-1b8b38d7809b#media-blob-url=true&id=4f0b21bd-8b32-474a-87d8-010fdbfa032e&collection=contentId-3768502&contextId=3768502&height=718&width=1012&alt=)

В открывшемся окне введите поля **Наименование** и **Название в чеке**, выберите из выпадающего списка **Внешний тип оплаты**, отметьте необходимые чек-боксы и нажмите **Сохранить**.

> [!WARNING]
> **Важно****!** Наименование типа оплаты и наименование в конфигурационном файле совпадали. Правильное значение **SWIP discount** (смотреть раздел — **создание конфигурационного файла, параметр DiscountName**).

\
![](blob:https://swipsw.atlassian.net/dc89d086-84bc-48a3-ba12-c2981881818f#media-blob-url=true&id=d00cfe9d-95e0-4501-afad-a2283611f485&collection=contentId-3768502&contextId=3768502&height=636&width=961&alt=)

> [!WARNING]
> **Важно!** Если у мерчанта используется печать квитанций с номерами заказов или альтернативный функционал, требующий печати дополнительной информации на квитанциях, обязательно должна стоять галочка напротив настройки **Печатать товарный чек.**

\

> [!WARNING]
> **Важно!** В параметре **Скидка** необходимо указать текущую настройку **SWIP loyalty** в системе, которая была выполнена в разделе **Создание дисконтной системы SWiP** на шаге 2.2.

![](_media/тип оплаты SWip discount.png)\

Если тип оплаты SWIP discount был установлен ранее, необходимо убедиться, что в iikoOffice стоят правильные настройки для него. Для этого зайдите в **Розничные продажи → Типы оплат** и выберите тип оплаты SWiP discount. Проверьте, чтобы наименования на вкладке Тип оплаты и в конфигурационном файле совпадали.

### 4. Проверка типа оплаты в настройках торгового предприятия

Проверьте, что тип оплаты SWIP и SWIP discount включены в настройках торгового предприятия. Для этого зайдите в раздел **Администрирование → Настройки торгового предприятия → Основная группа → Настройка типов оплаты**. Напротив SWIP и SWIP discount должны стоять галочки. ![](_media/настройки торгового предприятия.png)

### 5. Настройка типа оплаты SWiP на устройствах для печати чеков

> [!WARNING]
> **ВАЖНО!** Наименование типа оплаты будет печататься на чеке и проходить через ФНС, перед любыми изменениями необходимо согласовать эту настройку с ответственным сотрудником со стороны мерчанта.

На точке может использоваться следующее оборудование, установленное и работающее с POS-терминалом IIKO (IIKO Front):

* Оборудование, использующее фискальный накопитель (ФН)

  + Контрольно-кассовая техника (ККТ);
  + Программно-технический комплексс (ПТК);
  + Фискальный регистратор (ФР)
* Оборудование, не использующее ФН

  + Принтер печати чеков и аналогичные устройства

#### **5.1.** Настройка типов оплат и регистров

Для настройки типа оплаты SWiP в перечисленных выше типах устройств зайдите в IIKO Office в раздел **Администрирование → Настройка оборудования → Выберите нужное устройство печати чеков (см.выше типы устройств), относящееся к той кассе, на которой производится настройка → Настройка устройств → Типы оплат и регистры**. В открывшейся таблице проверьте значение и наименование регистра для типа оплаты SWIP на соответствие типу оплаты по банковской карте в системе мерчанта (это значение необходимо согласовать с IT-службой мерчанта).

> [!WARNING]
> Необходимо учитывать, что от точки к точке, наименование типов оплаты и назначенные им регистры в устройствах для печати чеков могут отличаться, нужно всегда выставлять регистр, который соответствует оплате по банковской карте в системе мерчанта.

#### **5.2.** Сохранение изменений

Сохраните изменения и синхронизируйте с iikoFront.

**\**

### 6. Настройка двух юр лиц на одной кассе

Для работы с двумя ЮР лицами на одном рабочем месте нужно произвести настройку в iikoOffice и конфигурационном файле.

**Настройка в iikoOffice:**

Для настройки двух кассовых аппарата на одном рабочем месте воспользуйтесь следующей инструкцией:

[[Два фискальных регистратора на одной кассе]]

**Настройка плагина:**

1. Установить последнюю версию плагина <https://rapid.iiko.ru/plugins/Smart%20SWIP/>\
2. Откройте Resto.Front.Api.SwipPlugin.dll.config и отредактируйте его:
   1. В строке "use\_multimerchants" Если "True" то плагин будет работать с двумя юр лицами на одном рабочем месте
   2. Заполните "access\_tokens" "merchant\_ids" "merchant\_stores" и "merchant\_cashes" как показано на картинке ниже (Слева название точки продаж из iikoOffice, справа значения из личного кабинета SWIP)
3. Сохраните изменения и перезапустите iikoFront

![](_media/podklyuchenie-i-nastroyka-swip-2024-06-10-1.png)

![](_media/podklyuchenie-i-nastroyka-swip-2024-06-04.png) 

### **Оплата блюд с разными типами мест приготовлений**

### Ресторан

### Оплата блюд с разными типами мест приготовлений на разных столах:

* Официант выбирает любой свободный стол и указывает количество гостей
* На первый стол официант добавляет кухонные заказы и печатает пречек

 Если на стол нужно добавить алкоголь:

* Официант добавляет еще один стол и выбирает тот стол на который нужно добавить алкоголь
* Добавляет в новый заказ алкоголь, после этого официант печатает пречек
* Если в заказ нужно будет дополнить алкоголь или любое другое блюдо, официанту необходимо отменить пречек

Как отменить пречек:

* Официант выбирает стол на который нужно добавить блюда или алкоголь
* Далее нужно нажать на кнопку "**заказ**"
* Найти в открытом заказе кнопку "**отмена пречека**"
* Добавить в заказ новые блюда и распечатать пречек

как оплатить заказ

* Официант передает клиенту два пречека по каждому заказу
* Гость оплачивает каждый QR отдельно
* Если заказ оплатили через мобильное приложение, то после успешной оплаты стол закроется автоматически

### 

### Как настроить отчеты по СБП и привязанным картам

Для того чтобы видеть в отчетах, сколько было оплат по привязанной карте и сколько было по СБП, нужно добавить новый тип оплат.

* Запустить iikoFront.
* В iikoOffice перейдите в **Розничные продажи - Типы оплат - Добавить.**
* Введите наименование типа оплаты
* В поле **Тип**выберите "Внешний тип оплаты"
* В поле **Безналичный тип**выберите«SwipSBP»

![](_media/podklyuchenie-i-nastroyka-swip-2024-06-07-1.png)

> [!NOTE]
> Примечание: Кассиру не обязательно пользоваться новым типом оплат SwipSPB

\

**Настройка печати фискального чека перед оплатой**

1. Откройте **iikoOffice**
2. Перейдите в раздел **«Администрирование»**
3. Выберите **«Настройки торгового предприятия».**
4. В подгруппах **«Бар, зал, кухня»** найдите параметр: - **«Раздельная печать фискального чека перед оплатой».**

![](_media/podklyuchenie-i-nastroyka-swip-2025-06-25.png)

     5. **Установите галочку** в соответствующем поле.

     6. **Сохраните изменения** (кнопка «Сохранить» внизу окна).

