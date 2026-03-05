---
title: EQWA & NADEKS (TACTILION)
source: https://ru.iiko.help/articles/special-iiko/eqwa
publication: Специальные решения iiko
---

# EQWA & NADEKS (TACTILION)

Разработчик плагина: iiko

Пин-пад TACTILION:

1. Пин-пад TACTILION полностью готов к работе. Подключите черный и красный USB-разъемы пин-пада к кассе.
2. Дождитесь сообщения на экране пин-пада «Соединение USB» или вывода заставки с логотипом Банка.
3. Уточните номер СОМ порта назначенный пин-паду и выполните настройку IIKO офиса согласно пунктам инструкции ниже.

### Шаг 1. Установка плагина

Скачайте файлы плагина с ftp <https://rapid.iiko.ru/plugins/Smart%20EqwaPayment/> и скопируйте в рабочую директорию, отвечающую за функционирование плагина (обычно это «C:\ProgramFiles\iiko\iikoRMS\Front.Net\Plugins»).

![](_media/eqwa-2024-10-21.png)

### Шаг 2. Подготовка конфигурационного файла

Отредактируйте файл конфигурации Resto.Front.Api.EqwaPaymentPlugin.dll.config. Ниже приведен **пример** **заполнения** конфигурационного файла.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>             <setting name="currency" serializeAs="String">                 <value>643</value>             </setting>             <setting name="token" serializeAs="String">                 <value>1733557850</value>             </setting>             <setting name="merchant" serializeAs="String">                 <value>000000041</value>             </setting>             <setting name="type" serializeAs="String">                 <value>COM</value>             </setting>         </Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>             <setting name="url" serializeAs="String">                 <value>COM10</value>             </setting>         </Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>     </userSettings> </configuration> ``` |

\

**Основные настройки:**

* **Token** – ключ авторизации
* **Merchant** - Уникальный ID мерчанта
* **Type**– Укажите тип подключения: COM или TCP
* **Url** - укажите номер COM-порта или URL-адрес

### Подключение терминала по IP

Терминал может работать как по USB так и по IP. Если вы хотите, чтобы терминал работал по USB, в конфигурационном файле будет достаточно указать номер порта. Ниже будет показан пример, как подключить терминал по IP.

* Откройте конфигурационный файл
* В строке с параметром type замените значение "COM" на "TCP"
* В строке с номером порта ("COM10") укажите URL-адрес в формате: https://192.168.1.90:57771
* Сохраните изменения и перезагрузите iikoFront

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>             <setting name="currency" serializeAs="String">                 <value>643</value>             </setting>             <setting name="token" serializeAs="String">                 <value>1733557850</value>             </setting>             <setting name="merchant" serializeAs="String">                 <value>000000041</value>             </setting>             <setting name="type" serializeAs="String">                 <value>TCP</value>             </setting>         </Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>             <setting name="url" serializeAs="String">                 <value>https://192.168.1.90:57771</value>             </setting>         </Resto.Front.Api.EqwaPaymentPlugin.Properties.Settings>     </userSettings> </configuration> ``` |

\

### Шаг 3. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение. Проверьте корректность запуска по лог-файлу %appdata%\iiko\CashServer\Logs\Resto.Front.Api.EqwaPaymentPlugin.log Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.
\

### Шаг 4. Настройка типа оплаты в iikoOffice

* Запустить iikoFront.
* В iikoOffice перейдите в **Розничные продажи - Типы оплат - Добавить.**
* Введите наименование типа оплаты (Название будет отображаться в iikoFront)
* В поле Тип выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «EQWA». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл

![](_media/eqwa-2024-10-21-3.png)
\

\

### Ошибки в логе плагина после запуска iikoFront

Если после запуска плагина в логе появляется ошибка
\

> [!WARNING]
> ERROR [ 1] - Couldn't create plugin instance, constructor thrown an exception:  System.Reflection.TargetInvocationException: Адресат вызова создал исключение. ---> System.DllNotFoundException: Не удается загрузить DLL "library\asapecr.dll": Не найден указанный модуль. (Исключение из HRESULT: 0x8007007E)

Выполните следующие шаги:

1. Перейдите по [ссылке для скачивания.](https://fs.nadeks.ru/index.php/s/g6oo2fygNM2icoL)
2. Скачайте установочный файл "**2012 (VC++ 11.0) с обновлением 4**" и запустите "**vcredist\_x86.exe**" на кассе.
3. Установите Visual Studio, следуя инструкциям мастера установки.

Установка Visual Studio поможет устранить проблемы с отсутствующими библиотеками или зависимостями, которые могут вызывать ошибку в плагине. После установки перезапустите компьютер и проверьте, исчезла ли ошибка.
\

