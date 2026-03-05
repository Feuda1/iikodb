#### <span style="color: rgb(52, 73, 94);">**Текст ошибки:**</span>

<p class="callout danger">WARN \[19\] - Невозможно сериализовать интерфейс DualConnector.ISAPacket.</p>

#### <span style="color: rgb(52, 73, 94);">**Симптомы:**</span>

<p class="callout info">На терминале клиент видит ошибку OperationIsInterrupted.</p>

![](_media/VrN3gPgwId8x8Udl-embedded-image-gnbezwk5.png)

<p class="callout info">**В логах наблюдаем такую ошибку:**</p>

![](_media/1pW54uAeg2QtL0lX-embedded-image-meu9p6uj.png)

#### <span style="color: rgb(52, 73, 94);">**Причины возникновения:**</span>

<p class="callout warning">Некорректное закрытие предыдущей КС, Не было связи с Банком, Не было Интернета.</p>

#### <span style="color: rgb(52, 73, 94);">**РЕШЕНИЕ:**</span>

[![image.png](_media/xahTnM4Y8jy75Ox0-image.png)](_media/xahTnM4Y8jy75Ox0-image.png)

<p class="callout success">1) Проверка соединения, если ошибок нет, то:</p>

<p class="callout success">2) Сверка Итогов.</p>

##### <span style="color: rgb(52, 73, 94);">**Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">Здравствуйте, прошу сделать сверку итогов банка через функционал iikoFront Дополнения/Dual Connector: сверка.</p>