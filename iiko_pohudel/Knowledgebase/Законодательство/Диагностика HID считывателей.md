---
title: Диагностика HID считывателей
source: https://ru.iiko.help/articles/#!knowledgebase/632
publication: Knowledgebase
---

# Диагностика HID считывателей

Данная статья описывает диагностику проблем со считыванием маркированной продукции во фронте.

Большая часть проблем со сканером заключается в его не верной настройке.

**Убедитесь что установлена актуальная версия iiko, на версиях ниже 8.6, считывание марок происходит не корректно!**

**Должен быть установлен плагин BarcodeParser, если его нет, то переустановить фронт, или взять его из любого фронта той же версии.**

\

Диагностика:

**1.** Необходимо запросить у клиента фото марки.

**2.** Через мобильное приложение, которое умеет считывать datamatrix коды, считываем маркировку. На ios, я использую приложение QRbot, оно и распознает марку, и показывает его оригинал. **Использование приложения Честного знака вам ничем не поможет!**

**3.** Через приложение мы получили марку, например:

0104610011500039215HekYGY8AuiAb**<gs>**93eUrq - где мы видим GS символ в виде <gs>, и код марки.

**4.** Просим клиента просканировать марку во фронте. Запоминаем время.

**5.** Скачиваем приложение rawInput:

Ссылки на скачивание (Один раз потерялись, теперь много зеркал)

[https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing](https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing "https://drive.google.com/file/d/1uGiFiXUvYAkhJ375DA7SCC1338erGyq-/view?usp=sharing")\
<https://drive.google.com/file/d/1tdZfd-ALm79sy2-S0-EfyCXL6xXhO6DU/view?usp=sharing>\
<https://drive.google.com/file/d/1Bke-CZF9LV30Tjw0iSg45_ZM0I6zds3L/view?usp=sharing>\
<https://drive.google.com/file/d/11bYpeWFSXHqp27FgeJbQd6zAQfW-1CFP/view?usp=sharing>\
<https://disk.yandex.ru/d/V-CLs2BUxVss2w>\

**6.** Просим клиента просканировать марку в rawInput, увидим следующее:

![](_media/AD_4nXfyYD07D62bPnGa5om1sphNOcxL5pSMXWc-eSlLPuPesbNMz3UDG3fCTnq4flXNC7ppep7nctrEthDfZ_oth6FoDW65darwPdgwNJJBMdabAJ21iwSxh0Tt71O4442awfh5DBwe7g.png)

**7.** Нам нужна строка снизу:

![](_media/AD_4nXeI-wD6yimNKty7-7K5dVKRTb8uaKFPw2E-IVQQrRnHox-s-lCPnRJUl25ZegNhckUNRHhLcTxTMYnJ8-D4R84v5Vo0cJ2z3are3nShQVM9BKD5_TTR5dk6Wyy-FWRWM3eSrVUy.png)

**8.** Открываем cash-server.log находим по времени сканирования с шага 4 и ищем строчку:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [CommodityMarkEditController:MarkBarcodeScanned] - Mark'ХХХХХХХХХХХХХХХХХХХХХ/jRgFZfE1ts;93Du7S' was read. ``` |

**9.1.** Если дальше идет ошибка ffd 1.2:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [CommodityMarkEditController:CheckFfd12Mark] - CashRegister is not support check mark, ffd12 ``` |

То у ФР в БД фронта не установлено ФФД 1.2 (вне зависимости от настроек в беке).

Необходимо, зайти в настройки ФР в беке, установить ФФД 1.0/1.1, подождать пару минут, изменить на ФФД 1.2. После чего через пару минут проверить на новом заказе.

Кассовую смену можно не закрывать.

**9.2.** Смотрим в логах фронта как фронт принимает марку от сканера, и сравниваем ее с той что в RAWInput.

- Если нет символа GS, то необходимо проверить readerDevicesConfig, как настраивать описано в БЗ 619

**10.** Сравниваем марку с тем что считали из приложения, с той что считали в rawInput, и так же сравниваем с той что указана в логах фронта.

Марка должна полностью совпадать с тем что вы считывали с приложения.

Расшифровки кнопок из RAWinput можно посмотреть тут - <https://learn.microsoft.com/ru-ru/dotnet/api/system.windows.forms.keys?view=windowsdesktop-8.0>

\

Если возникли сложности, то необходимо создать задачу с полным описанием диагностики. А так же добавить в задачу:

- Скриншоты.

- Логи фронта.

- Код который вы считывали в приложении.

- Фото марки.

- БД фронта.

- Дата и время считывания марки.

- Конфиги фронта.
