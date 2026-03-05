#### <span style="color: rgb(52, 73, 94);">**Текст ошибки:**</span>

<p class="callout danger">Сканер штрихкода POScenter HH 2D2 HD сканирование маркированной продукции (COM).</p>

#### <span style="color: rgb(52, 73, 94);">**РЕШЕНИЕ:**</span>

<p class="callout success">Устанавливаем драйвер и настройки сканера на ПК клиента по ссылке: [**https://drive.google.com/drive/folders/1Itnw1vEvS\_Upba6so4LtNl3C3fC3Y3nx?usp=drive\_link**](https://drive.google.com/drive/folders/1Itnw1vEvS_Upba6so4LtNl3C3fC3Y3nx?usp=drive_link)</p>

<p class="callout success">Просим подключить сканер</p>

<p class="callout success">Устанавливаем драйвер</p>

<p class="callout success">Сканируем по очереди:</p>

<p class="callout success">![](_media/LMJ9rOTpxPClInoo-embedded-image-a2n9gesv.png)</p>

<p class="callout success">Открываем диспетчер устройств и проверяем наличие сканера:</p>

<p class="callout success">![](_media/XvqrzLRESG64RWjf-embedded-image-xdh97jnb.png)</p>

<p class="callout success">Если сканер не появился, то просим просканировать штрихкоды заново. Либо попробовать просканировать с другого листа инструкций (С предыдущей берём только 2 последних штрихкода):</p>

<p class="callout success">![](_media/4rHloL2mQXmRVTEl-embedded-image-7kutvm89.png)</p>

<p class="callout success">Если сканер так и не появился в диспетчере устройств, тогда просим подключить его в другой тип USB (2.0./3.0.)</p>

<p class="callout success">После того, как сканер успешно появился в диспетчере устройств, переходим по пути %appdata% Roaming\\iiko\\CashServer\\</p>

<p class="callout success">Нас интересует config.xml Открываем его и прописываем в любом месте строку, не забывая соблюдая табуляцию. **&lt;comBarcodeScanerPort&gt;COM0&lt;/comBarcodeScanerPort&gt;** Вместо 0 прописываем номер COM порта, который прописан в диспетчере устройств.</p>

<p class="callout success">Перезапускаем Front и пробуем пробить маркированную продукцию.</p>

<p class="callout success">Если маркировка не читается, но в диспетчере устройств сканер отображается, тогда необходимо сканировать штрихкоды до победного, не забывая перезапускать фронт.</p>

##### <span style="color: rgb(52, 73, 94);"> **Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">Настройка сканера завершена.</p>