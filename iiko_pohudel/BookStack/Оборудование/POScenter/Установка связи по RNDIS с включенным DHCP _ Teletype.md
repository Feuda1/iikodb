# Установка связи по RNDIS с включенным DHCP — Teletype

Source: https://teletype.in/@poscenter/rndis_dhcp

Бывают ситуации, когда при включении RNDIS забыли отключить DHCP:

![](https://img4.teletype.in/files/b6/cd/b6cd3106-84c5-41cb-b617-00ef6b607931.png)

![](_media/pos_r780g.png)

![](https://img3.teletype.in/files/a6/35/a6359b1e-1ea2-45d8-8d47-c033df70f585.png)

![](_media/pos_o3pd9v.png)

Возможный вариант: [сбросить настройки подключения](/@poscenter/reset) через кнопку промотки с открытой крышкой ККТ при включении. Данный вариант нереализуем при наличии устаревшей прошивки и отсутствии сотрудника в месте установки ККТ.

В данном случае необходимо отключить брандмауер Windows, обеспечить сетевой траффик Интернет на адаптер RNDIS и выполнить поиск ККТ по TCP по следующим шагам:

Для отключения брандмауера Windows вызываем командную строку комбинацией:

![](https://img1.teletype.in/files/0d/9d/0d9daef1-06f8-4f58-9fbe-76116627d4a5.png)

![](_media/pos_n8pgw.png)

Вводим в поле: firewall.cpl

![](https://img3.teletype.in/files/ad/b1/adb193b8-07e5-4ba7-96dd-6ed8bc87fff0.png)

![](_media/pos_20fdox.png)

Отключаем брандмауер Windows:

![](https://img2.teletype.in/files/d5/cf/d5cfb29f-ec08-4707-8640-46055425b1c1.png)

![](_media/pos_tn3hxu.png)

Переходим в панель в “Сетевые подключения” нажимаем комбинации \[Win\] + \[R\]:

![](https://img1.teletype.in/files/0d/9d/0d9daef1-06f8-4f58-9fbe-76116627d4a5.png)

![](_media/pos_n8pgw.png)

В окне набираем ncpa.cpl

![](https://img3.teletype.in/files/23/c3/23c3df7f-bc31-4e54-b10d-bbe172bce900.png)

![](_media/pos_8s3s2i.png)

Необходимо в свойствах адаптера WI-FI или Ethernet настроить сетевой траффик Интернет на адаптер RNDIS. Найдите адаптер отличный по названию от “Remote NDIS based Internet Sharing Device” и не содержит в иконке знак "крестик":

![](https://img2.teletype.in/files/5f/e3/5fe3600e-4f4f-4c2e-b256-2eea1678ba3d.png)

![](_media/pos_obp3h.png)

Кликните по нему правой кнопкой мыши, зайдите в “Свойства”. Во вкладке “Доступ” установите галочку “Разрешить другим пользователям…” и выберите название, которое у адаптера “Remote NDIS...”. Если адаптеров мало, то выбирать ничего не потребуется, просто поставить галочку.

![](https://img1.teletype.in/files/cd/0d/cd0d43d2-e03c-4aa0-bd9b-2b3fbeb96039.png)

![](_media/pos_8wphsji.png)

Выполнить поиск по TCP. Для поиска может потребоваться несколько минут:

![](https://img3.teletype.in/files/e5/9b/e59b5f4b-1f1e-409d-af9e-aa74a20b7617.png)

![](_media/pos_9eehrs.png)

Частые вопросы
--------------

### Что делать если при поиске не удалось обнаружить ККТ?

Необходимо открыть адаптер RNDIS и проверить параметры в "Сведениях" адаптера RNDIS:

![](https://img2.teletype.in/files/51/3a/513ae011-e9e3-466a-8d52-8a654b32784e.png)

![](_media/pos_x2qfmu.png)

В случае,когда там обнаруживается какой-то случайный IP:

![](https://img3.teletype.in/files/25/95/2595933b-6120-4539-835f-5ceda1a31bab.png)

![](_media/pos_f9mufa.png)

Необходимо зайти в реестр Windows:

![](https://img3.teletype.in/files/6a/c4/6ac4ecf0-c195-45d6-b316-146e4a1cc884.png)

![](_media/pos_scgdg.png)

Скопировать и вставить в "Проводник" путь к ветке:

HKEY\_LOCAL\_MACHINE\\System\\CurrentControlSet\\Services\\SharedAccess\\Parameters

далее настроить ScopeAddress и StandaloneDHCPAddress на 192.168.137.2

![](https://img3.teletype.in/files/2b/cb/2bcb7374-e96b-42de-9e9b-8ecf6b33474c.png)

![](_media/pos_j3wrec.png)

После этого перезагрузить "раздачу" Интернет на адаптер RNDIS, убрав галочку с подтверждением действия через "ОК" и установив галочку повторно:

![](https://img1.teletype.in/files/83/7f/837f659b-10de-413e-be7a-449ae42551ca.png)

![](_media/pos_e0j3te.png)