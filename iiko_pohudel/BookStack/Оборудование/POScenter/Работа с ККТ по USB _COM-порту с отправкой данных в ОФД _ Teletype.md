# Работа с ККТ по USB /COM-порту с отправкой данных в ОФД — Teletype

Source: https://teletype.in/@poscenter/tcptocom

Бывают ситуации, что кассовая программа поддерживает работу только по СОМ-порту.

ККТ имеет возможность подключения по USB в режиме VCOM, но отправка данных в ОФД осуществляется только на ФФД 1.05 не самым надежным способом.

Существует возможность эмуляции СОМ-порта в ККТ, работающей по Ethernet, WI-FI, RNDIS, PPP .При этом данные будут отправляться в ОФД.

Скачайте и установите программу:

[TCPtoCOM](https://disk.yandex.ru/d/SZpkKjrTVGUx-g)

Подтвердите английский язык при установке:

![](https://img4.teletype.in/files/34/4d/344d6e66-5de9-48b7-8290-f7e4e745602b.png)

![](_media/pos_hpp2wk.png)

Далее соглашаемся со всеми пунктами по ходу установки программы.

Запускаем:

![](https://img1.teletype.in/files/03/47/0347048c-6639-4a8e-b945-4b18d4b910a9.png)

![](_media/pos_89zbg.png)

Выбираем свободный номер COM-порта,  с которым планируем работу, указываем IP-адрес и порт, по которому осуществляется связь с ККТ:

![](https://img1.teletype.in/files/c3/be/c3bebcae-1746-4fd4-8519-ddf484403bfc.png)

![](_media/pos_bmgko9.png)

Активируем функцию автозапуска при старте компьютера и для удобства включаем исполнение в фоновом режиме:

![](https://img1.teletype.in/files/46/12/46120932-e399-4ef4-bc00-1a1550949fd4.png)

![](_media/pos_xcc9f6.png)

Рекомендуется добавить программу в меню автозагрузки:

![](https://img2.teletype.in/files/9a/55/9a5553e5-bddc-4e76-a5a2-e6844ac84b0b.png)

![](_media/pos_xz3em.png)

Связь с ККТ по СОМ-порту настроена:

![](https://img3.teletype.in/files/6a/f5/6af56729-dfc6-417e-b4da-1f8a4b7c2f02.png)

![](_media/pos_eirhac.png)

Если требуется работа с нескольких компьютеров, то можно запустить Сервер ФР:

![](https://img1.teletype.in/files/cc/ce/ccce4fe3-be2d-4edc-a125-90721765c224.png)

![](_media/pos_u3hjt.png)

В трее:

![](https://img2.teletype.in/files/53/d3/53d3ca79-c7ab-4021-9773-19ee9229bde9.png)

![](_media/pos_hotfce.png)

С указанными параметрами связи любой компьютер в выбранной подсети может работать с ККТ без конфликтов:

![](https://img3.teletype.in/files/e9/2a/e92a7b9a-664a-4e08-ae62-e64b25c7c896.png)

![](_media/pos_83bk6p.png)

Также рекомендуется добавить эту службу в меню автозапуска :

![](https://img2.teletype.in/files/13/22/13229bf0-35ba-412f-9126-06d7de7ed411.png)

![](_media/pos_w04ijp.png)