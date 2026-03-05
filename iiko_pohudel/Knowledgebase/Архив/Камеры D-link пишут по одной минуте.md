---
title: Камеры D-link пишут по одной минуте
source: https://ru.iiko.help/articles/#!knowledgebase/251
publication: Knowledgebase
---

# Камеры D-link пишут по одной минуте

> [!WARNING]
> Статья давно устарела и отправлена в архив для истории. Сейчас для видеонаблюдение используется стороннее решение Trassir, а старое видеонаблюдение работало до 5.x версий.

Ошибка при попытке просмотра видео получаем сообщение "Драйвер не найден"\

В логе агента, на котором зарегистрирована камера:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2013-06-26 16:54:12,165] ERROR [13] [VideoHttpHandler:OnCommand] - Error process: Драйвер не найден. System.Exception: Драйвер не найден. в Resto.iikoVideoSecurity.VideoStorage.EncoderValues..ctor(IDictionary`2 paramValues) в C:\work\release-installer\dev\iikoVideo\iikoVideoSecurity\iikoVideoSecurity\src\VideoStorage\Encoder\EncoderValues.cs:строка 20 в Resto.iikoVideoSecurity.VideoProtocol.VideoHttpHandler.GetVideoLocal(Dictionary`2 paramValues, IServer sender, Object context) в C:\work\release-installer\dev\iikoVideo\iikoVideoSecurity\iikoVideoSecurity\src\VideoProtocol\VideoHttpHandler.cs:строка 197 в Resto.iikoVideoSecurity.VideoProtocol.VideoHttpHandler.OnCommand(IServer sender, String httpMethod, String command, Object context) в C:\work\release-installer\dev\iikoVideo\iikoVideoSecurity\iikoVideoSecurity\src\VideoProtocol\VideoHttpHandler.cs:строка 88 [2013-06-26 16:54:13,323] INFO [15] [OldVideoHttpHandler:ProcessCommand] - !match.Success ``` |

Используется неподдерживаемый сейчас в айке драйвер камеры Д-Линк.

Нужно установить [драйвер во вложении](/resources/Storage/knowledgebase/DcsCliCtrl.rar)

Остановить агент/фронт.

Выполнить команду *regsvr32 DcsCliCtrl.dll*

Запустить агент/фронт.

\
