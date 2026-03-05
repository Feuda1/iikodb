---
title: Настройка сканера "Mertech"
source: https://ru.iiko.help/articles/special-iiko/nastroyka-skaner-mertech
publication: Специальные решения iiko
---

# Настройка сканера "Mertech"

#### Шаг 1. Установка плагина

Скачайте плагин по ссылке: [https://rapid.iiko.ru/plugins/Custom%20MertechVisionAi/Resto.Front.Api.MertechVisionAiPlugin.V8.0.1.22.zip](_media/Resto.Front.Api.MertechVisionAiPlugin.V8.0.1.22.zip)\

### Состав сборки

Resto.Front.Api.MertechVisionAiPlugin.dll - основной файл плагина

Resto.Front.Api.MertechVisionAiPlugin.dll.config - конфигурационный файл

\

Для установки необходимо поместить все эти файлы в папку

             C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ mva\_251203\_v4

После отредактировать конфигурационный файл. Ниже приведен пример заполненияконфигурационного файла. 

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8"?>  <configuration>     <configSections>         <sectionGroup name="applicationSettings"                 type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">             <section name="Resto.Front.Api.MertechVisionAiPlugin.Properties.Settings"             type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"             requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.MertechVisionAiPlugin.Properties.Settings>    <setting name="MinRatio" serializeAs="String">     <value>0.20</value>    </setting>    <setting name="ConnectionTimeoutSec" serializeAs="String">     <value>5</value>    </setting>    <setting name="LogLevel" serializeAs="String">     <value>Trace</value>    </setting>    <setting name="MertechUrl" serializeAs="String">     <value>http://172.22.0.6</value>    </setting>    <setting name="LearningOnce" serializeAs="String">     <value>True</value>    </setting>   </Resto.Front.Api.MertechVisionAiPlugin.Properties.Settings>     </applicationSettings> </configuration> ``` |

### **Основные настройки:**

* **MinRatio -**минимальный порог совпадения (0.50 = 50%). Если значение ниже — результат не принимается.
* **ConnectionTimeoutSec -** таймаут ожидания подключения (в секундах).
* **LogLevel -** уровень детализации логов (Trace — самый подробный).
* **MertechUrl -** адрес сервера Mertech.
* **LearningOnce -** выполнять обучение только один раз (True — включено).

#### Шаг 2. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\plugin-mva\_251203\_v4.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

#### Шаг 3. Режим обучения

1. Положите нужный товар перед сканером. В iikoFront в окне заказа нажмите кнопку "Распознать товар"

![](_media/nastroyka-skaner-mertech-2025-12-12.png)

     2. Далее откроется окно отсканированного товара. Нажмите кнопку "обучить"

![](_media/nastroyka-skaner-mertech-2025-12-12-1.png)

     3. После откроется еще одно окно с подтверждением, что необходима добавить в заказ нужный товар.

![](_media/nastroyka-skaner-mertech-2025-12-12-2.png)

     4. Выберете тот товар, который необходимо добавить в сканер. После выбора нажмите кнопку подтверждения.

![](_media/nastroyka-skaner-mertech-2025-12-12-3.png)

Для более точного распознавания необходимо отсканировать нужный товар несколько раз.

Шаг 4. Продажа.

1. Положите нужный товар перед сканером. В iikoFront, в окне заказа нажмите кнопку "Распознать товар"\

![](_media/nastroyka-skaner-mertech-2025-12-12-4.png)

    2. Далее откроется окно отсканированного товара. Выберите товар который появился в списке.

![](_media/nastroyka-skaner-mertech-2025-12-12-5.png)

    3. Переходим на экран оплаты и закрываем заказ.

