# POSCenter-03ФМ — Teletype

Source: https://teletype.in/@poscenter/03fm

*   [Материалы](/@poscenter/03fm#thXd)
*   [Обновление прошивки](/@poscenter/03fm#0pn1)
*   [Техобнуление](/@poscenter/03fm#ye0h)
*   [Точка доступа](/@poscenter/03fm#obqu)
*   [Установка драйвера Windows 7](/@poscenter/03fm#JJJb)
*   [Частые вопросы](/@poscenter/03fm#XW0d)
*   [Poscenter-03ФМ не печатает чеки, хотя печать не отключена](/@poscenter/03fm#LKUj)
*   [При закрытии смены возникает ошибка "24 часа кончились"](/@poscenter/03fm#zaBP)
*   [После обновления прошивки печатает полосами](/@poscenter/03fm#fnVc)

Материалы
---------

[Инструкция по эксплуатации](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F_%D0%9A%D0%9A%D0%A2/05.Poscenter-03%D0%A4)

[Паспорт](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F_%D0%9A%D0%9A%D0%A2/05.Poscenter-03%D0%A4)

[Руководство по настройке](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F_%D0%9A%D0%9A%D0%A2/05.Poscenter-03%D0%A4)

Обновление прошивки
-------------------

Для обновления прошивки потребуется установить [актуальную версию Драйвера ККТ](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D1%80%D0%B0%D0%B9%D0%B2%D0%B5%D1%80_%D0%9A%D0%9A%D0%A2), скачать оригинальную прошивку [по ссылке](https://optposcenter.ru/file-storage/folder3164/#ftop). Данная прошивка предназначена исключительно для POSCenter-03ФМ и несовместима с другими моделями ККТ.

Следует установить связь по TCP (RNDIS, NCM, Ethernet, WI-FI) и прошить через данное меню:

![](https://img4.teletype.in/files/3a/13/3a1371a5-9d46-4fd6-9f38-5074bd4b3c40.png)

![](_media/pos_iqke47.png)

Можно и другим способом, но обновление будет значительно дольше по времени

Карту памяти для прошивки устанавливать не нужно!

![](https://img4.teletype.in/files/b2/a7/b2a769fc-14ae-4bb3-8ada-eb6c089f7abe.png)

![](_media/pos_3k9skf.png)

Техобнуление
------------

Техобнуление **не выполняется для сброса настроек** - для этого достаточно сбросить значения таблиц:

![](https://img2.teletype.in/files/d5/95/d595703c-590d-49c2-8054-07ced9e32136.png)

![](_media/pos_ps7d1m.png)

Техобнуление **не выполняется** **если** при закрытии смены **возникает ошибка "24 часа кончились"**. Для этого достаточно установить дату и время последнего документа в ФН:

![](https://img3.teletype.in/files/ed/6b/ed6b144d-e033-4af8-9723-41f6186a44e8.png)

![](_media/pos_0881g.png)

**Техобнуление не выполняется для синхронизации состояния смен** когда в ККТ смена открыта, а в ФН закрыта.

Для этого достаточно обновить прошивку до [актуальной.](https://optposcenter.ru/file-storage/file3176/)

Техобнуление надо делать когда каким-то образом ККТ вошла в режим  
7, Разрешение изменения положения десятичной точки

![](https://img1.teletype.in/files/ce/12/ce126692-51b8-4b72-80e8-d3ab7368fedc.png)

![](_media/pos_6ceih.png)

Техобнуление можно выполнить через замыкание контактов.

Для этого необходимо

\- [сохранить таблицы](/@poscenter/tabl)

\- отключить блок питания

\- извлечь ФН

\-отключить интерфейсный кабель

\- замкнуть пинцетом или отверткой на 5 секунд контакты XP7:

\- замкнуть пинцетом или отверткой на 5 секунд два контакта:

![](https://img1.teletype.in/files/c4/a2/c4a259af-33e5-4129-9ff3-d49f20ddd816.png)

![](_media/pos_yoe6es.png)

После этого установить ФН, подключить интерфейсный кабель, включить ККТ, выполнить техобнуление, установить текущие дату и время, [записать таблицы](/@poscenter/tabl#Qqsl):

![](https://img2.teletype.in/files/52/78/52787110-139e-4adb-807e-1e0f1aaf3405.png)

![](_media/pos_92xcbq.png)

Точка доступа
-------------

Poscenter-03ФМ можно подключить по Ethernet и активировать Wi-Fi точку доступа ( Ad-hoc), установив в таблице 21 поле 6 значение 3

Установка драйвера Windows 7
----------------------------

Файлы интерфейсных драйверов входят в состав дистрибутива Драйвера ККТ. Но при установке необходимо подтвердить их копирование. Для этого на очередном шаге установки Драйвера ККТ следует активировать галочку "Драйверы USB":

![](https://img4.teletype.in/files/b0/ee/b0eea9ce-262c-44a3-97c3-e6755580902e.png)

![](_media/pos_datpqo.png)

При установке активируйте также галочку "Всегда доверять программному обеспечению.." и далее кнопка "Установить":

![](https://img2.teletype.in/files/59/a6/59a6b28f-1424-41bb-a5f6-fe5789ddfde0.png)

![](_media/pos_4pqhet.png)

Перейти в "Диспетчер устройств":

![](https://img1.teletype.in/files/03/e9/03e9a228-5ba8-4173-a5c2-4312cdd2091b.png)

![](_media/pos_fgv3ij.png)

![](https://img2.teletype.in/files/58/9c/589ce292-3c60-4cf5-a7cf-c759cea387f2.png)

![](_media/pos_vt5dzp.png)

В закладке "Другие устройства" найти неопознанные устройства POSCenter NCM или VCP.

![](https://img1.teletype.in/files/c1/cc/c1cc4259-aa69-4621-ae66-70ae669ca35d.png)

![](_media/pos_dbf74.png)

Начнем с NCM. Правой кнопкой - "Обновить драйверы"

![](https://img3.teletype.in/files/63/f5/63f5dd55-a4fa-475d-a97a-10db629c261e.png)

![](_media/pos_7jl1uo.png)

Выполнить поиск драйверов на этом устройстве

![](https://img3.teletype.in/files/61/f8/61f84da6-a514-4ae9-b248-6a56062bb5c6.png)

![](_media/pos_2gsnrd.png)

Выбрать драйвер из списка уже установленных драйверов:

![](https://img2.teletype.in/files/dd/0a/dd0a33ca-a52f-419a-b4c3-ac124459716c.png)

![](_media/pos_uvhqh.png)

Показать все устройства

![](https://img2.teletype.in/files/98/ed/98edfe56-38ab-4208-b74b-51bcbd89f659.png)

![](_media/pos_desp4d.png)

Установка с диска

![](https://img3.teletype.in/files/67/d3/67d30ed9-6226-49f4-aac2-8d014f1cfa35.png)

![](_media/pos_8lr728.png)

Драйвер для NCM лежит в папке

C:\\Program Files (x86)\\Poscenter\\DrvKKT\\Bin\\Drivers\\ncm\_driver\_win7

![](https://img3.teletype.in/files/e3/36/e33611f9-03da-489c-9d0a-83f9b2c6ceb6.png)

![](_media/pos_j066bb.png)

![](https://img1.teletype.in/files/44/10/44105028-69e1-426e-a718-3ed163f44a8a.png)

![](_media/pos_ccvsc.png)

Драйвер для VCP лежит впапке

C:\\Program Files (x86)\\Poscenter\\DrvKKT\\Bin\\Drivers\\usb\_drivers

![](https://img1.teletype.in/files/88/91/88910b79-ad2d-472d-b4e7-a4b03c286350.png)

![](_media/pos_1poefo.png)

![](https://img4.teletype.in/files/fc/76/fc769b9b-ec54-47b7-b67f-c38af3865515.png)

![](_media/pos_9e998j.png)

Подтвердить:

![](https://img1.teletype.in/files/03/75/0375a5fc-a7ec-49db-a5fa-54ea2c2025e5.png)

![](_media/pos_hvsoam.png)

Частые вопросы
--------------

### Poscenter-03ФМ не печатает чеки, хотя печать не отключена

Не подключен блок питания или в розетке отсутствует 220V. С подключением по интерфейсу USB энергии хватает для работы системной платы ККТ, но недостаточно для работы принтера.

### При закрытии смены возникает ошибка "24 часа кончились"

Если просрочить закрытие смены на 7 дней (настройка по умолчанию), то в целях предотвращения установки неправильной даты закрытие смены блокируется с подобным уведомлением об ошибке.

Для устранения необходимо подать команду на установку даты и времени по последнему ФД:

![](https://img3.teletype.in/files/ed/6b/ed6b144d-e033-4af8-9723-41f6186a44e8.png)

![](_media/pos_0881g.png)

Для изменения количества дней, спустя которые касса блокируется, необходимо скорректировать значение в таблице 18 поле 24

![](https://img3.teletype.in/files/ad/15/ad1593fd-9947-4d3e-a352-a8c5908e1a1c.png)

![](_media/pos_7o0q8.png)

### После обновления прошивки печатает полосами

![](https://img3.teletype.in/files/a8/07/a8070726-4c57-45df-a882-b6b0c58b3a44.png)

![](_media/pos_qjt13.png)

Следует обновить прошивку до [актуальной](https://optposcenter.ru/file-storage/file3176/).