---
title: PayMaster
source: https://ru.iiko.help/articles/special-iiko/paymaster
publication: Специальные решения iiko
---

# PayMaster

Разработчик плагина: iiko

Сценарий работы платежного сервиса PayMaster-iiko

Интеграция работает с версии iiko 4.3\
\

Оплата в ресторане с официантской системой обслуживания 

1. Покупатель (Гость ресторана) сообщает официанту или кассиру о желании оплатить заказ.
2. Официант или кассир распечатывает в iiko пречек с QR-кодом (счет на оплату), в котором зашифрованы все необходимые реквизиты для оплаты заказа через Систему Быстрых Платежей (СБП).

> [!NOTE]
> Для печати QR-кодов используются принтеры пречеков или кассовые принтеры  (фискальные регистраторы). Чтобы уточнить модельный ряд, обратитесь в техническую  поддержку iiko.

3. Покупатель использует функцию сканирования QR-кода в мобильном приложении своего банка или [СБПэй](https://sbp.nspk.ru/sbpay/).
4. Покупатель проверяет сумму платежа и нажимает на кнопку «оплатить». Готово – покупка оплачена!
5. В iiko приходит подтверждение об успешной оплате заказа. После этого заказ можно закрыть. Если для данного типа оплаты установлен признак фискальной операции, напечатается фискальный чек.

Оплата в ресторане быстрого обслуживания (фастфуд) 

1. Плательщик сообщает кассиру о желании оплатить заказ с помощью Система Быстрых Платежей (СБП)..
2. Кассир выводит специальный QR-код, в котором зашифрованы все необходимые реквизиты для оплаты заказа через Систему Быстрых Платежей (СБП) на отдельный дисплей клиента. Для этого нужно в окне «Касса» выбрать способ оплаты «СБП».
3. Покупатель использует функцию сканирования QR-кода в мобильном приложении своего банка или [СБПэй](https://sbp.nspk.ru/sbpay/).
4. Покупатель проверяет сумму платежа и нажимает на кнопку «оплатить». Готово – покупка оплачена!
5. В iiko приходит подтверждение об успешной оплате Плательщиком счета, выставленного рестораном.
6. Если оплата через Систему Быстрых Платежей (СБП) настроена в iiko как фискальная операция, по факту оплаты счета, автоматически напечатается фискальный чек.

Подготовка к подключению

1. На сервер системы iiko в данной точке продаж (ресторане) должна быть установлена действующая лицензия Connector iiko for WebMoney.
2. Необходимо скачать плагин и сопутствующие файлы с ftp:

   * Resto.Front.Api.WebMoneyPlugin.dll
   * Resto.Front.Api.WebMoneyPlugin.dll.config
   * Newtonsoft.Json.dll
   * Newtonsoft.Json.dll.xml
3. Перед установкой необходимо получить индивидуальные для каждой точки продаж настройки у представителя ООО «Пэймастер» (контактные данные ниже). По вашему запросу, вам будет выслано:

   * Настройки для файла Resto.Front.Api.WebMoneyPlugin.dll.config
4. Файл Resto.Front.Api.WebMoneyPlugin.dll.config должен быть отредактирован в соответствии с полученными от ООО «Пэймастер» настройками

**Пример** настроек файла Resto.Front.Api.WebMoneyPlugin.dll.config от ООО «Пэймастер»:

|  |
| --- |
| Copy Code  Code |
| <applicationSettings>  <Resto.Front.Api.WebMoneyPlugin.Properties.Settings>  <!—Не используется более в сервисе PayMaster-->  <setting name="agent\_id" serializeAs="String">  <value>1</value>  </setting>  <!—Код торговой точки в сервисе PayMaster (см. рис.1)-->  <setting name="pos\_id" serializeAs="String">  <value>1234567890</value>  </setting>  <!-- Не используется более в сервисе PayMaster -->  <setting name="wmid" serializeAs="String">  <value>100000000000</value>  </setting>  <!-- URL для отправки запросов в сервис PayMaster -->  <setting name="server" serializeAs="String">  <value>https://paymaster.ru/qpay/ApiService.svc</value>  </setting>  <setting name="qr\_was\_printed" serializeAs="String">  <value>QR код был напечатан в предыдущем пречеке. Заказ возможно частично оплачен и потребуется доплата другим типом оплаты.</value>  </setting>  <!—Секретный ключ торговой точки, задается в личном кабинете сервиса PayMaster (см. рис.1)-->  <setting name="SecretKey" serializeAs="String">  <value>xyZxyZxyZ</value>  </setting>  <!—Переключатель фастфуд режима-->  <setting name="IsFastfood" serializeAs="String">  <value>True</value>  </setting>  <!—Переключатель ???????-->  <setting name="PrintMultipleQR" serializeAs="String">  <value>False</value>  </setting>  <!—Вид оплаты по умолчанию - СБП-->  <setting name="PtypeDefault" serializeAs="String">  <value>sbp</value>  </setting>  <!—Список типов оплаты-->  <setting name="PTypes" serializeAs="Xml">  <value>  <ArrayOfString xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  xmlns:xsd="http://www.w3.org/2001/XMLSchema">  <string>sbp|Система быстрых платежей</string>  </ArrayOfString>  </value>  </setting> |

**Код торговой точки («pos\_id»)**и **Секретный ключ** торговой точки **(«SecretKey»)**  – изменяемые параметры, единые для одной точки продаж можно сгенерировать в личном кабинете <https://info.paymaster.ru/login/>

Пример:

![D:\data\#PayMaster.Retail\#Партнеры\iiko\Posid_iiko.png](_media/paymaster-2022-08-26.png)\

**Настройка отображения QR кода на предчеке**

Печатать QR на предчеке

<setting name="print\_on\_precheque" serializeAs="String">

<value>True</value>

</setting>

Печатать QR на отдельный квиточек

<setting name="print\_on\_receipt\_printer" serializeAs="String">

<value>False</value>

</setting>

Текст для отображения перед  QR

<setting name="text" serializeAs="String">

<value>Для оплаты отсканируйте QR-код камерой смартфона или в приложении вашего банка</value>

</setting>

**Настройка отображения QR кода на CustomerScreenWeb**

1. Настройте ваш шаблон, как описано в инструкции: [[Шаблоны QR-кодов]]. 

2. В конфигурации файле   установите параметры:

qr\_display\_type = 2 - включить CustomerScreenWeb

customer\_qr\_type = SampleQR

customer\_qr\_url=http://localhost:9150\

Вот так:

<setting name="qr\_display\_type" serializeAs="String">

<value>2</value>

</setting>

<setting name="customer\_qr\_type" serializeAs="String">

<value>SampleQR</value>

</setting>

<setting name="customer\_qr\_url" serializeAs="String">

<value>http://localhost:9150</value>

</setting>

**Настройка Telemetron**

1. Получите дисплей Telemetron к вашему POS терминалу;

2. Установите драйвера для вашего устройства Telemetron;

3. В конфигурации файле в параметрах

qr\_display\_type = 1 - включить Telemetron

qr\_display\_com = COM6 - Укажите COM порт к которому подключен ваш дисплей Telemetron

\

\

           <setting name="qr\_display\_type" serializeAs="String">

                <value>1</value>

            </setting>

            <setting name="qr\_display\_com" serializeAs="String">

               <value>COM6</value>

            </setting>

\

\

**Настройка QR дисплеев Mertech**

1. Получите дисплей Mertech к вашему POS терминалу;

2. Установите драйвера для вашего устройства Mertech;

3. В конфигурации файле в параметрах

qr\_display\_type = 3 - включить Mertech

qr\_display\_com = COM6 - Укажите COM порт к которому подключен ваш дисплей Mertech

\

\

           <setting name="qr\_display\_type" serializeAs="String">

                <value>3</value>

            </setting>

            <setting name="qr\_display\_com" serializeAs="String">

               <value>COM6</value>

            </setting>

\

**Настройка QR дисплеев R-Call**

1. Получите дисплей **R-Call**  к вашему POS-терминалу;

2. Установите драйвера для вашего устройства **R-Call** ;

3. В конфигурации файле в параметрах

qr\_display\_type = 4 — включить R-Call

qr\_display\_com = COM6 — Укажите COM порт к которому подключен ваш дисплей Mertech

\

\

           <setting name="qr\_display\_type" serializeAs="String">

                <value>4</value>

            </setting>

            <setting name="qr\_display\_com" serializeAs="String">

               <value>COM6</value>

            </setting>

Настройка подключения

1. Файл Resto.Front.Api.WebMoneyPlugin.dll и отредактированный файлыResto.Front.Api.WebMoneyPlugin.dll.config установите на тех кассах (POS-терминалах), с которых планируется проводить продажи с помощью ООО «Пэймастер» (т.е. печать пречеков с QR-кодами и вывод QR-кода на дисплей покупателя для оплаты через СБП).
2. Запустите iikoFront. После запуска фронта посмотрите лог-файл плагина. Он должен выглядеть следующим образом:

[2017-04-14 13:35:47,151]  INFO [ 1] - ================================================================================

[2017-04-14 13:35:47,159]  INFO [ 1] - Resto.Front.Api.Host ver. 5.1.1261.0

[2017-04-14 13:35:47,159]  INFO [ 1] - ================================================================================

[2017-04-14 13:35:47,160]  INFO [ 1] - Host process Resto.Front.Api.WebMoneyPlugin (3560) for \
 “Resto.Front.Api.WebMoneyPlugin.WebMoneyPlugin” class from “C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.WebMoneyPlugin\Resto.Front.Api.WebMoneyPlugin.dll” \
assembly is running in background mode.

[2017-04-14 13:35:47,162]  INFO [ 1] - Plugin assembly info:

  iiko

  Resto.Front.Api.WebMoneyPlugin v1.2.17048.885,  (Resto.Front.Api.WebMoneyPlugin.dll v1.2.17048.885, Resto.Front.Api.WebMoneyPlugin)

[2017-04-14 13:35:47,184]  INFO [ 1] - Created plugin domain “Resto.Front.Api.WebMoneyPlugin” using \
“C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.WebMoneyPlugin\Resto.Front.Api.WebMoneyPlugin.dll.config”

[2017-04-14 13:35:47,200]  INFO [ 1] - Registering ipc channel...

[2017-04-14 13:35:47,496]  INFO [ 1] - Plugin context initialized, creating plugin instance...

[2017-04-14 13:35:47,501]  INFO [ 1] - LuckyTicketPlugin Payment Type Initialization started.

[2017-04-14 13:35:47,537]  INFO [ 1] - Instance of “Resto.Front.Api.WebMoneyPlugin.WebMoneyPlugin” created

[2017-04-14 13:35:47,537]  INFO [ 1] - Initialized as V4 plugin.

Если плагин успешно запустился, переходите к следующему шагу.

3. Зайдите в iikoOffice и добавьте тип оплаты.

> [!WARNING]
> Будьте внимательны: название типа оплаты в карточке и в конфигурационном файле должны совпадать.

4. \

![D:\data\#Клиенты\ИП Андрусев Алексей Михайлович - Black Star Burgers\настройка iiko\20220819\Снимок экрана 2022-08-19 в 18.16.02.png](_media/paymaster-2022-08-29.png)

5. Укажите устройства, печатающие QR-коды СБП,  в качестве «Принтера квитанций».

\

---



