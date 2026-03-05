---
title: Обновление плагина SWiP
source: https://ru.iiko.help/articles/special-iiko/obnovlenie-plagina-swip
publication: Специальные решения iiko
---

# Обновление плагина SWiP

**Обновление плагина и подготовка конфигурационного файла для iikoFront**
-------------------------------------------------------------------------

Шаг 1. Сохранение конфигурационного файла
-----------------------------------------

Откройте директорию по пути

`C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.SwipPlugin`

И скопируйте оттуда конфигурационный файл `Resto.Front.Api.SwipPlugin.dll.config`, в любую другую директорию (например, на рабочий стол)

> [!NOTE]
> Актуальную версию шаблона конфигурационного файла предоставляет сервисное подразделение SWiP при подключении.  Конфигурационный файл имеет свои уникальные настройки для каждой кассы.

Шаг 2. Удаление старой версии плагина
-------------------------------------

\

\

\

> [!WARNING]
> Перед выполнение загрузки плагина SWiP необходимо закрыть iikoFront.

После того как файл конфигурации был сохранен в другое место, необходимо удалить целиком директорию со старой версией плагина

`C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.SwipPlugin`.

Шаг 3. Загрузка новой версии плагина SWiP
-----------------------------------------

Новую версию плагина можно скачать по ссылке [Index of /plugins/Smart SWIP/V5](https://rapid.iiko.ru/plugins/Smart%20SWIP/V5/)

После чего необходимо распаковать плагин в папку с плагинами (обычно это «C:\Program Files\iiko\iikoRMS\[Front.Net](http://front.net/ "http://Front.Net")\Plugins»).

![](_media/Пример директории.png)\

![](blob:https://swipsw.atlassian.net/65ade938-6aa2-466a-823d-2dc1408dbea2#media-blob-url=true&id=cc70246c-600d-4177-8441-621070e79933&collection=contentId-4653108&contextId=4653108&height=362&width=888&alt=)

Шаг 4. Замена файла конфигурации на ранее сохраненный
-----------------------------------------------------

Необходимо взять сохраненный в Шаге 1 файл конфигурации и скопировать с заменой в директорию плагина.

Шаг 5. Проверка запуска плагина в iikoFront
-------------------------------------------

Запустите iikoFront и посмотрите в лог-файл плагина: «C:\Users\cash\AppData\Roaming\iiko\CashServer\Logs\plugin-Resto.Front.Api.SwipPlugin.log».

Лог-файл должен выглядеть следующим образом:

* версия плагина последняя актуальная (если нет иного требования под определенного мерчанта), пример обозначения версии: `Resto.Front.Api.SwipPlugin.dll v1.0.16.10373`;

* плагин должен быть запущен корректно, пример: `Initialized as V6 plugin`;
* Должна присутствовать запись о синхронизации QR-кода, пример:

  + `[2022-11-23 12:26:36,208] INFO [ 1] - Response: {"value":"https://swip.one/?qr=4153"}`
  + `[2022-11-23 12:26:36,285] INFO [ 1] - Writing setting to file: C:\Users\swipuser\AppData\Roaming\iiko\CashServer\PluginConfigs\Resto.Front.Api.SwipPlugin\Resto.Front.Api.SwipPlugin.dll.config`
  + `[2022-11-23 12:26:36,401] INFO [ 1] - Получили QR код: https://swip.one/?qr=4153`

* должны присутствовать хартбиты, пример:

  + `[2022-11-23 12:27:33,645] INFO [12] - hearbeat`
  + `[2022-11-23 12:27:34,019] INFO [12] - Response:`

![](blob:https://swipsw.atlassian.net/ec11f13c-c7a0-4da4-8083-29e383388cd8#media-blob-url=true&id=2758c25e-f993-4368-801a-7745d6e1feb4&collection=contentId-4653108&contextId=4653108&height=488&width=1607&alt=)

![](_media/image-20221123-093502 (1).png)

\

\

