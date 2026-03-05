---
title: Настройка отображения QR-кода на экране покупателя и QR-дисплеях Telemetron, Mertech, R-Call
source: https://ru.iiko.help/articles/special-iiko/qr-display
publication: Специальные решения iiko
---

# Настройка отображения QR-кода на экране покупателя и QR-дисплеях Telemetron, Mertech, R-Call

Разработчик плагина: iiko

**Настройка отображения OR-кода на экране покупателя**
------------------------------------------------------

1. Авторизуйтесь в веб-офисе iiko и перейдите в раздел **Настройки и обслуживание системы****→ Экраны.** Подробно о настройке экрана покупателя см. в статье [[Подключение и настройка]].
2. Настройте шаблон QR-кода, как описано в инструкции [[Шаблоны QR-кодов]].
3. На устройстве с кассовым приложением iiko перейдите в папку в папке C:\Program Files\iiko\iikoRMS\Front.Net\Plugins и измените параметры в конфигурационном файле плагина, который используется для оплаты по QR-коду с именем вида Resto.Front.Api.[Name].config:

* **qr\_display\_type** — чтобы включить CustomerScreenWeb (экран покупателя), установите значение «2».
* **customer\_qr\_type** —введите значение в соответствии с типом системы оплаты:
  + SberPayQR — если для оплаты будет использоваться **Плати QR**.
  + TipsQR — если для оплаты будет использоваться **Tips QR**.
  + SampleQR — если для оплаты будет использоваться **QR**.

> [!WARNING]
> Элемент, соответствующий способу оплаты должен быть добавленв теме экрана покупателя.   Убедитесь, что значение, указанное в параметре**customer\_qr\_type,** соответствует типу системы оплаты. В противном случае отображение работать не будет*.*

* **customer\_qr\_url** — введите **«**http://localhost:9150».

**Пример параметров конфигурационного файла для работы через сервис  Плати QR:**

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <setting name="qr_display_type" serializeAs="String">   <value>2</value> </setting> <setting name="customer_qr_type" serializeAs="String">   <value>SberPayQR</value> </setting> <setting name="customer_qr_url" serializeAs="String">   <value>http://localhost:9150</value> </setting> ``` |

**Настройка отображения OR-кода на дисплее Telemetron**
-------------------------------------------------------

1. Подключите дисплей Telemetron к вашему POS-терминалу;

2. Установите драйвера для устройства Telemetron;

3. Измените параметры в конфигурационном файле Resto.Front.Api.[Name].config:\

* **qr\_display\_type** — чтобы включить Telemetron, установите значение «1».
* **qr\_display\_com** — укажите COM-порт, к которому подключен ваш дисплей Telemetron на устройстве с кассовым приложением iiko. Этот параметр определяется устройством при физическом подключении QR-дисплея.

**Пример:**\

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <setting name="qr_display_type" serializeAs="String">                   <value>1</value>             </setting>             <setting name="qr_display_com" serializeAs="String">                  <value>COM6</value>             </setting> ``` |

**Настройка отображения OR-кода на дисплее Mertech**
----------------------------------------------------

1. Подключите дисплей Mertech к вашему POS-терминалу;

2. Установите драйвера для вашего устройства Mertech;

3. Измените параметры в конфигурационном файле Resto.Front.Api.[Name].config:

* **qr\_display\_type** — чтобы включить Mertech, установите значение «3».
* **qr\_display\_com** — укажите COM-порт, к которому подключен ваш дисплей Mertech на устройстве с кассовым приложением iiko. Этот параметр определяется устройством при физическом подключении QR-дисплея.

**Пример:**

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <setting name="qr_display_type" serializeAs="String">                   <value>3</value>             </setting>             <setting name="qr_display_com" serializeAs="String">                  <value>COM6</value>             </setting> ``` |

**Настройка отображения OR-кода на дисплее R-Call**
---------------------------------------------------

1. Подключите дисплей R-Call к вашему POS-терминалу;

2. Установите драйвера для вашего устройства R-Call;

3. Измените параметры в конфигурационном файле Resto.Front.Api.[Name].config:

* **qr\_display\_type** — чтобы включить R-Call, установите значение «4».
* **qr\_display\_com** — укажите COM-порт, к которому подключен ваш дисплей R-Call на устройстве с кассовым приложением iiko. Этот параметр определяется устройством при физическом подключении QR-дисплея.

**Пример:**

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <setting name="qr_display_type" serializeAs="String">                   <value>4</value>             </setting>             <setting name="qr_display_com" serializeAs="String">                  <value>COM6</value>             </setting> ``` |

