---
title: Настройка HID сканера
source: https://ru.iiko.help/articles/#!knowledgebase/617
publication: Knowledgebase
---

# Настройка HID сканера

HID считыватель - Честный знак
------------------------------

---

\

В данной статье рассмотрим настройку сканера в режим работы через USB.

Это может быть полезно в случаях когда VCOM не подходит из-за следующих причин: 

* Частые потери связи считывателя в режиме VCOM.
* Использование другого ПО.
* Удобство работы для клиента.

\

Все описанное далее работает только для версии 8.3 и выше. Если версия ниже, то необходимо обновится.

Общая информация
----------------

---

\

> [!WARNING]
> **Не все сканеры поддерживают передачу ALT+029 или замену символа GS. Сверяйтесь с инструкцией сканера перед его покупкой.**

\

Лучше всего уточнять у производителя сканера в каком формате устройство передает GS код. Это как правило написано в инструкции.

\

**Есть три варианта настройки:**

\

1. **Если сканер поддерживает передачу ALT+029**, как пример:

Newland HR2081 Panga, то требуется настроить только сканер. Конфиг настраивать не нужно. 

**Описание**:

Некоторые сканеры поддерживают передачу ALT+029 (т.е символа GS, путем передачи ALT+Keypad в формате unicode - [wiki](https://ru.wikipedia.org/wiki/Alt-%D0%BA%D0%BE%D0%B4) ), в таком случае нужно настроить только сканер, что бы включить этот функционал.

\

2. **Если сканер не поддерживает передачу ALT+029****, и сканер поддерживает замену символа GS**, то настройка на стороне фронта происходит через файл readerDevicesConfig.xml (в UI соответствующих полей нет).

**Описание**:

Некоторые сканнеры не могут эмулировать символ GS (т.к. этого символа нет на клавиатуре, и нет соответствующего виртуального кода клавиши). Настройка необходима для того чтобы при сканировании Datamatrix-кода сканер заменял символ GS на нажатие существующей на клавиатуре клавиши. При этом важно, чтобы можно было выполнить обратное преобразование без потери данных. Например, можно использовать замену на символ Tab, функциональные клавиши F1-F22. Нельзя заменять на A-Z, 0-9, Enter, ! @ # $ % ^ & \* ( ) {{ }} \[ \] т.к. эти символы могут быть частью Datamatrix-кода или префиксом/суффиксом, и при обратной замене возникнет неопределенность - являются ли эти символы частью кода или получились в результате замены GS.

\

3. **Если сканер не поддерживает ничего из выше перечисленного**. В этом случае настраивать только через эмуляцию VCOM.

\

Шаги настройки сканера с поддержкой ALT+029

---

1. Добавляем сканер как обычно:

Кликаем на иконку iiko, считываем любой штрихкод.

2. Настраиваем сканер.

Примеры:

* [[Настройка HID сканера]]
* [[Настройка HID сканера]]
* [[Настройка HID сканера]]

  [[Настройка HID сканера]]

3. Готово.

Шаги настройки сканера без поддержки ALT+029
--------------------------------------------

---

1. Добавляем сканер как обычно:

Кликаем на иконку iiko, считываем любой штрихкод.

2. Настраиваем сканер 

Примеры:

* [[Настройка HID сканера]]
* [[Настройка HID сканера]]
* [[Настройка HID сканера]]

  [[Настройка HID сканера]]

3. [[Настройка HID сканера]]

4. Готово.

Назначения клавиш
-----------------

---

Примеры назначения клавиш:

\

|  |  |
| --- | --- |
| Название | В конфиге |
| Кнопка Ctrl | Control |
| Кнопка Alt | Alt |
| Кнопка Shift | Shift |
| Кнопка Windows | Windows |
| Кнопка F11 (Как пример) | F11 |
| GS | {GS} |
| Кнопка PgDown | Down |
| Кнопка PgUp | PageUp |
| Кнопка Insert | Insert |
| Клавиша Space (Пробел) | <OldValue> </OldValue> |

\

Некоторые сканеры умеют передавать символ GS в виде {GS}. 

**В версии 8.4 перед спецсимволом [ и ] нужно указывать слеш- \**

Также нужно экранировать команду [ ]

**До версии 8.4 передача символов [ и ] не работает**, нужно использовать другие, например F12, в зависимости от того что поддерживает ваш сканер.

\

Например:

\

|  |  |
| --- | --- |
| Пример | В конфиге |
| Нажатие клавиши Ctrl+] | [Control+\]] |
| Нажатие клавиши Ctrl+F1 | [Control+F1] |
| Передача символа {GS} | {GS} |

