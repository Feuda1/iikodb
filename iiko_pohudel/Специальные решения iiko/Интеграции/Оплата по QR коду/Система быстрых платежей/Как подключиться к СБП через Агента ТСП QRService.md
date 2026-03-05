---
title: Как подключиться к СБП через Агента ТСП QRService
source: https://ru.iiko.help/articles/special-iiko/qr-service
publication: Специальные решения iiko
---

# Как подключиться к СБП через Агента ТСП QRService

Разработчик плагина: iiko

Как подключиться
----------------

Для приема СБП-платежей Вашей организацией зайдите на сайт [www.qrmanager.ru](https://www.qrmanager.ru/) и скачайте приложение QRManager:

> [!NOTE]
> При возникновении проблем по работе с приложением QRManager необходимо обращаться в поддержку приложения по телефону + 7 (495) 10 60 775 или на почтоый ящик post@qrm.ooo

\

1. Зайдите в приложение QRManager и зарегистрируйтесь как владелец компании

![](_media/qr-service-2023-02-15-3.png)

![](_media/qr-service-2023-02-15-6.png)

![](_media/qr-service-2023-02-15-7.png)\

![](_media/qr-service-2023-02-15-8.png)

![](_media/qr-service-2023-02-15-9.png)\

2. Добавьте точку продаж

![](_media/qr-service-2022-08-01-15.png)

![](_media/qr-service-2022-08-02.png)

![](_media/qr-service-2022-08-02-1.png)

![](_media/qr-service-2022-08-02-2.png)\

3. Зарегистрируйте в вашем банке нужное вам количество торговых точек в СБП и зарегистрируйте их в приложении QR-терминалы. В настройках QR-терминала укажите режим работы "REST API".

![](_media/qr-service-2022-08-02-3.png)

![](_media/qr-service-2022-08-02-4.png)

![](_media/qr-service-2022-08-02-5.png)

4. Откройте в приложении зарегистрированный QR-терминал и нажмите кнопку "Сгенерировать ключ API". API ключ отобразится в приложении. Обязательно сохраните сгенерированный API ключ, т.к. генерируется один раз и увидеть его повторно невозможно.

![](_media/qr-service-2022-08-02-6.png)

![](_media/qr-service-2022-08-02-7.png)

Настройка плагина
-----------------

### Шаг 1. Подготовка

* Необходимо получить у QR service следующие параметры:

* API ключ
* Скачайте плагин по ссылке [Resto.Front.Api.QrServicePlugin](https://rapid.iiko.ru/plugins/Smart%20QrService/)

\

### **Шаг 2. Установка плагина**

Состав плагина:

Resto.Front.Api.QrServicePlugin.dl – основной файл

Resto.Front.Api.QrServicePlugin.dll.config – конфигурационный файл

Остальное: дополнительные библиотеки, нужные для корректной работы плагина.

\

Для установки необходимо поместить все эти файлы в папку

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.QrServicePlugin

\

Отредактируйте конфигурационный файл. Ниже приведен **пример заполнения** конфигурационного файла.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ```     <applicationSettings>         <Resto.Front.Api.QrServicePlugin.Properties.Settings>             <setting name="qr_display_type" serializeAs="String">                 <value>0</value>             </setting>             <setting name="qr_display_com" serializeAs="String">                 <value />             </setting>             <setting name="customer_qr_type" serializeAs="String">                 <value>SampleQR</value>             </setting>             <setting name="customer_qr_url" serializeAs="String">                 <value>http://localhost:9150</value>             </setting>             <setting name="print_on_receipt_printer" serializeAs="String">                 <value>False</value>             </setting>             <setting name="print_on_precheque" serializeAs="String">                 <value>True</value>             </setting>             <setting name="before_qr_size" serializeAs="String">                 <value>f0</value>             </setting>             <setting name="before_qr_text" serializeAs="String">                 <value>QR для оплаты счёта</value>             </setting>             <setting name="after_qr_text" serializeAs="String">                 <value>QR Service</value>             </setting>             <setting name="after_qr_size" serializeAs="String">                 <value>f0</value>             </setting>             <setting name="qrsize" serializeAs="String">                 <value>small</value>             </setting>             <setting name="interval" serializeAs="String">                 <value>00:00:10</value>             </setting>             <setting name="api_key" serializeAs="String">                 <value>WEzHIYUJ.3aASEDcgUJgeXIaoR18kFaas0xqJu3cPuH</value>             </setting>             <setting name="server" serializeAs="String">                 <value>https://app.wapiserv.qrm.ooo/</value>             </setting>             <setting name="use_cash_links" serializeAs="String">                 <value>False</value>             </setting>         </Resto.Front.Api.QrServicePlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.QrServicePlugin.Properties.Settings>             <setting name="default_cash_link" serializeAs="String">                 <value>0</value>             </setting>         </Resto.Front.Api.QrServicePlugin.Properties.Settings>     </userSettings> ``` |

\

**Основные настройки:**

* **server**  - должен быть указан https://app.wapiserv.qrm.ooo/ (слеш в конце адреса обязателен)
* **api\_key** - значение, полученное в приложение QRManager

* **fastfood** — режим работы. Если включен (значение True), то фастфуд. Если нет (значение False), то ресторан
* **use\_cash\_links** - режим работы с QR ссылками. Если true, то используются ссылки, если false - печать QR\

**Дополнительные настройки (можно оставить по умолчанию или изменить на свой):**\

* **Interval** – таймаут для проверки статуса заказов

* **before\_qr\_text** - текст для отображения перед QR

* **after\_qr\_text** - текст для отображения после QR

* **qrsize** - размер вывода QR кода на чеке. Возможные значения small - маленький, large - большой, medium- средний.
* **default\_cash\_link** - номер ссылки по умолчанию. Используетс при **use\_cash\_links=true**в фастфуд режиме\

#### Настройка отображения QR кода на предчеке

> [!NOTE]
> Если используется принтер Atol, то обязательно обновите плагин Resto.Front.Api.AtolFiscalRegister.AtolPlugin до версии 7.9.1 и выше

Печатать QR на предчеке

<setting name="print\_on\_precheque" serializeAs="String">

<value>True</value>

</setting>

Печатать QR на отдельный квиточек

<setting name="print\_on\_receipt\_printer" serializeAs="String">

<value>True</value>

</setting>

\

#### 

**Настройка отображения QR кода на CustomerScreenWeb и QR-дисплеях Telemetron, Mertech, R-Call**

**[[Настройка отображения QR-кода на экране покупателя и QR-дисплеях Telemetron, Mertech, R-Call]]**

\

### **Шаг 3. Запуск плагина**

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\Resto.Front.Api.QrServicePlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

\

### **Шаг 4. Настройка типа оплаты в iikoOffice**

Розничные продажи - Типы оплат - Добавить. Настройте плагин, как показано на картинке

### **Шаг 5. Настройка работы с кассовыми ссылками**

Если планируется работа с подготовленными QR кодами, то включите режим работы с кассовыми ссылками:

1. В файле Resto.Front.Api.QrServicePlugin.dll.config в параметре **use\_cash\_links**установите значение True. Перезапустите iikoFront.

2. На главном экране iikoFront зайдите в **Дополнения - QrService: Ввести кассовые ссылки**

**![](_media/qr-service-2023-02-15-2.png)\**

3. Укажите сколько ссылок будете использовать и по очереди введите **cashQrld** ваших ссылок

4. Для автоматического указания номера ссылки, например в фастфуд, когда используется одна конкретная ссылка, выберите пункт **QrService: Кассовая ссылка по умолчанию** и укажите номер требуемой ссылки. В этом случае при формировании заказа запроса номера ссылки не будет. А оплата заказа будет выполняться по указанной вами ссылке по умолчанию.

    Для отключения ссылки по молчанию зайдите в пункт ****QrService: Кассовая ссылка по умолчанию**** и выберите **Сбросить**.\

**Как оплатить заказ.**
-----------------------

Где будет печататься QR-код, и как оплатить заказ, зависит от режима обслуживания в  заведении — ресторан или фастфуд.\

### Ресторан

Если вы обслуживаете гостей в режиме ресторана со столиками, то возможны 2 режима работы:\

**- Режим с печатью QR-кода**

В данном режиме QR-код для оплаты заказа печатается на пречеке.

Чтобы оплатить заказ:

1. Официант печатает пречек с QR-кодом и отдает его гостю.
2. Гость открывает банковское приложение и сканирует QR-код на пречеке.
3. Заказ  в iikoFront закрывается автоматически.

**- Режим работы с кассовыми ссылками**

В данном режиме вы используете подготовленные пронумерованные (1,2,3 и т.д.) кассовые ссылки в виде распечатанных QR-кодов. Перед печатью пречека будет запрошен номер кассовой ссылки, которую вы передедите клиенту для оплаты. На пречеке в данном случае будет указан номер введеной ссылки

![](_media/sbp-kak-oplatit-2022-08-15-4.png)\

Чтобы оплатить заказ:

1. Официант печатает пречек с вводом номера ссылки.
2. Отдает гостю пречек и готовый QR-код с соответствующим номером
3. Гость открывает банковское приложение и сканирует QR-код.
4. Заказ  в iikoFront закрывается автоматически.

Внимание! Печатать пречек в случае оплаты по СБП нужно только на главной кассе.

> [!NOTE]
> Возможна продажа и через быстрый чек, в этом случае порядок оплаты такой же как в режиме фастфуда, который описан ниже.

### Фастфуд

При обслуживании в режиме фастфуда возможны 2 варианта режима:

**- QR-код печатается на чеке после выбора типа оплаты.**

Чтобы оплатить заказ:

1. Кассир переходит на экран кассы и выбирает **Банковские карты** **→ СБП QRService.**
2. Указывает сумму оплаты и нажимает **Оплатить**и передает чек клиенту\
   В зависимости от настроек в интеграции возможно отображать QR на CustomerScreenWeb, QR дисплей Mertech, QR дисплей Telemetron.
3. Гость открывает банковское приложение и сканирует QR-код с чека.
4. После успешной оплаты заказ закрывается, и печатается фискальный чек.

**- Режим работы с кассовой ссылкой**

В данном режиме вы используете подготовленную кассовую ссылку в виде распечатанного QR-кода.

Чтобы оплатить заказ:

1. Кассир переходит на экран кассы и выбирает **Банковские карты** **→ **СБП QRService**.**
2. Указывает сумму оплаты и нажимает **Оплатить**.
3. Кассир показывает гостю QR-код для оплаты
4. Гость открывает банковское приложение и сканирует QR-код с чека.
5. После успешной оплаты заказ закрывается, и печатается фискальный чек.

\

