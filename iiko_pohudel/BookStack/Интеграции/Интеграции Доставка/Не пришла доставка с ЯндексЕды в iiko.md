#### <span style="color: rgb(52, 73, 94);">**Текст ошибки:**</span>

<p class="callout danger">2025-06-10 20:07:57.188 response, status: 400, body: \[ErrorListItem(code=13, description="Cannot add product “Салат с морепродуктами” (1d61b919-a04e-46eb-8f00-298fa4289b8d): ***it's top parent group isn't allowed for current department.***", extra={})\]"</p>

####  

#### <span style="color: rgb(52, 73, 94);">**Симптомы:**</span>

<p class="callout info">**По логам видим ошибку "Cannot add product “Салат с морепродуктами” (1d61b919-a04e-46eb-8f00-298fa4289b8d): it's top parent group isn't allowed for current department."**</p>

####  

#### <span style="color: rgb(52, 73, 94);">**Причины возникновения:**</span>

<p class="callout warning">**Блюдо снято с продажи/У группы блюда не включена видимость в ЦО.**</p>

####  

#### <span style="color: rgb(52, 73, 94);">**РЕШЕНИЕ:**</span>

<p class="callout success">**<u>Необходимо запросить логи от Яндекса</u>, без них мы ничего сделать не сможем, т.к. гадалки и ясновидящие - платная услуга.**</p>

<p class="callout success">**Примерный текст для запроса логов у клиента:**  
Добрый день! Запросите у Яндекса лог ответа от iiko на создание заказа: получают ли они положительный ответ? Также лучше запросить тело запроса на создание заказа. По нему мы сможем проверить позиции и выгрузку. Кроме того, по логу ответа от iiko для Яндекса можно будет понять, есть ли ошибка в составе заказа или проблема в связи между iiko и Яндексом.</p>

<p class="callout success">**Далее нам присылают логи, обращаем внимание на результат запроса (пример):**  
2025-06-10 20:07:57.188 response, status: 400, body: \[ErrorListItem(code=13, description="Cannot add product “<u>Салат с морепродуктами</u>” (1d61b919-a04e-46eb-8f00-298fa4289b8d): it's top parent group isn't allowed for current department.", extra={})\]",</p>

<p class="callout success">**Тут мы видим строчку "Cannot add product “<u>Салат с морепродуктами</u>” (1d61b919-a04e-46eb-8f00-298fa4289b8d): it's top parent group isn't allowed for current department."**</p>

<p class="callout success">**У нас пишется причина возникновения ошибки и блюдо с которым произошла ошибка.**</p>

<p class="callout success">**Это означает, что продукт "Салат с морепродуктами" принадлежит к родительской группе, которая не разрешена для текущего отдела (department) в iiko.**</p>

<p class="callout success">**В данном случае нам необходимо проверить видимость группы в Чейне.**</p>

<p class="callout success">**Нажимаем ПКМ по группе <u>САМОГО ВЫСОКОГО УРОВНЯ</u> -&gt; Редактировать -&gt; Видимость и выставляем нужны группы (говорим клиенту ошибку и решение, номенклатуру и видимость они настраивают <u>САМИ!</u>)**</p>

<p class="callout success">**![](_media/15wrixS7kiUO9TJx-embedded-image-weqnfs7m.png)**</p>

<p class="callout success">**Далее в iikoWeb выгружаем повторно меню.**</p>

<p class="callout success">**Заходим в Web, Внешнее меню:![](_media/19u4tBxVnH793Fnn-embedded-image-byj3nczn.png)**</p>

<p class="callout success">**Выбираем нужное меню, в моём случае TRATTORIA:**  
**![](_media/lx8oXbI34q7BO6lG-embedded-image-4r6wtwyo.png)**</p>

<p class="callout success">**Далее нажимаем на кнопку "Обновить данные":![](_media/s3xwBaVZnypfhge1-embedded-image-qwq5dfsz.png)**</p>

<p class="callout success">**Далее ставим галочку "Цены" и нажимаем кнопку "Обновить":**  
**![](_media/hxOkJkkGW5RhlfAS-embedded-image-kt0vizfa.png)**</p>

<p class="callout success">**Ожидаем прогрузки меню:![](_media/xtwfPeFImG53aen3-embedded-image-mwiqsvzd.png)**</p>

<p class="callout success">**Далее заходим в "Источники заказов":![](_media/yGfnYgaO7V7U96GD-embedded-image-mi7lpy2e.png)**</p>

<p class="callout success">**Выбираем нужную интеграцию, в моём случае "Яндекс Еда" и нажимаем "Настройки":![](_media/AmsiEq92iaop9FFB-embedded-image-7oumpcmb.png)**</p>

<p class="callout success">**Заходим в "Выгрузка номенклатуры" и нажимаем "Сохранить и выгрузить":![](_media/72l057dhJnKGtTU5-embedded-image-ehiqccym.png)**</p>

<p class="callout success">**ЖДЁМ ВЫГРУЗКИ МЕНЮ.**</p>

<p class="callout success">**На этом всё. Осталось сделать тестовый заказ (проблемной позиции) и проверить всё ли корректно пришло.**</p>

#####  

##### <span style="color: rgb(52, 73, 94);">**Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">**Восстановили обмен с ЯндексЕдой.**</p>