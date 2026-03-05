# Установка модуля WI-FI — Teletype

Source: https://teletype.in/@poscenter/wifi

*   [Подготовка](/@poscenter/wifi#QmTO)
*   [Распиновка для Ритейл-01ФМ и Ритейл-01ФМ(У)](/@poscenter/wifi#M0n1)
*   [Установка модуля](/@poscenter/wifi#IILb)
*   [Ритейл-01ФМ](/@poscenter/wifi#jqUX)
*   [Ритейл-02Ф](/@poscenter/wifi#ISpx)
*   [Прошивка модуля](/@poscenter/wifi#0ylT)

Подготовка
----------

Приобрести модуль WI-FI для Ритейл-01Ф/ФМ, Ритейл-01ФМ(У), Ритейл-02Ф, Ритейл-02Ф(У), POSCenter-02Ф можно через [партнеров PОSCenter](https://pos-center.ru/service/?atype=akkm)

![](https://img1.teletype.in/files/c6/c8/c6c88451-436b-41ef-8317-26028d1ccdde.png)

![](_media/pos_hsf0om.png)

Артикул 126840 - модуль WI-FI с распиновкой под Ритейл-02Ф и POSCenter-02Ф, которую можно переделать под Ритейл-01ФМ и Ритейл-01ФМ(У). 6 контактов на другом конце шлейфа.

![](https://img4.teletype.in/files/79/30/793089fe-b29f-42ac-bf39-3de0f04500cf.png)

![](_media/pos_8k52a.png)

Артикул 4864 - тот же модуль WI-FI с распиноакой под Ритейл-02Ф(У). 5 контактов на другом конце шлейфа .

### Распиновка для Ритейл-01ФМ и Ритейл-01ФМ(У)

Для данных ККТ распиновку необходимо переделать:

![](https://img3.teletype.in/files/af/ff/afffa61c-2228-475e-a1d7-c3ae3248ba14.png)

![](_media/pos_dnx17c.png)

![](https://img3.teletype.in/files/e9/c9/e9c946cb-2df6-4c43-b563-4fb7f0051df8.png)

![](_media/pos_i89egm.png)

Установка модуля
----------------

### Ритейл-01ФМ

Модуль подключается через разъем XP2:

![](https://img2.teletype.in/files/d3/88/d3886e0f-335b-47c5-b01d-08832aaa2e2a.png)

![](_media/pos_ejm9a7.png)

![](https://img2.teletype.in/files/1a/ea/1aea036e-3aa9-415e-8fae-1391bafeed90.png)

![](_media/pos_ip1hgc.png)

![](https://img2.teletype.in/files/1a/23/1a23e842-45dd-4e5f-9e8a-800a93a16383.png)

![](_media/pos_jpwxgv.png)

### Ритейл-02Ф

Расположение модуля:

![](https://img2.teletype.in/files/df/53/df5371bf-93c8-4e06-b9a2-141f5054819e.png)

![](_media/pos_gqux04.png)

Прошивка модуля
---------------

Модуль часто поставляется без прошивки.

Переводим ККТ в режим работы VCOM по USB. Запоминаем номер СОМ-порта, через который он работает:

![](https://img4.teletype.in/files/3e/71/3e712086-8f65-4073-a4c2-06ce081853b7.png)

![](_media/pos_nxyn16.png)

Указываем данный номер сом-порта в программе для прошивки.

Подключаем модуль WI-FI, замыкаем перемычку XP2 на модуле Wi-Fi:

![](https://img4.teletype.in/files/b2/95/b295ee1b-5ce0-4544-b909-4a9e5257640d.png)

![](_media/pos_wza8o.png)

Включаем ККТ. Подаем команду нижнего уровня:

FE FB 00 00 00 00

![](https://img4.teletype.in/files/36/35/3635c47a-33fc-447c-afd5-90312eb4f13b.png)

![](_media/pos_jocmk9.png)

С ККТ пропадет связь через Драйвер ККТ, но COM-порт останется активным.

[Скачиваем программу для прошивки, прошивку и инструкцию.](https://optposcenter.ru/file-storage/file3134/)

Запускаем программу, указываем место разархивации файлов прошивки, указываем номер СОМ-порта и нажимаем Start

![](https://img2.teletype.in/files/d0/30/d0300b09-9bd7-4296-9fc0-b2be8383e943.png)

![](_media/pos_h51v67.png)

Обновляем модуль WI-FI. После обновления выключаем ККТ. Размыкаем перемычку.