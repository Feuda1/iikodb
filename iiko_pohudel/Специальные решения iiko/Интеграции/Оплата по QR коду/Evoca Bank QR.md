---
title: Evoca Bank QR
source: https://ru.iiko.help/articles/special-iiko/evoca-bank-qr
publication: Специальные решения iiko
---

# Evoca Bank QR

Разработчик плагина: iiko

Настройка плагина
-----------------

1. Завершите работу кассового приложения.
2. Cкачайте плагин по [ссылке](https://rapid.iiko.ru/plugins/Smart%20Evoca/) .
3. Распакуйте архив и скопируйте файлы плагина в каталог C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.EvocaPlugin
4. После необходимо отредактировать конфигурационный файл Resto.Front.Api.EvocaPlugin.dll.config  \

Пример заполонены

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>         <Resto.Front.Api.EvocaPlugin.Properties.Settings>             <setting name="merchantCode" serializeAs="String">                 <value>30092</value>             </setting>             <setting name="tipsEnabled" serializeAs="String">                 <value>False</value>             </setting>             <setting name="server" serializeAs="String">                 <value>https://testapi.evoca.am:3970</value>             </setting>             <setting name="serviceAuthToken" serializeAs="String">                 <value>aeeb7801-6c0e-4d4a-a2f3-ffab13eb83b1</value>             </setting>             <setting name="interval" serializeAs="String">                 <value>00:00:30</value>             </setting>             <setting name="qr_display_type" serializeAs="String">                 <value>2</value>             </setting>             <setting name="qr_display_com" serializeAs="String">                 <value />             </setting>             <setting name="customer_qr_type" serializeAs="String">                 <value>SampleQR</value>             </setting>             <setting name="customer_qr_url" serializeAs="String">                 <value>http://localhost:9150</value>             </setting>             <setting name="before_qr_size" serializeAs="String">                 <value>f0</value>             </setting>             <setting name="before_qr_text" serializeAs="String">                 <value>QR для оплаты счёта</value>             </setting>             <setting name="after_qr_text" serializeAs="String">                 <value>EVOCA</value>             </setting>             <setting name="after_qr_size" serializeAs="String">                 <value>f0</value>             </setting>             <setting name="hideAdvertise" serializeAs="String">                 <value>False</value>             </setting>             <setting name="print_on_precheque" serializeAs="String">                 <value>True</value>             </setting>             <setting name="print_on_receipt_printer" serializeAs="String">                 <value>False</value>             </setting>             <setting name="qrsize" serializeAs="String">                 <value>small</value>             </setting>             <setting name="qrFormat" serializeAs="String">                 <value>i1k0_{merchantCode};{amount};{checkID};{tip_available};{timestamp}</value>             </setting>             <setting name="allowReturnPayments" serializeAs="String">                 <value>False</value>             </setting>         </Resto.Front.Api.EvocaPlugin.Properties.Settings>     </applicationSettings> ``` |

### **Описание параметров конфигурационного файла:**

* **merchantCode** – Код заведения на стороне банка;
* **tipsEnabled** - работа с чаевыми всегда False;
* **server** – Адрес сервера для подключения запросить на стороне банка;
* **serviceAuthToken** - Токен для авторизации;
* **interval** – Частота запросов;
* **qr\_display\_type** — чтобы включить использование QR на экране покупателя, установите значение 2;
* **qr\_display\_com** — укажите COM-порт, к которому подключен ваш дисплей Telemetron на устройстве с кассовым приложением iiko. Этот параметр определяется устройством при физическом подключении QR-дисплея.;
* **customer\_qr\_type** - SampleQR, если для показа будет использоваться DigitalSignageдля показа QR;
* **customer\_qr\_url** — Адрес терминала с плагином DigitalSignage, по умолчанию http://localhost:9150;
* **before\_qr\_size** — размер текста перед QR, возможные значения f0,f1,f2;
* **before\_qr\_text** — Текст для отображения перед QR;
* **after\_qr\_text**  - текст для отображения после QR;
* **after\_qr\_size** - Размер текста для отображения после QR;
* **hideAdvertise** - параметр используется при выводе QR на экран покупателя, если true, то при выводе QR рекламный блок на данном экране будет выключаться;
* **print\_on\_precheque** - Печать QR-кода на пречеке;
* **print\_on\_receipt\_printer** - Печать QR-кода на отдельной квитанции;
* **qrsize** - размер вывода QR кода на чеке. Возможные значения small - маленький, large - большой, medium- средний;
* **qrFormat** - формат QR;
* **allowReturnPayments** - Возврат платежей, не реализован всегда False;

Запуск подключения и окончание настроек
---------------------------------------

1. Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен.
2. В офисном приложении iikoOffice создайте специальный тип оплаты по QR-коду:![](_media/evoca-bank-qr-2026-01-22.png)\
   \
   1. Перейдите в раздел  **Розничные продажи → Типы оплат** и нажмите кнопку  **Добавить.**
   2. Введите название типа оплаты, например « **Evoca Bank QR** ».
   3. В поле  **Тип** установите значение  **Внешний тип оплаты** .
   4. В поле  **Безналичный тип** выберите **Evoca** .
   5. Активируйте **Является Фискальным** .

Запуск подключения и окончание настроек

