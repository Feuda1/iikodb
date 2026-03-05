---
title: Frontdesk24 (Shelter Cloud)
source: https://ru.iiko.help/articles/special-iiko/frontdesk24-shelter-cloud
publication: Специальные решения iiko
---

# Frontdesk24 (Shelter Cloud)

Интеграция с системой управления отелем Frontdesk24 (Shelter Cloud)
===================================================================

Описание
--------

В iiko можно настроить взаимодействие с системой управления отелем Frontdesk24, разработанной компанией Shelter.

Frontdesk24 - облачная система управления отелем с поддержкой периферийного оборудования, менеджером каналов, модулем бронирования для сайта отеля и широким набором интеграций со сторонними системами.

Frontdesk24 может работать в связке с iiko, добавляя возможность закрыть заказ в iiko, сделав начисление на номер в отеле, чтобы гость мог при выезде оплатить начисления из ресторана.

Из Frontdesk24 в iiko передается информация о том, заселен ли указанный номер, из iiko обратно - информация о начислении гостя в ресторане.

Заказы в iiko можно закрыть только на проживающих гостей. При попытке закрыть заказ на незаселенный номер, пользователь получит сообщение об ошибке.

Установка и настройка
---------------------

Для установки плагина в отеле нужно:

1. Приобрести в iiko лицензию на модуль подключения внешних платежей iikoPMS Integration (21016318)
2. Получить в техподдержке Frontdesk24 (support@shelter.ru) и установить плагин интеграции Frontdesk24 и iiko.

Плагин для своей работы требует наличия интернета. При работе плагин обращается к адресу <https://pms.frontdesk24.ru/iiko/payments>.

Шаг 1.  Установите плагин

В папке плагинов iikoFront (обычно C:\Program Files\iiko\iikoRMS\Front.Net\Plugins ) создать подпапку Frontdesk24.iikoPlugin.Payment. В неё положить все файлы из архива с плагином.

Шаг 2. Проверьте корректность установки плагина

После этого нужно запустить iikoFront, чтобы он загрузил список плагинов. Для проверки корректности загрузки плагина откройте файл лога %appdata%\iiko\CashServer\Logs\plugin-Frontdesk24.iikoPlugin.Payment.txt и проверьте, что в нем есть строка “Instance of “Frontdesk24.iikoPlugin.Payment.SamplePaymentPlugin” created”.

Если iikoFront стартовал нормально и запись файле лога присутствует, iikoFront можно закрыть.

Шаг 3. Создайте новый тип оплаты

Открыть iikoOffice, в меню найти пункт "Типы оплат" и добавить новый тип оплат “Оплата при выезде из отеля”, выбрать тип “Внешний тип оплаты” и убедиться, что в поле “Безналичный тип” видно название плагина. 

![image-1652789336510.png](https://lh6.googleusercontent.com/DwKaGqZ3LDTdazWBZqzzj0X6UZgZTEVWSPCsmmKpIsEw1yOSBdYu2s2S9Wk28SU-5vUWSX6ui5hWx778IhdOLoYSyKmGsgsVZyCooNFBNqDJOgzNnNnuwzgDB1oEwhK5NZbabGnFwv_5sxgdSg)

Как оплатить заказ на номер
---------------------------

Для того, чтобы закрыть заказ на номер в отеле, нужно в экране “Касса” выбрать безналичный тип оплаты

![](https://lh5.googleusercontent.com/BmmFI0sMqmpyFnpN9Exb7JneH1oU9lu7vyygC7OXqaY6-jwHIb67EgYzdpW5Gp9AE78wyLxJe-l-RinfD1SRuGFf5iQxjitTe_U9bBDwPWL9XCgcPD7FiRfNA9pfkUSqOujfg1TERvGkkpte2w)

После этого можно снова открыть iikoFront и при закрытии заказа появится новый вариант оплаты - безналичный. Если его выбрать, то будет запрошен номер комнаты, на который нужно начислить заказ. Если внесено несколько типов безналичных оплат, то нужно выбрать нужный:

![](https://lh5.googleusercontent.com/VALsslkh1w7ADc2mgqQAgz2gF27qujoMdejX7puvILO84rZY3F8GewnYG-JPCpSWPG9sE0Rce37PKw37ueGw0VSBJl4GPx138Rv7dpZk0T2SlVE9bVbPOSeq6jdEZzp9Jgq4Tv0I4lrVIdENxw)

![](https://lh3.googleusercontent.com/BdmEUOEIrcQBed9XVpcZsrDNxE_vwnGXOVM6Sp_KNnMWkziZhIPZgzPCJMSuyuR5jXw3VdDFMIc_Fqi_dC5bXPFbXlSEOaxszT0R6hvLwzOEG9-QFnwZQqIY2zwYuT6IeUYvola_7zCxJgZdSA) При этом произойдёт проверка, что номер заселён. 

![](https://lh6.googleusercontent.com/y5rI3upyLYELdVH6yThQkCqBLEMcnK6pnljV1QmE8Gq-RBCuoWQ9XLlrC4QBAg3C51yqzpgvXa-E4aszd4C2C9RkPVj7i4EoDtO5o8Zth2c_ywwz05uSYiPO_wa_5t6XWhnq4BTWfGbgBZ70jg)Если в указанной комнате нет заселённого бронирования - заказ не закроется.

![](https://lh3.googleusercontent.com/aDG2_5tO36IIp68FVTnJxJUuCue8m0VsUNyUPHYKo3IqTcWWVPwVZUfMsEBz86DVgRIP-oeyCbOtULyog7I7lNVnKzd2cmTabPhB0Sh7qyqvHSLn1fPrznZ0OkyHs9eeFBRFA4-JaBK1sDcILg)

Если в указанном номере есть проживающие, то заказ в iiko закроется и в Frontdesk24 в этом бронировании создастся начисление на сумму заказа в iiko, которое можно оплатить при выезде.

![](https://lh3.googleusercontent.com/TsyU04EEo02kcpDo9Gln-PxDIscd9H30k_vYjGzA8PN0-9V_GY_zFlBxPpUgPf4c7Nu2Bi2qR3mPzo7ZaJotk26DXl7PQn3YLm4QWs0i72VInV3LwpKL4CaBGJ6vn2Zg4sKRCv3DcBI6pEoaXA)

После закрытия заказа - в Frontdesk24 будет создано начисление:

![](https://lh3.googleusercontent.com/h0NIsnDSI6l8M-VHL5Wim81baJZl421cWAbILIFKk33dyBTstAoiUqDdjktGn3z7Qh8cdHCcVZGYEeDIU4o_bDjlxF0P03ALuZ_ctRVBF7Gr9RjQP5__Pr8QuIrytF2jHPeKVy_ucd8DuicKLg)

Пример работы показан в видео: <https://www.youtube.com/watch?v=CLdtboRyvBo&ab_channel=Frontdesk24>

