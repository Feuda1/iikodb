# Обновление прошивки — Teletype

Source: https://teletype.in/@poscenter/upd

Определение текущего состояния ККТ
----------------------------------

Необходимо определить текущую версию прошивки:

![](https://img3.teletype.in/files/ae/33/ae338969-d4b4-436a-bb45-2764569535c1.png)

![](_media/pos_utui5l.png)

Дату окончания подписки:

![](https://img4.teletype.in/files/72/d4/72d46a22-b3ae-4737-9a03-f577a950fe83.png)

![](_media/pos_odt3p.png)

Модель ККТ:

![](https://img1.teletype.in/files/4f/dd/4fddb181-fe60-4a68-afce-2c34f7f88ad8.png)

![](_media/pos_keyds.png)

Подбор прошивки
---------------

Следует перейди [по ссылке](https://optposcenter.ru/file-storage/folder2644/#ftop) и выбрать версию прошивки, которая была установлена:

![](https://img4.teletype.in/files/72/c3/72c379e9-5f13-4579-a3e5-610427e06007.png)

![](_media/pos_yx96q.png)

На эту ссылку также можно попасть по первой ссылке в поиске в интернете "докштрих",  
перейдя в раздел "База Знаний Центр-К"

По следуюющей ссылке выбрать требуемый Формат Фискальных Данных:

![](https://img1.teletype.in/files/8a/25/8a25d997-f465-40b4-9710-04b29fb3dd5a.png)

![](_media/pos_u2e197.png)

По следующей указать максимальный срок действия подписки:

![](https://img1.teletype.in/files/04/c8/04c863b5-ec34-42f1-80b8-2ddcd59349b8.png)

![](_media/pos_3z9x0k.png)

Далее остается выбрать нужную модель по подсказкам:

![](https://img3.teletype.in/files/a8/66/a866e740-0149-42ac-92f3-ef84ef0b85d2.png)

![](_media/pos_t6uy7q.png)

![](https://img4.teletype.in/files/b2/c7/b2c72249-2d35-4ed4-9561-6110c5c86047.png)

![](_media/pos_wu02om.png)

Прошивка
--------

Скачайте и установите [актуальную версию Драйвера ККТ](https://optposcenter.ru/file-storage/folder2914/#ftop), выберите файл прошивки и выполните автоматическое обновление прошивки:

![](https://img2.teletype.in/files/1f/44/1f44f33c-84d2-45e5-a643-1dbbd61f164c.png)

![](_media/pos_ru7fwu.png)

Если ККТ модели POSCenter-03Ф, Штрих-Нано-Ф или прошивка версии D.3 (MH) , то следует обновлять прошивку через данное меню:

![](https://img4.teletype.in/files/b0/41/b0419757-b520-452d-a08e-115ac8b0a0f0.png)

![](_media/pos_csb4r.png)

Нюансы
------

Ритейл-01ФМ и Ритейл-02Ф могут работать на прошивке версии С.3 на ФФД 1.05. Поэтому рекомендуется проверять и версию ФФД прошивки:

![](https://img4.teletype.in/files/3b/11/3b11d5f9-8a40-4dfa-8b6b-38f414dacf65.png)

![](_media/pos_jy1khe.png)

2 - ФФД 1.05

4 - ФФД 1.2

Если не установлен ФН, то рекомендуется установить таймаут ФН 2 секунды:

![](https://img4.teletype.in/files/f8/99/f8999f77-9e9c-4623-a370-3a7ef14d770e.png)

![](_media/pos_80731h.png)

Ошибки
------

![](https://img3.teletype.in/files/69/82/69828747-7e8d-4d3c-bd55-5c2c0330634a.png)

![](_media/pos_0mwxtu.png)

Следует [установить Драйвер DFU согласно инструкции](/@poscenter/dfu)

В процессе обновления прошивки может возникнуть ошибка связи:

![](https://img2.teletype.in/files/97/16/97164d78-6c60-4bdb-96e3-6c447a090d1c.png)

![](_media/pos_bhdtd.png)

В данном случае нужно проверить состояние ККТ через длинный запрос, что дата и версия прошивки обновилась:

![](https://img1.teletype.in/files/cc/21/cc211b0e-a979-47e1-ad28-3caf8ed391af.png)

![](_media/pos_5fwc8b.png)

Если же возникла ошибка ОЗУ:

![](https://img2.teletype.in/files/56/e6/56e63478-2348-4e5f-b5c0-b2dc25b431d7.png)

![](_media/pos_oxme6.png)

То следует завершить обновление вручную.

Выполните техобнуление и установите текущую дату и время:

![](https://img2.teletype.in/files/53/d2/53d259ab-aed1-4974-ab1a-7f69ec36f46b.png)

![](_media/pos_c4i7t.png)

[Запишите сохраненные таблицы](/@poscenter/tabl#Qqsl). Если таблицы не были сохранены, то их можно открыть здесь:

![](https://img2.teletype.in/files/19/5b/195b57c5-1430-4559-a983-151c09f0833e.png)

![](_media/pos_xjhjn9.png)