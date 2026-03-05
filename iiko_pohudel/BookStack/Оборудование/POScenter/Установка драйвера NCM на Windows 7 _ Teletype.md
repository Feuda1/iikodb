# Установка драйвера NCM на Windows 7 — Teletype

Source: https://teletype.in/@poscenter/ncm

Файлы интерфейсных драйверов входят в состав дистрибутива Драйвера ККТ. Но при установке необходимо подтвердить их копирование. Для этого на очередном шаге установки Драйвера ККТ следует активировать галочку "Драйверы USB":

![](https://img4.teletype.in/files/b0/ee/b0eea9ce-262c-44a3-97c3-e6755580902e.png)

![](_media/pos_5jg0dh.png)

При установке активируйте также галочку "Всегда доверять программному обеспечению.." и далее кнопка "Установить":

![](https://img2.teletype.in/files/59/a6/59a6b28f-1424-41bb-a5f6-fe5789ddfde0.png)

![](_media/pos_nqomr4.png)

Перейти в "Диспетчер устройств":

![](https://img1.teletype.in/files/03/e9/03e9a228-5ba8-4173-a5c2-4312cdd2091b.png)

![](_media/pos_7yax84.png)

![](https://img2.teletype.in/files/58/9c/589ce292-3c60-4cf5-a7cf-c759cea387f2.png)

![](_media/pos_n1ajg.png)

В закладке "Другие устройства" найти неопознанные устройства POSCenter NCM или VCP, и произвести обновление драйверов (правая кнопка мыши) "Обновить драйверы":

![](https://img2.teletype.in/files/d6/70/d670c2fd-3182-447e-bcf5-99770ef536b8.png)

![](_media/pos_dfb7b8.png)

Выбрать опцию "Выполнить поиск драйверов на этом компьютере":

![](https://img3.teletype.in/files/2a/67/2a67e71e-52fe-4fe7-bf20-48ab5a2b05df.png)

![](_media/pos_55qhuk.png)

Выбрать опцию "Выбрать драйвер из списка уже установленных драйверов":

![](https://img4.teletype.in/files/3a/30/3a30b556-92ae-4f54-b6b7-77ef6e0add9f.png)

![](_media/pos_tx68nv.png)

Ничего не выбирая, оставляя активным поле "Показать все устройства", нажать "Далее":

![](https://img2.teletype.in/files/d4/99/d49975c9-e00b-4983-894b-678b012f66ca.png)

![](_media/pos_pyjuqu.png)

Указать путь к папке с файлами драйверов, которые находятся в директории:

C:\\Program Files (x86)\\Poscenter\\DrvKKT\\Bin\\Drivers

![](https://img4.teletype.in/files/7c/26/7c26c146-fd5f-4d62-9a80-bfb19e385048.png)

![](_media/pos_vn5f9s.png)

Для POSCenter NCM указываем любой inf файл в папке ncm\_driver\_win7

Для остальных устройств любой inf файл отображаемый FR USB\_Serial в папке usb\_drivers:

![](https://img2.teletype.in/files/d0/49/d0494a58-5b5a-4eee-be0e-a3cca02e7d18.png)

![](_media/pos_ikabnf.png)

![](https://img3.teletype.in/files/aa/19/aa19d22a-47a3-4409-9ffa-da40d944f555.png)

![](_media/pos_5xzwz8.png)

Подтверждаем все сообщения, всплывающие в процессе установки:

![](https://img3.teletype.in/files/61/97/61971d2b-3f26-4e75-a0b8-8f3e21a48672.png)

![](_media/pos_puhtuc.png)

Драйвер установлен:

![](https://img1.teletype.in/files/0a/c1/0ac1bdf9-bcaf-4b12-8479-c9d995f90a66.png)

![](_media/pos_25x0bp.png)