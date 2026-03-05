# Работа аппарата с нескольких рабочих мест/кассовых программ — Teletype

Source: https://teletype.in/@poscenter/multi

С ККТ может работать неограниченное число компьютеров.

Проблема в том, что работать все они могут не одновременно по одному интерфейсу. Чтобы подать команду на ККТ, требуется чтобы данный СОМ-порт или IP не был занят другой программой, то есть чтобы другая программа на этом или на остальных ПК была закрыта/не обращалась/разорвала соединение в это время.

Какое решение лучше - зависит от ситуации.

Сводится всё к двум вопросам

*   Насколько сложно подключить еще один интерфейс
*   [Работают ли кассовые программы через Теста Драйвера](/@poscenter/tdlist)

1.Работа через несколько интерфейсов
====================================

Просто подключите ККТ по любым двум или трем интерфейсам ниже. Каждая из программ будет работать по своему выделенному интерфейсу.

*   USB (VCOM) / USB (NCM/RNDIS)
*   RS-232
*   Ethernet (Если есть)
*   WI-FI (Если есть)

ККТ на прошивке D.3 поддерживают работу по USB по двум интерфейсам - VCOM и NCM/RNDIS одновременно

При работе по NCM/RNDIS можно ККТ вывести в подсеть, чтобы любой компьютер из этой же подсети мог подключаться к данной ККТ. Для этого необходимо [настроить мост](/@shtrih-support/ofd#j5kn).

Если компьютеров больше трех, то этот способ не подойдет

2\. Автоматический разрыв связи
-------------------------------

Можно работать с несколькими программами по одному интерфейсу при условии, что кассовые программы поддерживают работу через Драйвер ФР

Актуальную версию Драйвера ФР можно [скачать по ссылке](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%20%D0%9A%D0%9A%D0%A2/%D0%94%D1%80%D0%B0%D0%B9%D0%B2%D0%B5%D1%80%20%D0%9A%D0%9A%D0%A2)

Установите драйвер ФР на всех рабочих местах и активируйте опцию разрыва связи после n секунд отсутствия активности:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcyJ5X49PNnRPbCgnuDuwYIOTy6_CQCPllOcXJ2tmZvKFi2wwAna6Wur9urTnMdXb5A7j271chQIY9ke8KpY_LaIQCGTEWZMAwZNKHHniUhm7t1fqip7PHyzh4XrSkUrTh1YDbPCTdtKq0fDZuK0aYyIwTC?key=NyMBZSsLn9Ta_99QF5qmow)

![](_media/pos_zzf6t.jpg)

Теперь с ККТ может работать неограниченное количество компьютеров, без наличия коллизий связи.

### 3.Работа с помощью Сервер ФР

Старый способ. Стал неэффективен после появления предыдущего.

С конца 2019 года “Сервер ФР” не требует платного ключа для работы.

Если при работе с 1С Сервер ФР выдает ошибки о сбоях оперативной памяти, то следует обновить текущую версию до версии 5.17.909 или новее.

На версии 4.15 Сервер ФР работает быстрее, чем на 5.15 и новее.

Требуется чтобы все программы поддерживали этот способ связи. Это есть в конфигурациях 1С и встречается в некоторых других кассовых программах, которые используют настройки связи с Драйвером ФР.

Запускаем на компьютере, к которому подключена ККТ, Сервер ФР, который устанавливается совместно с Драйвером ФР:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeT8c-Z_tAwdz8p4n_3TDWRsPVRZDT9gz2AuWm7WBzUkQXxdmY0u1_Te-p5t0NbbS9pDWR1GIrSWV5FPXiY2EXrMPROHzwV0rfFUExdciDBDzG5UraDrmfyTy8IBDnpS3_IiHom8fRHfHtwbLAlEd7JJjk?key=yrwFK5s-nMPiAz3xZq9eXA)

![](_media/pos_14t9rj.jpg)

Он запускается в минимизированном виде. Кликаем 2 раза в трее в правом нижнем углу:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXff8jl7y2lZ36VPeleMhPxpXYiW4mP8q_y-vFOYP_b6XsEsbTViTNTx8kcv2JKiyIMONrtoSytTgzf0DXFqWBxpa7M5rypTn3Hlu25JaS8KOSNMzjHC4dmzhafbbiTABHrH6NW4Bj8CCRh8Q1A3edG7KXI?key=yrwFK5s-nMPiAz3xZq9eXA)

![](_media/pos_l3c6mo.jpg)

Ставим галочку "Использовать TCP".

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfgVf51ciIQD-gZg52FSBTheDRVENM12GLnyFujEK5XUgaA7Y3OWzly51ZsEiOPOKqAcNRQWc52QSt7tRgdzRv4dqe8666jKPqPIBaeXW0hudahH0yZVx7b6Nd86w0wZZe1Hw5DIHth5w3Dn9y2HYJKEQTk?key=yrwFK5s-nMPiAz3xZq9eXA)

![](_media/pos_oyepy4.jpg)

Включаем программу в список "автозагрузки":

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcRQsfGBAVFMa0pgDURlP3AHu4bYbmAb_1V65Tk4akIqlcLtCo7EyO-kU-iKOXo0PNNyYgxIH1ajhTRlHLC6yYFtvWDb-Ii_3kVlyMv1_phJIrUX1TKHKQtlJDnuQhn2BdLQJdHIpJ6_VrtlhzyGExtsBc?key=yrwFK5s-nMPiAz3xZq9eXA)

![](_media/pos_2zsva.jpg)

Подключаемся с данного или любого компьютера в сети через TCP (Сервер ФР). Указываем имя или IP адрес компьютера расположенного в сети, к которому подключена ККТ, COM-порт и скорость, на который она подключена, и порт, указанный в Сервере ФР.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcPFsInJNgNBZi68bxF2CZa4CQ9alU17bdvxb36qU5qf0ogcXSG074XRfjzJUiuNOCISBuGooJO4-vkFVXLK05Qq5plxugMH4GS2GDMzP16k-I8CQV3w79NBZvLvD24SfLghKNKGhDQ7nT4Voo7UWplNfM?key=yrwFK5s-nMPiAz3xZq9eXA)

![](_media/pos_hhe14k.jpg)

### 4.Работа через разрыв связи

Если способы выше не подошли, так как программы не используют Драйвер ФР и доступных интерфейсов недостаточно, то есть неудобные, но рабочие способы:

*   Перезагрузить ККТ (выкл/вкл)
*   Переподключить интерфейсный кабель

Если данный вариант не подходит, то необходимо просить разработчиков вашей кассовой программы запрограммировать кассовую программу на посылку команды "Disconnect" для разрыва связи, если ККТ не используется.