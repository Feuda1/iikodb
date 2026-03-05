---
title: RFID картридеры
source: https://ru.iiko.help/articles/#!knowledgebase/321
publication: Knowledgebase
---

# RFID картридеры

> [!NOTE]
> Статья актуальна для версий iiko до 6.4

\

> [!NOTE]
> В версиях выше 6.4 настраивать [по этой инструкции](/smart/project-iikofront/topic-39)

Поддерживаются модели: KODOS RD-10x0 USB ( 1010 -1040), Ironlogic Z-2 USB . Тестировались у нас.

Также партнерами проверены: Gigatek FL 20, интерфейс RS-232 (COM2), Тип карт E-Marine формат 125кГц, Mifare ISO14443A, FeliCA ISO18092

Поддерживаются модели: KODOS RD-10x0 USB ( 1010 -1040), Ironlogic Z-2 USB, Gigatek FL 20 , parsec PR-EH08 (Описание по parsec PR-EH08 в статье [[Настройка считывателя Parsec PR-EH08]])

1. При подключении картридера устанавливаются драйвера( устанавливаются автоматически, но есть ещё диск с дровами)
2. Появляется виртуальный компорт, можно посмотреть в виндоус в диспетчере устройств, Порты
3. В Беке заходим в Настройка устройств ввода, Настройка Kodos, имя порта, пишем виртуальный компорт ридера, пример: COM21
4. Теперь в карточке сотрудника может прокатывать карты на ридере, в поле № карты, нажав на кнопку ... (прокатка карты)
5. В Настройка устройств ввода можно добавить префикс и суффикс, для обрезки части номера карты
6. Перед работой во фронте, следует освободить ком порт, если прописывался в бек в Настройке устройств ввода, удалить его от туда.
7. Во фронте настраивается путем редактирование конфига.

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` %appdata%\iiko\CashServer\config.xml  <kodosPortName>COM21</kodosPortName> Там же можно настроить префикс и суффикс <kodosPrefix /> <kodosSuffix /> ``` |

*Пример настройки префикса* (Подсказано партнером Инфоника)

При заведении карт через контрольный считыватель на бэкофисе

прописывается по умолчанию *"EM Marine [1200] 150,23268"*

Где:

*"EM Marine"* - может быть прописано как префикс в конфиге фронта (Часть А)

*"[1200]"* - Номер то-ли партии, то-ли производителя, либо и того и другого вместе. (Часть Б)

*"150,23268"* - уникальный номер карты в десятичном формате (Часть В)

Как отучить iiko от части "[1200]"?

Рабочая часть конфига для префикса как для KODOS, так и для IronLogic Z-2:

<kodosPortName>COM5</kodosPortName>

#без пробела между Em-Marine и \[\d+\]#

#с пробелом перед </kodosPrefix>#

<kodosPrefix>Em-Marine\[\d+\] </kodosPrefix>

<kodosSuffix />

+ Информация от партнера Лемма:

Также, если используются карты вида Em-Marine[1F00] 150,25257 и *в номере содержатся помимо цифр, буквы*, настройка должна быть сделанна следующим образом :

заменяется <kodosPrefix>Em-Marine\[\d+\] </kodosPrefix> на <kodosPrefix>Em-Marine\[\w+\] </kodosPrefix> :

<kodosPortName>COM5</kodosPortName>

#без пробела между Em-Marine и \[\d+\]#

#с пробелом перед </kodosPrefix>#

<kodosPrefix>Em-Marine\[\w+\] </kodosPrefix>

<kodosSuffix />

> [!NOTE]
> Если требуется не только чтение номера , но и чтение других областей памяти ключа, то нужно использовать настройки Ironlogic Z-2 USB описанные в статье [[Построчное описание файла конфигурации фронта]]

+ Информация от парнера Флагман:

Пример настройки Gigatek FL 20, интерфейс RS-232 (COM2), Тип карт E-Marine формат 125кГц, Mifare ISO14443A, FeliCA ISO18092:

В конфигурационной утилите избавиться от суффикса и префикса и типа карты,

Gigatek FL-20, карта ISO 14443A/mifare 1K, пример настройки:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <cardReaderConfigured>true</cardReaderConfigured> <kodosPortName>COM20</kodosPortName> <kodosPrefix /> <kodosSuffix /> ``` |

Пример настройки IronLogic Z2 USB:

Карты имеют ключ Em-Marine [510027EBA9] 039,60329 необходимо, чтобы при считывании ключ приобретал вид 60329

Подключить не через Кодос, а через comCardReader \
(нужно заменить порт и скорость на актуальные)                                                        Это трек без переноса строки:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <comIikoCardPort>COM3</comIikoCardPort>  <comCardReaderBaudrate>9600</comCardReaderBaudrate> <comCardReaderTrackPattern>,(?&lt;track&gt;[\d]{5,})$</comCardReaderTrackPattern> <comCardReaderAddTrailingSlash>false</comCardReaderAddTrailingSlash> ``` |

В зависимости от символа переноса на следующую строчку, можно проверить также варианты:\
Если после трека идет перенос строки CR\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <comCardReaderTrackPattern>,(?&lt;track&gt;[\d]{5,})\r$</comCardReaderTrackPattern> ``` |

Это, если идет CR+LF\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <comCardReaderTrackPattern>,(?&lt;track&gt;[\d]{5,})\r\n$</comCardReaderTrackPattern> ``` |

Это настройка чтения трека через regex шаблон \
Информация по шаблонам regex доступа тут:                              <http://msdn.microsoft.com/ru-ru/library/az24scfc(v=vs.110).aspx>

\
\

\
