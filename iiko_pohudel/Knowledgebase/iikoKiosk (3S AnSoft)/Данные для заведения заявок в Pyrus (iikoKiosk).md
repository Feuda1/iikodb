---
title: Данные для заведения заявок в Pyrus (iikoKiosk)
source: https://ru.iiko.help/articles/#!knowledgebase/dannye-dlya-zavedeniya-zayavok-v-pyrus-iikokiosk
publication: Knowledgebase
---

# Данные для заведения заявок в Pyrus (iikoKiosk)

**Для первичного анализа ошибки в iikoKiosk (3S) просьба предоставить:**

1. **Логи iikoKiosk (3S)\**Логи за предыдущие дни перемещаются в архив: C:\3S\logs\history

   * Основной лог: `C:\3S\logs\3s-YYYY-MM-DD.log` (дата ошибки или актуальная).
   * Если проблема с лояльностью: `C:\3S\logs\com\com-YYYY-MM-DD.log.`
   * Если проблема со стоп-листом/меню: `C:\3S\logs\stoplist\stoplist-YYYY-MM-DD.log.`
   * ⚠️ Логи за предыдущие дни перемещаются в архив: `C:\3S\logs\history.`
2. **Дата и время заказа**, в котором возникла ошибка.
3. **Лог плагина Resto.Front.Api.AnSoftPlugin**\
    Возможные пути (зависит от установки iikoFront в режиме agent):

   * `C:\Users\<имя_пользователя>\AppData\Roaming\iiko\CashServer\Logs\plugin-Resto.Front.Api.AnSoftPlugin.log`\
      *(где `<имя_пользователя>` — это имя учётной записи Windows)*
   * `C:\Windows\ServiceProfiles\Resto.CashServer.Svc\AppData\Roaming\iiko\CashServer\Logs`
4. **Логи iikoCard** — если проблема с лояльностью.

   * `C:\Windows\ServiceProfiles\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\Logs\iikoCard5-error.log`
   * C:\Windows\ServiceProfiles\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\Logs\iikoCard5-full.log
5. **Файлы настроек:**

   * `C:\3S\Settings.config` — настройки iikoKiosk (3S).
   * `C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.AnSoftPlugin\Resto.Front.Api.AnSoftPlugin.dll.config` — конфиг плагина.
6. **Скриншот настроек торгового предприятия** — чтобы определить, киоск настроен как ГК в отдельной группе или как второстепенная касса.
7. **Логи фр** — если проблема с маркировкой.

* C:\Users\user\AppData\Roaming\ATOL\drivers10\logs\fptr10.log