\

Т.е мы экранируем нажатие через [, далее нажатие клавиши Control вместе с нажатием клавиши ] но чтобы, не было закрытия экранирования команды мы добавляем \, и дальше закрываем команду ]. 

\

Настройка readerDevicesConfig.xml
---------------------------------

---

1. Настройка производится в конфиге readerDevicesConfig.xml который расположен по пути:

%appdata%/iiko/CashServer/

Открываем его в notepad++ для удобства.

\

2. Находим сканер:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <Name>Сканер штрихкода HID</Name>  <Type>Barcode</Type>  <DeviceName>HID Keyboard Device</DeviceName> ``` |

\

3. Обязательно указываем:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <IsAutoSettings>false</IsAutoSettings> ``` |

Этот параметр препятствует автоматическому удалению настроек из файла readerDevicesConfig (как при целенаправленном отключении/переподключении устройства по USB, так и из-за "моргания" и нестабильного подключения кабеля), Логика такая - если устройства настраивается автоматически и было добавлено автоматически, то ничего не потеряем, если автоматически удалить устройство при временном или постоянном отключении. Но поскольку мы настраиваем устройство вручную, важно сохранить эти настройки.

\

4. Вставляем поле для обратной замены символа где-нибудь между Mask и Regex.

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <ReplaceChars>     <Item>         <OldValue>[TAB]</OldValue>          <NewValue>&#29;</NewValue>      </Item> </ReplaceChars> ``` |

Где: 

**OldValue** - то что сканер нажимает при считывании символа GS.

**NewValue** - то на что iiko изменяет данное нажатие в данном случае - &#29; - это символ GS.

В данном примере сканер при считывании GS нажимает TAB. Если сканер при считывании например передает сочетание клавиш Ctrl+] , то нужно указать:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <OldValue>[Control+\]]</OldValue> ``` |

\

Если сканер передает символ {GS} в виде 4 символов - { G S } , то можно указать следующее:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ```           <OldValue>{GS}</OldValue>           <NewValue>&#29;</NewValue> ``` |

\

Тоже самое, если сканер передает символ F22

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ```           <OldValue>[F22]</OldValue>           <NewValue>&#29;</NewValue> ``` |

\

Также можно настроить что бы мы изменили несколько вариантов нажатий, например F22 это GS и {GS} это GS:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <?xml version="1.0" encoding="utf-8"?> <ReaderDevicesConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">   <KeyboardDevices>     <Device>       <Id>8381c53b-a42d-4e49-8c9e-04352a033823</Id>       <Name>Виртуальный сканер штрихкода</Name>       ...       <ReplaceChars>         <Item>           <OldValue>[F22]</OldValue>           <NewValue>&#29;</NewValue>         </Item>         <Item>           <OldValue>{GS}</OldValue>           <NewValue>&#29;</NewValue>         </Item>       </ReplaceChars>     </Device>   </KeyboardDevices>   <PosDevices /> </ReaderDevicesConfig> ``` |

\

В данном примере настроено 2 замены:

1. нажатие клавиши [F22] будет заменено на символ 0x1D (GS)

2. последовательность (подстрока) из 4-х символов "{GS}" будет заменена на символ 0x1D (GS)

Пример настройки Newland HR2081 Panga
-------------------------------------

---

Инструкция - <https://www.datecs-polska.pl/files/Oferta/Czytniki/Newland/Instrukcje/Newland_HR20-RF_instrukcja_V1_0_2_EN.pdf>

\

На 67 странице:

![](_media/5XR0u2H9eqvelFdaZcPq-6O3NrHBPip9d3m8L_RAW_rYUcms0Toe2gwvpKRK7uPl-1BuwEX0UsTSwoo9-eNcZYGDcDENzAcKGycFCts4gB5kekW5WQQHfXVtmZEgMnrCxAvTfAdVYbJZ0j-bIhywPuI.png)

\

Включение передачи ALT+029:

1. Входим в режим настройки:

![](_media/ffqjaRQ31m2xaw6TOir6sPahieZHSmAJWhziuvXjO-2bsBBHu3T6WD-HP6JbVvxWsz0n0buQMB-MgTpHRIZ_ExEhHBYn3ZRVgWsarpy5I7p_If_tBvv_AmnDVJm1XouvFrl03TgdWHnpU1Ast952s7c.png)

