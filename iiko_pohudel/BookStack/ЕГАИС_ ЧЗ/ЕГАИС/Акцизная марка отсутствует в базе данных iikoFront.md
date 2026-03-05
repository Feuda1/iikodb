#### <span style="color: rgb(52, 73, 94);">**Проблема:**</span>

<p class="callout danger">\[2025-07-27 12:58:08,946\] ERROR \[11\] - Could not open for bottling excise stamp which is not found in iikoFront: 187425496585021123001KHF2M6JPUEXXGSYY5J3KID4C7IWNPY2RA6U56MTEO4N2ZOJVUPBLRJZKHVEV7X6WRWXDXA2E66VXAHUKQAQPOMVC2RENKKPM63NQUHIHLWWMAGGWHU7LMSLX5OUTWBLIA  
\[2025-07-27 12:58:33,515\] INFO \[11\] - Excise stamps scan operation cancelled!![](_media/FFSAQNfuKccsWfoq-embedded-image-cdbrg1gb.png)</p>

####  

#### <span style="color: rgb(52, 73, 94);">**Симптомы:**</span>

<p class="callout info">**Ошибка в Алкогольном логе: \[2025-07-27 12:58:08,946\] ERROR \[11\] - Could not open for bottling excise stamp which is not found in iikoFront.**</p>

<p class="callout info">**Рутокен и УТМ работает корректно.**</p>

#### <span style="color: rgb(52, 73, 94);">**Причины возникновения:**</span>

<p class="callout warning">Неверный FSRARID / Ошибки БД фронта.</p>

#### <span style="color: rgb(52, 73, 94);">**Инструкция по настройке ЕГАИС на фронте:**</span>

<p class="callout success">**Подготовительные действия**</p>

- **Создание резервной копии БД:**  
     - Выполнить бэкап базы данных фронта перед началом работ
- **Сброс ревизий ЕГАИС:**  - Выполнить SQL-запрос:  
    <div class="ql-code-block" data-language="plain">*UPDATE \[EntitiesVersion\]*</div><div class="ql-code-block" data-language="plain">*SET EgaisEntitiesRevision = -1,*</div><div class="ql-code-block" data-language="plain">*EgaisMarksRevision = -1,*</div><div class="ql-code-block" data-language="plain">*EgaisEntitiesDateTo = NULL;*</div>
- **Проверка результата обновления**  - Выполнить проверочный запрос:  
    <div class="ql-code-block" data-language="plain">*SELECT EgaisEntitiesRevision, EgaisMarksRevision, EgaisEntitiesDateTo*</div><div class="ql-code-block" data-language="plain">*FROM EntitiesVersion*</div>

<p class="callout success">**Ожидаемый результат:**</p>

1. <p class="callout success">EgaisEntitiesRevision: -1</p>
2. <p class="callout success">EgaisMarksRevision: -1</p>
3. <p class="callout success">EgaisEntitiesDateTo: NULL</p>

<p class="callout success">**ОСНОВНЫЕ ДЕЙСТВИЯ**</p>

<p class="callout success">**Перезапуск и тестирование**  
 - Запустить фронт  
 - В iikoOffice перейти в "Документы ЕГАИС"  
 - Удалить любой приход  
 - Восстановить этот же приход</p>

<p class="callout success">**Перезагрузка сервера**</p>

1. <p class="callout success">Обратиться к разработчикам для перезагрузки сервера</p>

<p class="callout success">**Финальный перезапуск**</p>

1. <p class="callout success">Выполнить перезапуск фронта</p>

<p class="callout success">**Мониторинг логов**</p>

1. <p class="callout success">Отслеживать в файле `rms.log` получение марок с сервера</p>
2. <p class="callout success">Ожидать вызов метода `EgaisMarkStateUpdate`</p>

<p class="callout success">**Проверка марок**</p>

1. <p class="callout success">Убедиться в корректной работе с марками после получения обновлений</p>

<p class="callout success">**ПРОВЕРКА НАСТРОЕК**</p>

<p class="callout success">**Настройки торгового предприятия**</p>

1. <p class="callout success">Открыть настройки торгового предприятия</p>
2. <p class="callout success">Перейти в раздел "ЕГАИС"</p>
3. <p class="callout success">Найти проблемный терминал</p>
4. <p class="callout success">**Включить все доступные галки**</p>

<p class="callout success">![](_media/W75JIbdkY0YQQ2Py-embedded-image-vnohvkwn.png)</p>

<p class="callout success">**Проверка FSRARID**</p>

1. <p class="callout success">Открыть iikoFront</p>
2. <p class="callout success">Перейти в "Дополнения" → "Крепкий Алкоголь" → "Настройки"</p>
3. <p class="callout success">Проверить корректность "Код ФС РАР" (FSRARID)</p>
4. <p class="callout success">При необходимости исправить значение</p>

#####  

#####  

##### <span style="color: rgb(52, 73, 94);">**Текст для автокомментария в ServiceDesk:**</span>

<p class="callout info">**Проверили корректность БД фронта и настройки FSRARID.**</p>