# WaiterServer - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/912195677/WaiterServer

Плагин обеспечивает взаимодействие мобильного приложения Waiter с кассовой системой iiko посредством iikoFront API.

Также плагин обеспечивает взаимодействие с подключенными системами лояльности, внешними платежными системами, сайтом push-уведомлений и собственными внешними библиотеками расширений (Add-ons).

Схема взаимодействия модулей:

iikoFront < iikoFront API > плагин (WaiterServer.dll) < http over WiFi/4G > App (Waiter)