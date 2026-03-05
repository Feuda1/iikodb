# Переходники RS-232 на USB — Teletype

Source: https://teletype.in/@poscenter/232

Все переходники RS-232 на USB делятся на 2 типа:

*   UART
*   Serial

При внешней схожести они используют разные уровни сигналов.

UART
----

Через UART можно подключиться к Устройству модернизации (УМ):

![](https://img2.teletype.in/files/d8/4d/d84de1f6-8ebf-49f3-b500-49963200e1da.png)

![](_media/pos_gwb00d.png)

Также можно подключиться к ФН через интерфейс UART:

![](https://img3.teletype.in/files/e5/77/e57738ce-c2b1-4dce-a4ab-70c12fcec82c.png)

![](_media/pos_28umj.png)

SERIAL
------

Через версию преобразователя Serial можно подключиться к ККТ:

![](https://img1.teletype.in/files/43/bf/43bfc212-9a9a-400e-a8a2-a40719c468f4.png)

![](_media/pos_une3v7.png)

![](https://img4.teletype.in/files/fd/e0/fde0eb69-ddde-429d-84f6-d9931b9857b7.png)

![](_media/pos_pfwhgs.png)

Также к ФН через интерфейс Serial:

![](https://img1.teletype.in/files/c0/0d/c00d4c29-2100-4422-bb02-c20364329400.png)

![](_media/pos_tiv2x7.png)

Частые вопросы
--------------

### Как отличить один переходник от другого?

В свойствах панели " Диспетчер устройств" отличить переходники невозможно - они могут использовать идентичные типы микросхем.

Можно отличить визуально:

В реализации UART на плате присутствует только один микроконтроллер:

![](https://img3.teletype.in/files/2b/06/2b064a25-8469-4fd9-bd3f-838aa6a72ef3.png)

![](_media/pos_38nssn.png)

В реализации Serial на плате присутствуют два микроконтроллера. Один из них идентичен UART, второй для преобразования уровня сигналов в Serial:

![](https://img1.teletype.in/files/c8/52/c852d67c-0359-49ee-a09f-8585875660d8.png)

![](_media/pos_v7shhk.png)

![](https://img1.teletype.in/files/4a/c2/4ac2eff6-fa9a-44eb-a074-0634e79405b2.png)

![](_media/pos_4voy2l.png)