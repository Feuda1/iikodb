# Диагностика если ККТ не включается — Teletype

Source: https://teletype.in/@poscenter/diag

Если через 30 секунд после включения ККТ не издает звуковых сигналов (в случае, если фискальный накопитель не установлен), то проверьте слот карты памяти на плате ККТ. При наличии установленной карты памяти-извлеките ее.

Если проблема не решилась, то подключите ККТ по RS232:

![](https://img2.teletype.in/files/58/9c/589c30fb-e35a-4c01-bdbc-c18891c825f7.png)

![](_media/pos_6eo2sj.png)

![](https://img1.teletype.in/files/00/53/0053ec2f-4e78-477e-a7cf-c461659c3cfa.png)

![](_media/pos_62vkvi.png)

Скачайте и установите программу [TeraTerm](https://disk.yandex.ru/d/p9Ty0VB1p9vFUg)

В процессе установки не следует выбирать никаких опций. Просто жмите всегда “Далее”.

Запустите программу:

![](https://img3.teletype.in/files/2c/df/2cdfd23c-1c47-46c2-b5b3-3c53360d6ed3.png)

![](_media/pos_pc36dn.png)

![](https://img2.teletype.in/files/99/cd/99cde755-52e5-4dd2-91f7-2c34168f4162.png)

![](_media/pos_bt4x1k.png)

Укажите необходимый номер сом-порта и скорость - строго :115200:

![](https://img3.teletype.in/files/67/15/6715a06b-06b5-4834-9346-878a784f7a60.png)

![](_media/pos_h30xxx.png)

Сохраните настройки в ini-файл , чтобы при последующих запусках не настраивать параметры соединения.

раз не настраивать снова:

![](https://img4.teletype.in/files/7c/1a/7c1a8448-13ed-4211-adec-c1346a744bb0.png)

![](_media/pos_80r8pt.png)

![](https://img1.teletype.in/files/cb/37/cb37cd6e-e5a3-4340-b7c0-3afa301b2b72.png)

![](_media/pos_9f5zw.png)

Включите питание ККТ и проконтролируйте в терминальном окне передачу логов.

![](https://img4.teletype.in/files/74/3e/743efa6d-a577-4d30-8d9b-40698d18269e.png)

![](_media/pos_o4w3h.png)

Если логи идут, то попробуйте обновить файл загрузчика ККТ.

Для этого выключите ККТ, а затем выберите файл загрузчика:

![](https://img3.teletype.in/files/2b/2b/2b2b89f9-1fdc-4486-9ba8-f5e60d7e8436.png)

![](_media/pos_ba4trg.png)

На экране появится полоса прогресса загрузки:

![](https://img1.teletype.in/files/0c/2b/0c2b9a09-b2fb-4144-b3ce-08ea502d3173.png)

![](_media/pos_di5q1.png)

Включаем ККТ. Ожидаем окончания загрузки файла и сохраняем скриншот результатов для будущего анализа техподдержкой:

![](https://img3.teletype.in/files/e8/85/e8851e8f-afbe-4db2-86c5-8b394e5e9a19.png)

![](_media/pos_sfj1i.png)

Если логи не идут, то проверьте интерфейсный кабель "прозвонкой" или с другой заведомо исправной ККТ

Если кабель исправен, то переходим к следующему шагу.

**Только для микроконтроллеров NXP на прошивках C.1 и C.3!**

Скачайте и установите программу [FlashMagic](https://disk.yandex.ru/d/OxQ0x8DYNs5PsQ)

В поле выбора чипа выберите LPC 1778, номер сом- порта и скорость соединения: 57600

![](https://img3.teletype.in/files/65/10/6510c142-04b6-484b-88b9-947721a5bc59.png)

![](_media/pos_egjh1.png)

Проверяем наличие связи:

ISP - Read Device Signature.

![](https://img3.teletype.in/files/6e/9a/6e9a8f8a-3ed4-4149-b00e-62e1e51631fb.png)

![](_media/pos_im39wp.png)

При отсутствии связи - сообщение вида:

![](https://img4.teletype.in/files/33/32/333258fc-9dbf-418c-93fb-86898136cc94.png)

![](_media/pos_orr7h.png)

При наличии связи - сообщение вида:

![](https://img1.teletype.in/files/c6/79/c679df2c-1057-44fa-b29e-f71d047c3e64.png)

![](_media/pos_0ms836.png)

Если связи нет, то проблема может быть связана:

\-с блоком питания (нет индикации)

\-с цепями питания на основной плате

\-с микросхемой ПЗУ

\- с USB-СОМ конвертором

Если связь есть-обратитесь в техническую поддержку на support@poscenter.ru