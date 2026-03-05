#### <span style="background-color: rgb(255, 255, 255); color: rgb(52, 73, 94);">**Текст ошибки:**</span>

<p class="callout danger"><span style="color: rgb(224, 62, 45);">**RabbitMQ: response with Id \[a7b77a4d**</span><span style="color: rgb(224, 62, 45);">**d552-4874-9600-852208cd90cf\] hasn't been received for timeout 30000 ms.**</span></p>

#### <span style="color: rgb(52, 73, 94);">**Симптомы:**</span>

<p class="callout info"><span style="color: rgb(0, 0, 0);">По логам видим строчку: hasn't been received for timeout 30000 ms.</span></p>

<p class="callout info"><span style="color: rgb(0, 0, 0);">В состоянии подключения горят <span style="color: rgb(224, 62, 45);">**красным**</span> ошибки RabbitMQ и iikoCard.</span></p>

#### <span style="color: rgb(52, 73, 94);">**Причины возникновения:**</span>

<p class="callout warning"><span style="color: rgb(0, 0, 0);">Ошибка синхронизации iikoCard и RabbitMQ.</span></p>

#### <span style="color: rgb(45, 194, 107);">**РЕШЕНИЕ:**</span>

<p class="callout success"><span style="color: rgb(0, 0, 0);">Если видим ошибку таймаута, заходим в iikoOffice точки, ищем iikoCard и переподключаем.</span></p>

[![хинкальная.png](_media/CzI7uTVdrdNmWzlA-xinkalnaia.png)](_media/CzI7uTVdrdNmWzlA-xinkalnaia.png)

<p class="callout success">Далее ищем состояние подключения, и нажимаем "Перезапуск очередей".</p>

[![1.png](_media/By0etAXUms8GpLN4-1.png)](_media/By0etAXUms8GpLN4-1.png)

<p class="callout success">**Жмём обновить до победного.**</p>

##### <span style="color: rgb(52, 73, 94);">**Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">Перезапустили очереди RabbitMQ.</p>