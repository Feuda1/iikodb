---
title: Spark 130Ф (ФФД 1.2)
source: https://ru.iiko.help/articles/special-iiko/spark-130f-ffd-1-2
publication: Специальные решения iiko
---

# Spark 130Ф (ФФД 1.2)

Разработчик плагина: iiko

**Настройка ККТ Spark-130-Ф для работы с ФФД 1.2**
--------------------------------------------------

### Требования к оборудованию и драйверам

Cкачать SparkService и  Firmware можно с ресурса ftp://px.ccrs.ru/Files/Spark-130/ — открывать через iexplore или файл менеджеры (fillzilla, total commander и др.).

* Firmware (прошивка) ККТ не ниже 2.0.036.

> [!NOTE]
> Для работы с новыми ставками НДС 5% и 7% требуется Firmware Spark не ниже 2.0.59 и плагин версии V8 и выше.

* Служба ККТ SparkService версии 3.2.0.3 и выше.

* Плагин ККТ Spark в зависимости от установленной версии iiko.

|  |  |
| --- | --- |
| Версия плагина | Версия iiko |
| Resto.Front.Api.Spark130.FFD12.Plugin.V8.x.y.z | 8.7 и выше |
| Resto.Front.Api.Spark130.FFD12.Plugin.V9Preview1.x.y.z | 8.8+9.0 |
| Resto.Front.Api.Spark130.FFD12.Plugin.V9Preview3.x.y.z | 9.0+9.2 |

Все версии плагина размещены по ссылке <http://rapid.iiko.ru/plugins/AFiscal%20Spark130.FFD12.CashRegister/>

Установка службы SparkSevrice
-----------------------------

1. Скопировать файлы дистрибутива в локальную директорию.
2. В файле spark\_service.xml задать COM-порт ККТ, например, Path=«COM12:115200».\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  XML |
   | ``` <?xml version="1.0" encoding="utf-8"?> <Configuration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <FormatVersion>     2.0   </FormatVersion>   <ListeningPort>     8800   </ListeningPort>   <Connections>     <Connection Id="0" Type="Serial" Path="COM12:115200" ReleasePort="false" AutoInit="false" TryOtherPorts="false" />   </Connections>   <Monitoring Enabled="false" Server="http://monitor-dev.ccrs.ru/back/api/" />   <BatchMode Enabled="false" Strict="false" />   <HandleMarkingOperatorRequests>true</HandleMarkingOperatorRequests>   <Debug>true</Debug> </Configuration> ``` |

   \
3. Выполнить установку службы запустив файл install.bat.
4. Убедиться, что служба SparkService запущена.

Установка плагина
-----------------

1. Разархивировать плагин в каталог C:\Program Files\iiko\iikoRMS\Front.Net\Plugins.
2. Запустить кассовое приложение iiko.
3. В офисном приложении iiko перейти в **Администрирование →** **Настройки оборудования**.
4. Добавить ККТ СПАРК-130-Ф (ФФД 1.2).\
   \
   ![](_media/spark-130f-ffd-1-2-2023-03-22-1.png)\
   ![](_media/spark-130f-ffd-1-2-2023-03-22-3.png)\
   \
5. Проверить в настройках порт (8800) и длину ответа (4096).\
   \
   ![](_media/spark-130f-ffd-1-2-2023-03-22-2.png)
6. После добавления ККТ запустить тестовую печать — ККТ должна распечатать X-отчет.

Подключение и настройка сканера
-------------------------------

* Сканер необходимо перевести в режиме работы COM-порт
* В файл конфигурации %appdata%\iiko\CashServer\config.xml добавить строку <comBarcodeScanerPort>COM1</comBarcodeScanerPort>, где COM1 — порт сканера, на котором он определился в диспетчере устройств.

![](_media/spark-130f-ffd-1-2-2023-03-22-4.png)\

\

