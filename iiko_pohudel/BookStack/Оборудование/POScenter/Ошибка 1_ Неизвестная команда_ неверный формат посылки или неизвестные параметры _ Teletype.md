# Ошибка 1. Неизвестная команда, неверный формат посылки или неизвестные параметры — Teletype

Source: https://teletype.in/@poscenter/e1

[Список ошибок и их решение](https://docs.google.com/spreadsheets/d/19Mn5syH70XwFdg6Pe2fhYM17SNHGuOJDvQEQXHxSz54/)

Данную ошибку возвращает ФН и это означает, что ФН находится не в том состоянии фазы жизни или режиме работы чтобы выполнить операцию.

*   **_При регистрации новой ККТ_**

\- Чтобы выполнить регистрацию ККТ, необходимо убедиться,что не открыт фискальный режим:

![](https://img2.teletype.in/files/10/26/10267fe9-bef8-4fe5-bbd9-9885b298d35f.png)

![](_media/pos_y4u6i6.png)

При наличии других состояний ФН ( активирован,архив закрыт)будет возникать данная ошибка.

Если в поле ИНН ОФД установлены нули и не был установлен признак "Автономный режим", также возникает данная ошибка. В этом случае необходимо прописать ИНН, либо установить галочку признака автономного режима.

*   **_При перерегистрации с заменой ФН_**

\- Чтобы выполнить перерегистрацию ККТ с заменой ФН, необходимо убедиться,что не открыт фискальный режим:

![](https://img2.teletype.in/files/10/26/10267fe9-bef8-4fe5-bbd9-9885b298d35f.png)

![](_media/pos_y4u6i6.png)

При наличии других состояний ФН ( активирован,архив закрыт)будет возникать данная ошибка

\- Если в поле ИНН ОФД установлены нули и не был установлен признак "Автономный режим", также возникает данная ошибка. В этом случае необходимо прописать ИНН, либо установить галочку признака автономного режима.

*   **_При перерегистрации без замены ФН_**

\- Чтобы выполнить перерегистрацию ККТ, необходимо убедиться,что не закрыт фискальный режим и ФН активирован:

![](https://img3.teletype.in/files/28/63/2863e43d-b826-4f63-bc5b-dfc04ec5e21b.png)

![](_media/pos_926v39.png)

В противном случае возникает данная ошибка.

\- Если в поле ИНН ОФД установлены нули и не был установлен признак "Автономный режим", также возникает данная ошибка. В этом случае необходимо прописать ИНН, либо установить галочку признака автономного режима

\- Невозможно выполнить перерегистрацию ККТ без замены ФН с изменением ИНН ОФД, не указав, что это "основная причина", а в версиях прошивок С.3 еще и дополнительная:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXderdvJ_Y8XpzFzSuQJRciN2_JIeg3g5xuIhOLfKKefNiWVUPZsMXOXJSEA0dLGC0UTlTX9mDZVhGN8LzNAV0vptmuczF1pSKMLZozRWq0aW9T1ytDPSSw_an_S2ExQBL-EqUiPhPDJA8tRsvIQsD_XF5E?key=zcWg_5IEbcax6sx5jGfCdw)

![](_media/pos_p59i4.jpg)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfsHyGkflSm37Yp3uTnbGctrBEq3wOcPe25XgXgbrtWZrJvUB5hIHwd65ElTEGMKGfX7jStZ1flf69PPDpnoV1NOEk7mczN6xYzvUd1HMKFLoHLssvsXRE5WoecJEwfwsU71ww6yVW__Im6pZFGYzbvOLxF?key=zcWg_5IEbcax6sx5jGfCdw)

![](_media/pos_u7xj9.jpg)

\- При перерегистрации ККТ из автономного режима в онлайн также следует указать в качестве основной причины “Смена ОФД”, а также дополнительные коды (для ФФД 1.2):

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc8j0fs4jiRtaxFgjDcGmsh7dPO_dCXv3jJr5bss4AV2_e46yISifdLu1qK1hPFpFYq1_11YfQ2rAsFaX22TlIuJuMlJAmQl4KUwf6KdKhhUcyZdAC6db9zfWFoue91a7Pg6I1dBtBkz-76gvCmjOqwYHg?key=zcWg_5IEbcax6sx5jGfCdw)

![](_media/pos_pirgoe.jpg)

\- При перерегистрации ККТ из онлайн-режима в автономный режим все уведомления и фискальные документы должны быть отправлены в ОФД.

*   **_При закрытии архива ФН_**

Чтобы закрыть архив ФН, необходимо чтобы был открыт фискальный режим, но не был закрыт:

![](https://img3.teletype.in/files/28/63/2863e43d-b826-4f63-bc5b-dfc04ec5e21b.png)

![](_media/pos_926v39.png)

В противном случае, если ФН еще не активирован или архив уже закрыт, возникает данная ошибка.

*   **_При открытии смены, при пробитии чека, проверке статуса инф. обмена_**

Архив ФН закрыт. Все данные отправлены в ОФД. Замените ФН.

*   **При закрытии смены (Z-отчет)**

Неверное время в часах ККТ. Установите дату и время по последнему ФД

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcoJuLg8cVaYnT0zf3F9nK8ieybqzTDnjpuYC_B_olzeS2jnM2pd5zbBHrqNR12UebEFOMJ1xBZo7oQDCe9tL7irQ5IeQddX_pb0wRBOgqQieqr7mTBi6deET5AMS_YqrrAN3D-A0_tZC6si20cl_3fGXDk?key=zcWg_5IEbcax6sx5jGfCdw)

![](_media/pos_vwnhdo.jpg)