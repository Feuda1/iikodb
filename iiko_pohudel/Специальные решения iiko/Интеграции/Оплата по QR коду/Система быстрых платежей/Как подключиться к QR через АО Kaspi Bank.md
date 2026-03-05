---
title: Как подключиться к QR через АО Kaspi Bank
source: https://ru.iiko.help/articles/special-iiko/kak-podklyuchitsya-k-qr-cherez-ao-kaspi-bank
publication: Специальные решения iiko
---

# Как подключиться к QR через АО Kaspi Bank

Разработчик плагина: iiko

Шаг 1. Установка плагина
------------------------

Скачайте плагин по ссылке <https://rapid.iiko.ru/plugins/Smart%20KaspiQr/>

### Состав сборки

Resto.Front.Api.KaspiQRPlugin.dll – основной файл

Resto.Front.Api.KaspiQRPlugin.dll.config – конфигурационный файл

\

Для установки необходимо поместить все эти файлы в папку

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.KaspiQRPlugin 

Потом необходимо отредактировать конфигурационный файл. Ниже приведен **пример заполнения** конфигурационного файла.  

\

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ```   <applicationSettings>         <Resto.Front.Api.KaspiQRPlugin.Properties.Settings>    <setting name="qr_display_type" serializeAs="String">     <value>0</value>    </setting>    <setting name="qr_display_com" serializeAs="String">     <value />    </setting>    <setting name="customer_qr_url" serializeAs="String">     <value>http://localhost:9150</value>    </setting>    <setting name="print_on_receipt_printer" serializeAs="String">     <value>True</value>    </setting>    <setting name="print_on_precheque" serializeAs="String">     <value>True</value>    </setting>    <setting name="before_qr_size" serializeAs="String">     <value>f0</value>    </setting>    <setting name="before_qr_text" serializeAs="String">     <value>QR для оплаты счёта</value>    </setting>    <setting name="after_qr_text" serializeAs="String">     <value>KaspiQr</value>    </setting>    <setting name="after_qr_size" serializeAs="String">     <value>f0</value>    </setting>    <setting name="qrsize" serializeAs="String">     <value>small</value>    </setting>    <setting name="interval" serializeAs="String">     <value>00:00:05</value>    </setting>    <setting name="base_url" serializeAs="String">     <value>https://mtokentest.kaspi.kv:8823/r1/v02</value>    </setting>    <setting name="certificate_path" serializeAs="String">     <value>C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.KaspiQRPlugin\certfile.pfx</value>    </setting>    <setting name="certificate_password" serializeAs="String">     <value>asd296587</value>    </setting>    <setting name="api_key" serializeAs="String">     <value />    </setting>    <setting name="before_return_qr_text" serializeAs="String">     <value>QR для оформления возврата</value>    </setting>    <setting name="after_return_qr_text" serializeAs="String">     <value>KaspiQr</value>    </setting>    <setting name="check_ping" serializeAs="String">     <value>False</value>    </setting>    <setting name="customer_qr_type" serializeAs="String">     <value>SampleQR</value>    </setting>   </Resto.Front.Api.KaspiQRPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.KaspiQRPlugin.Properties.Settings>    <setting name="device_token" serializeAs="String">     <value />    </setting>    <setting name="trade_point_id" serializeAs="String">     <value />    </setting>    <setting name="device_id" serializeAs="String">     <value />    </setting>   </Resto.Front.Api.KaspiQRPlugin.Properties.Settings>     </userSettings> ``` |

### **Основные настройки:**

* **base\_url -** Адрес api сервера банка
* **interval -** Таймаут для проверки статуса заказов
* **certificate\_path -** Путь до сертификата. Пример: C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.KaspQRPlugin\certfile.pfx

### Дополнительные настройки (можно оставить по умолчанию)

* **before\_qr\_size**- размер текста перед QR, возможные значения f0,f1,f2
* **before\_qr\_text**- текст для отображения перед QR
* **after\_qr\_size**- размер текста после QR, возможные значения f0,f1,f2
* **after\_qr\_text**- текст для отображения после QR
* **qrsize**- размер вывода QR кода на чеке. Возможные значения small - маленький, large - большой, medium- средний.

### **Настройка отображения QR кода на предчеке**

Печатать QR на предчеке:

<setting name="print\_on\_precheque" serializeAs="String">

<value>True</value>

</setting>

Печатать QR на отдельный квиточек:

<setting name="print\_on\_receipt\_printer" serializeAs="String">

<value>True</value>

</setting>

### **Настройка отображения QR кода на CustomerScreenWeb и QR-дисплеях Telemetron, Mertech, R-Call**

****[[Настройка отображения QR-кода на экране покупателя и QR-дисплеях Telemetron, Mertech, R-Call]]****

Шаг 2. Запуск плагина
---------------------

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\Resto.Front.Api.KaspiQRPlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

### 

Шаг 3. Настройка типа оплаты в iikoOffice
-----------------------------------------

### 

* Запустить iikoFront.
* В iikoOffice перейдите в **Розничные продажи - Типы оплат - Добавить.**
* Введите наименование типа оплаты
* В поле **Тип**выберите "Внешний тип оплаты"
* В поле **Безналичный тип**выберите«KaspiSbp». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.

![](_media/kak-podklyuchitsya-k-sbp-cherez-ao-kaspi-bank-2025-06-30.png)

### 

Шаг 4. Настройка заведения в iikoFront
--------------------------------------

### 

* Запустите iikoFront
* В iikoFront перейдите в "дополнения"
* Выберите "KaspiQR: Номер заведения"
* Введите номер торговой точки и нажмите кнопку "ок"

![](_media/kak-podklyuchitsya-k-sbp-cherez-ao-kaspi-bank-2024-10-21.png)
\

Шаг 5. Как оплатить заказ
-------------------------

[[Как оплатить заказ]]

Добавление готового шаблона для экрана покупателя
-------------------------------------------------

Шаг 1: Настройка экрана покупателя

1. Откройте **iikoWeb** и перейдите на вкладку **“Экран покупателя”**.
2. В разделе **“Дисплей покупателя”** выберите **“Темы”**.
3. Выполните одно из следующих действий:

* Добавьте новую тему.
* Отредактируйте существующую тему.

     4. Внутри темы выполните следующее:

* Добавьте новый элемент:
* Нажмите **“Добавить элемент”** → выберите **“QR”** → выберите **“KASPI QR”**.
* После добавления элемента **KASPI QR** необходимо скрыть его, как показано на приведенном ниже скриншоте.
* Сохраните изменения.
  \

![](_media/kak-podklyuchitsya-k-sbp-cherez-ao-kaspi-bank-2024-11-25.png)

     5. Перейдите на вкладку **“Настройка касс”**, выберите созданную вами тему в разделе **“Темы”**.

     6. Сохраните изменения.

\

**Шаг 2: Настройка конфигурационного файла**

1. Откройте папку с плагином **KASPI** и отредактируйте конфигурационный файл.
2. В конфигурационном файле найдите параметр **“qr\_display\_type”** и задайте ему значение **“2”**.
3. Найдите параметр **“customer\_qr\_type”** и задайте ему значение **“KASPIQR”**.
4. Сохраните изменения.
5. Перезапустите **iikoFront** для применения настроек.
   \

