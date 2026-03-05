---
title: Global Pay
source: https://ru.iiko.help/articles/special-iiko/global-pay
publication: Специальные решения iiko
---

# Global Pay

Разработчик плагина: iiko

\
Для Великобритании и Европы плагины различаются.

Великобритания
--------------

### Необходимые файлы

Интеграция состоит из двух частей: плагина и отдельной библиотеки для работы с банковским терминалом.

Плагин включает файлы:

`com.ingenico.cli.comconcert.dll`

`ComConcert.dll`

`Newtonsoft.Json.dll`

`Newtonsoft.Json.xml`

`Resto.Front.Api.GlobalPayPlugin.dll`

`Resto.Front.Api.GlobalPayPlugin.pdb`

`Resto.Front.Api.GlobalPayPlugin.dll.config`

`System.Data.SqlServerCe.dll`

`System.Reactive.Core.dll`

`System.Reactive.Core.xml`

`System.Reactive.Interfaces.dll`

`System.Reactive.Interfaces.xml`

`System.Reactive.Linq.dll`

`System.Reactive.Linq.xml`

### Установка плагина

Для установки плагина:

1. Создайте папку Resto.Front.Api.GlobalPayPlugin в каталоге C:\Program Files\iiko\iikoRMS\Front.Net\Plugins и поместите туда все файлы плагина.
2. Настройки конфигурационного файла.\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  XML |
   | ``` <applicationSettings>     <Resto.Front.Api.GlobalPayPlugin.Properties.Settings>     <setting name="LocalPort" serializeAs="String">       <value>20100</value>     </setting>     <setting name="Currency" serializeAs="String">       <value>826</value></setting>     <setting name="CafeSessionClosingReport" serializeAs="String">                                                      <value>True</value>         </setting>      <setting name="EposNumber" serializeAs="String">            <value>1</value></setting>         <setting name="ComPort" serializeAs="String">       <value>7</value>         </setting>         <setting name="LogPath" serializeAs="String">            <value>c:\\temp</value>         </setting>         <setting name="PrintTwice" serializeAs="String">            <value>True</value>         </setting>         <setting name="ErrorCheque" serializeAs="String">            <value>******************** Order {order}  Table {table} Opened {date} Transaction declined. Order has not been paid. ********************</value>         </setting>      </Resto.Front.Api.GlobalPayPlugin.Properties.Settings>   </applicationSettings> ``` |

   \

3. Запустите iikoFront и дождитесь загрузки плагинов.

4. Запустите iikoOffice и создайте тип оплаты:

![](_media/global-pay-img0005.png)

### Принцип работы

После установки плагина в разделе банковские карты появится пункт GlobalPay.

Для проведения оплаты выберите этот пункт, введите сумму и нажмите **Оплатить.**

После этого команда будет направлена на банковский терминал.

Снятие отчета происходит или по кнопке в разделе Дополнения, или автоматически при закрытии смены.

Европа
------

### Необходимые файлы

Интеграция состоит из двух частей: плагина и отдельной библиотеки для работы с банковским терминалом.

Плагин включает три файла:

* Resto.Front.Api.GlobalPayPluginEU.dll – библиотека плагина
* Resto.Front.Api.GlobalPayPluginEU.config – конфигурационный файл
* Resto.Front.Api.GlobalPayPluginEU.pdb – отладочная информация

![](_media/topic-img00019.png)

Библиотека для работы с банковским терминалом имеет два файла:

* GpeEcrCommLib.dll – сама библиотека
* EcrCfg.ini – конфигурационный файл

![](_media/topic-img00028.png)

### Установка плагина

Для установки плагина:

1. Создайте папку Resto.Front.Api.GlobalPayPluginEU в каталоге C:\Program Files\iiko\iikoRMS\Front.Net\Plugins и поместите туда все файлы плагина.
2. Файлы библиотеки для работы с банковским терминалом можно разместить в любом месте, но лучше поместить их в тот же каталог.
3. Настройте два конфигурационных файла:

* Resto.Front.Api.GlobalPayPluginEU.config. В параметре LibraryPath укажите **полный**путь к файлу EcrCfg.ini.

![](_media/topic-1-img0001.png)

* EcrCfg.ini:
  1. В зависимости от типа подключения терминала параметр DefaultProfile должен быть или Profile\_Eth (если терминал подключен по Ethernet в локальной сети) или Profile\_Com, если терминал подключен по COM-порту.
  2. Для подключения по локальной сети необходимо настроить параметры TerminalIP/TerminalPort
  3. Для подключения по COM порту соответственно portNo, Speed, DataBit, StopBit, Parity

  ![](_media/topic-1-img0002.png)

4. Запустите iikoFront и дождитесь загрузки плагинов.
5. Запустите iikoOffice и создайте тип оплаты:

![](_media/topic-1-img0003.png)

### Принцип работы

После установки плагина в разделе банковские карты появится пункт GlobalPay.

Для проведения оплаты выберите этот пункт, введите сумму и нажмите **Оплатить.**

После этого команда будет направлена на банковский терминал.

Снятие отчета происходит или по кнопке в разделе **Дополнения,** или автоматически при закрытии смены.

