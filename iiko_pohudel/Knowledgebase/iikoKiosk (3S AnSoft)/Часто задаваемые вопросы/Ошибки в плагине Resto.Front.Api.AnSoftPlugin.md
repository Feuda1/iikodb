---
title: Ошибки в плагине Resto.Front.Api.AnSoftPlugin
source: https://ru.iiko.help/articles/#!knowledgebase/oshibki-v-plagine-resto-front-api-ansoftplugin
publication: Knowledgebase
---

# Ошибки в плагине Resto.Front.Api.AnSoftPlugin

Инструкция для технических специалистов по устранению ошибок плагина Resto.Front.Api.AnSoftPlugin

Плагин пишет информацию в лог-файл:\
 **plugin-Resto.Front.Api.AnSoftPlugin.log**

Расположение логов зависит от режима установки iikoFront (обычный или agent):

```
C:\Users\<имя_пользователя>\AppData\Roaming\iiko\CashServer\Logs\plugin-Resto.Front.Api.AnSoftPlugin.log
```

или

```
C:\Windows\ServiceProfiles\Resto.CashServer.Svc\AppData\Roaming\iiko\CashServer\Logs
```

---

1. Ошибки, связанные с версией библиотеки Resto.Front.Api.V9.dll
----------------------------------------------------------------

### Пример ошибки:

### 

TypeLoadException: Не удалось загрузить тип "Resto.Front.Api.Data.View.Color"\
из сборки "Resto.Front.Api.V9, Version=9.1.7017.0, Culture=neutral, PublicKeyToken=null".

### Суть ошибки:

Версия файла `Resto.Front.Api.V9.dll`, лежащая в папке плагина, отличается от той, что установлена в iikoFront.

### Как устранить:

* Остановить службу iikoFront.
* Перейти в папку установки iikoFront.
* Найти файл `Resto.Front.Api.V9.dll`**.**
* Скопировать его и заменить одноимённый файл в папке плагина Resto.Front.Api.AnSoftPlugin.
* Запустить службу iikoFront.
* Проверить лог плагина на отсутствие ошибок.

---

2. Ошибка версии плагина
------------------------

### Пример ошибки:

ERROR│9:StartPVM→10:MPVM│ExecuteContinuousOperation Failed Статус: Заказ не был создан\
[TypeLoadException: Отсутствует реализация метода "get\_VatInvoiceParamaters" в типе "Resto.Front.Api.V9.Data.Orders.Order" из сборки "Resto.Front.Api, Version=9.3.6065.0, Culture=neutral, PublicKeyToken=null".]

Также возможны ошибки вида:

ERROR [ 1] - Ошибка при получении заказов в OrderStatusChangeNotifier\
System.TypeLoadException: Could not load type 'Resto.Front.Api.Data.View.Color' from assembly 'Resto.Front.Api.V9, Version=9.1.7017.0, Culture=neutral, PublicKeyToken=null'

### Суть ошибки:

Версия iikoFront была обновлена, а плагин установлен под более старую версию (например, плагин 9.1.7, а установленная версия iikoFront — 9.2.7).

> [!NOTE]
> В этом случае простая замена DLL не решит проблему, так как API изменилось, и плагин требует перекомпиляции под новую версию iikoFront.

### Как устранить:

Дилеру необходимо отправить заявку в техподдержку iikoKiosk (AnSoft) через Pyrus и указать:

1. Точную версию установленного iikoFront.
2. Лог-файл:\
    `plugin-Resto.Front.Api.AnSoftPlugin.log`

На основе этих данных техподдержка подберёт правильную версию плагина.