2. Включаем передачу ALT+029:

![](_media/rU9h5AdjFx2JXm0ydFDM7I06d4PqUODTZTp48Jh9sdeaq3UdktC0f3Vt2Ibu6aZsWpuDIddBgDUqjowU19XZo2uWsciZ9_uVeQFKwadlpCzugqe2olT8gCoGLljbiuoUFYAtDg99bK5uzdnyr2lwRe0.png)

3. Выходим из режима настройки:

![](_media/ub2TsSXIXGQAV80qjnC0WjLBJ2qokgV0d-SfijHnkmIpQrzfK408TM4eNJzU0BfEPmrLbEtM2H5-Q7SxV-lLKpAk6J329C5QYymkn-kUmtjcB51ZbFKPrHAxsUbfDbLkz5advD-rc_5XRYhi8qkfW7E.png)

Готово, можно приступать к работе.

\

Пример настройки HoneyWell 1450g
--------------------------------

---

Оригинал по настройке от производителя здесь: https://support.honeywellaidc.com/s/article/How-to-configure-a-data-format-to-substitute-replace-character-s-in-the-scanned-bar-code-data  

\

1. Подключаем сканер к компьютеру, открываем утилиту.  Нажимаем кнопку "CONNECTED DEVICE". Утилита должна найти подключенный сканер.

![](_media/sTGfs1IM0dGDCQqGL5Paah698S9p6_klF-NTAOQv0YdGTVMI8K8NByxkVhSMRrlpzTFn42N-wQHo0GSPi1LUvbhggHsxaXGwvsOaMqTx6Idphq1w2XJ4CxWbuFRjHLQZErCAmDcMVZbnE_qKPKfqZ98.png)

2. Когда сканер найден, нажимаем кнопку "CONFIGURE DEVICE". 

![](_media/7TI5uQ-Mye6Gzk5_rEKkAeQy69DnsWlTqEwVweB3ac99NA1n6cBEclnzYD2wVPUCRUwYuAneKSTDmqui5b992Z2umrLkuB5ezzWyTbje8bZNhJaSapLvfk0bjpvZ87uJUjKExqHTunhzK6EbJJWx_io.png)

3. Далее идем во вкладку "DATA FORMATTING" - подвкладка "DATA FORMATTER".

![](_media/yLjLrUtXJW7pKaA9_8RSFcrXCmgpAblzrrDnAVw1chlpskA8i3HZBM8UV0FUTRX9iSDVt5h6NdRu_oCOcEIRuPM0dxif-FD0sTfELzhjv7Geg-QQqJG9MnsoUz_EzP3qzM-YsnNBDZc1wSeKA0IX7aE.png)

4. В строке с пустым полем нажимаем "Editor" - в выпавшем окне "Replace" - "Characters", выбираем, например, "GS".

![](_media/KIHHrcdmZPpy1g8J7KKkXM8xCzNjxKbsrT_UntzNdvNwFqOHs6qs18_EN1YYu636_MeNCE0R_S_XhEzuRnF4FGBvvOFmDszTQdgf2d8ThSg3xNnqCSQlMQkCF6gvNR0HLVSOWTYw0XosoKREL7GZbf0.png)

5. Далее вводим в окошко или нажимаем необходимый нам символ (в данном случае - HT, Horizontal Tabulation). Нажимаем "Add/Update" - "Finish".

Случается, что утилита не добавляет автоматически нужный набор команд для замены, поэтому проверяем, чтобы в столбце "Command sequence" строка команд начиналась с {F7} и заканчивалась {E9}00:

![](_media/OxKrTxDpcZ8eBrboJ_3rrkE8BTb_GS7fmVLeMDM1yJR5A5fxgoYd0PHyXFwkeCele7nnaqKqL0bKQzCB3OPXCUGujrhLDWzGod_ggH7R3QzhQ77osU4aDdsBIGafbQhrEwLV0NzR0Pk-Q7x5drv-o2o.png)

6. Нажимаем кнопку "Save to Device", либо "Generate Barcode" и считываем код.

\

В данном примере сканер будет передавать TAB вместо GS.

Пример настройки Paytor DS-2008
-------------------------------

---

Инструкция - <https://paytor.ru/upload/iblock/857/oit24ytev5g3lfbog97xtvjjwj4gf4am.pdf>

