---
title: Не запускается плагин Smart Order
source: https://ru.iiko.help/articles/#!knowledgebase/419
publication: Knowledgebase
---

# Не запускается плагин Smart Order

Если вы проделываете следующие шаги и все равно получаете ошибку в логе:

1. Плагин *iikoOrderServ.dll* подходящей версии положили в папку *C:\Program Files (x86)\iikoRMS\Front.Net\Plugins* главной кассы.
2. Запустили iikoFront на главной кассе.
3. В настройках мобильного приложения на Android корректно указали IP (или имя компьютера) главной кассы.
4. Не удается подключиться к кассе из мобильного приложения.
5. В логе plugin-iikoOrderServ.log (*%AppData% \Roaming\iiko\CashServer\Logs* на главной кассе) ошибка:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2015-07-17 20:03:18,538] DEBUG [ 6] [OutOfProcHost:LoadObject] - Try load type 'SmartPlugin.Plugin' from assembly 'C:\Program Files (x86)\iikoRMS\Front.Net\Plugins\iikoOrderServ.dll' [2015-07-17 20:03:19,045] ERROR [ 6] [OutOfProcHost:LoadObject] - Loading failed. System.IO.FileLoadException: Could not load file or assembly 'file:///C:\Program Files (x86)\iikoRMS\Front.Net\Plugins\iikoOrderServ.dll' or one of its dependencies. Operation is not supported. (Exception from HRESULT: 0x80131515) ``` |

Решение:

Зайти в папку C:\Program Files (x86)\iikoRMS\Front.Net\Plugins\
открыть свойства файла iikoOrderServ.dll\
и разблокировать его:

![](_media/419-2020-01-22.png)

Windows часто блокирует этот плагин при загрузке из Интернет.

\
