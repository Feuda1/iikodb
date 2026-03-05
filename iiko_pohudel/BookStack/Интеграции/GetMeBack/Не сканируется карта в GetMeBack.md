#### <span style="color: rgb(52, 73, 94);">**Текст ошибки:**</span>

<p class="callout danger">**При сканировании карты через сканер штрих-кодов, гость не добавляется в заказ. В логах ошибок нет.**</p>

#### <span style="color: rgb(52, 73, 94);">**Симптомы:**</span>

<p class="callout info">При ручном вводе номера карты гость присваивается в заказ.</p>

#### <span style="color: rgb(52, 73, 94);">**Причины возникновения:**</span>

<p class="callout warning">Сменился порт у сканера.</p>

#### <span style="color: rgb(45, 194, 107);">**РЕШЕНИЕ:**</span>

1. <p class="callout success">Проверить порт сканера, если он не в режиме клавиатуры.</p>
2. <p class="callout success">Открыть конфиг фронта %AppData%. Roaming\\iiko\\CashServer\\config.</p>
3. <p class="callout success">Найти строчку *&lt;comBarcodeScanerPort&gt;COM5&lt;/comBarcodeScanerPort&gt;*.</p>
4. <p class="callout success">Проверить порт. И если не совпадает, сменить на актуальный.</p>
5. <p class="callout success">Перезагрузить фронт.</p>

#####  

##### <span style="color: rgb(52, 73, 94);">**Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">Сменили в конфиге порт сканера. При проверке карта гостя отсканировалась.</p>