На 49 странице:

\

![](_media/pzJ_usakoSE_9uspkrUJwV7lPsu13PRD2vR8gnlCLvJv4yxX-70k4tpAukHR6vGcMERGcJ74yntLTu69irOwsEZXODUOUepMYALL_hn_enf7iMjjt9ZR6hI2SYkRXzohu4Z5Q-axOb74Epp_ltxppk.png)

Согласно инструкции для нас проще всего использовать CTRL+ASCII, для этого:

1. Входим в режим настроек через считывание QR:

![](_media/20LTse6Kutvf2VdEMXrb2BV7vv42rKlv4VAEoE6ehAcEfBZDtUIT1ZD3XMI-fgJH3REjmO_BB-zglQYsWYznyKBu9miaQUUoIdkKeigzOaRZy6gSlW2pKD6gUKpZ76KAvLQ5DYNGWZo08Raw0sEEAEY.png)

2. Для данного сканера, есть два варианта настройки:

**Вариант 1 (передача Ctrl+] (Версия 8.4 и выше)):**

Считываем CTRL+ASCII:

![](_media/sMY2EozwM0MsuAxoj-6awOcwKNKjsdALunrFg8T89xAkBS0bnAEVsSBSn0Zp9FR3WQISMFQRFFMyr7lziyME05MnwXlkrNlqWXOTE7x8wCLo4U_hluCcCgb5NCCpEuK0ABs4_nchj0kxsLe6dfvOA-g.png)

\

После чего у нас сканер начнет передавать Ctrl+]

Нужно настроить конфиг соответствующим образом.

\

**Вариант 2 (Передача ALT+029):**

Считываем ALT+Keypad:

![](_media/pBy4nXtIDPbdSNLsjgJ9K-a0bHOUo4_cHF0QIqzlILVcJSlvRb7ievyR1WjOT172FjzDcDxIj6XODSt5sUJ97y2SHFslh5_DbTrsP_VtfX5wBecw4laHqOtzWaEzSyWLr-CA_Ihb1JKSrfD9xWYMa8Y.png)

Сканер работает через ALT+029, конфиг настраивать не нужно.

\
\

3. Выходим из режима настроек:

![](_media/79rXkQ_-XPpXF13_ZFaRjo-Rm0eze09jPtA8E6gJXutOUAJsZwWnm-HcKsfdmCV2h-tsveAXAlX82ty2l3k_hJkHx-3IUR2mQaVAna_Nv0b1P5yM2IE5MbvlWjofMr_3_wGIGyBUnOBOGOaB0ZlXRIQ.png)

Пример настройки Mindeo 6600HD
------------------------------

---

\

Инструкция - [БЗ](/resources/Storage/knowledgebase/617/MD6600_User%20Manual_EN_V2.1.3.pdf) / [Yandex](https://disk.yandex.ru/i/mGJcwmWojvmmJw) / [Yandex2](https://disk.yandex.ru/i/Z8svs0DhS8D74Q)

\

Для включения передачи скрытых GS1 символов считайте код %0905D00% из таблицы ниже:

\

![](_media/617-2023-05-04-1.png)\

Пример настройки ATOL SB2108 Plus (rev. 1)
------------------------------------------

---

Данная инструкция подходит для первой ревизии сканера, будьте внимательны!

Сканер второй ревизии настраивается иначе. 

Инструкции: https://disk.yandex.ru/d/wITfBN1XLsouwA

\

1. Сброс сканера.

Необходимо сбросить сканер до заводских настроек. 

![](_media/kmhkzusPpx1xx2h9tif4fOLfWjqeRaWd2iVeTw6FK3_wkpTRN-LX58E6a5X1QBIdh3Hiyf3fuwzHQ3z_O2cfyswojWYXPR6ylhDzir_sx-67kVVZxNNV0JQSbkEelgvLpK2cajScUH-JGpAZ3VFntf0.png)

2. Устанавливаем разделитель группы пробел

![](_media/FefrmHZU3ojjA83Wu0q6DIEx2xoWwKPLhKR2BOQ8Wm7uQTrdaa9ipR4MajCf7sUU_awFErYiw4kQ7dxkaufh1AAJ2aMxbWGvG1o7MBEwebYWLfsKX1amOPOeqjfy0CIT-xSjEWbMEi9pjRsnMRR2FBI.png)

3. Запускаем фронт. Добавляем как обычно сканер на фронте, автоматически.

4. Останавливаем фронт. Переходим в Cashserver C:\Users\admin\AppData\Roaming\iiko\CashServer и открываем файл readerDevicesConfig.xml

Нас интересует кусок кода  где  <Name>Сканер штрихкода HID</Name>\
![](_media/76lA_5XolsgggPkYGJCwSYfjuUQH_3Vmdso7wZsjZwCjc1vJgl92K8xgAnL_2XOe7K8Hsj3YT1LxL2raXgLJxKTndAv82XdAO_pHdmN8Bgywo547e_Vy_CeWjGkqKHGyzJjbmc4MQSr42YyPrOWM80Y.png)\
\
У данного устройства  <IsAutoSettings>false</IsAutoSettings>  должно стоять false , по умолчанию будет True

После <Mask /> и перед  <Regex /> нужно самостоятельно вставить кусок кода:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <ReplaceChars>     <Item>         <OldValue> </OldValue>         <NewValue>&#29;</NewValue>      </Item> </ReplaceChars> ``` |

Пример настройки Mertech 8400 p2d
---------------------------------

---

![](_media/8400.png)

Достаточно просто просканировать данный QR.

Диагностика
-----------

---

\

Необходимо проверять сканирование QR кода через утилиту RawInput [БЗ](/resources/Storage/knowledgebase/knowledgebase/617/RawInput.zip) / [Yandex](https://disk.yandex.ru/d/U-32VY-g0luZ-Q)

Ссылки на скачивание (Один раз потерялись, теперь много зеркал)

[https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing](https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing "https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing")\
<https://drive.google.com/file/d/1tdZfd-ALm79sy2-S0-EfyCXL6xXhO6DU/view?usp=sharing>\
<https://drive.google.com/file/d/1Bke-CZF9LV30Tjw0iSg45_ZM0I6zds3L/view?usp=sharing>\
<https://drive.google.com/file/d/11bYpeWFSXHqp27FgeJbQd6zAQfW-1CFP/view?usp=sharing>\
<https://disk.yandex.ru/d/V-CLs2BUxVss2w>

\

Расширенное логирование
-----------------------

---

Настройка расширенных логов

Для разбора саппортов, связанных с проблемами при прокатке карты или

сканировании ШК (например, сканировании ШК ЕГАИС) необходимо настроить

детализированное логирование процессора клавиатуры.

Открыть файл C:\Program Files\iiko\iikoRMS\Front.Net\Config\log4net.config (указан путь по умолчанию), найти блок:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <appender name="keyboardInputServiceAppender" type="log4net.Appender.ZippedRollingFileAppender, Resto.Framework">   <lockingModel type="log4net.Appender.FileAppender+ExclusiveLock" />   <file type="log4net.Util.PatternString" value="%property{LogFileDir}/readerDevices.log" />   <threshold type="log4net.Core.Level" value="DEBUG" />   <layout type="log4net.Layout.PatternLayout">     <conversionPattern value="[%date{yyyy-MM-dd HH:mm:ss,fff}] %5p [%2t] [%type{1}:%M] - %m%n" />   </layout>   <AutoCompress value="true" />   <LogFileAgeDays value="90" /> </appender> ``` |

Изменить одну строчку

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <threshold type="log4net.Core.Level" value="DEBUG" /> ``` |

на строчку

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` <threshold type="log4net.Core.Level" value="TRACE" /> ``` |

Убрать файл readerDevicesConfig.xml

Запустить фронт, заново настроить сканер прокаткой/сканированием марки.

Предоставить логи в задаче.

\

Данные необходимые при создании заявки
--------------------------------------

---

Для заведения заявки, с проблемами считывания сканером маркированной продукции необходимо:

- Приложить логи фронта за день проблемы.

- Указать время попытки сканирования марки, и номер заказа.

- Приложить БД фронта.

- Указать модель сканера, а так же приложить ссылку на инструкцию в которой явно указано что он поддерживает ALT+029 или замену нажатия клавиш при считывании GS символа.

- Приложить конфиги readerDevicesConfig.xml, devices.xml, comfig.xml

- Приложить логи ФР.

- Описать ФР (Версия прошивки, Версия драйвера, наименование, версия ФФД)

Прочее
------

---

Источники:

RMS-54128, RMS-54061, SPRT-31315, SPRT-32084\
