---
title: OutOfMemory на фронте
source: https://ru.iiko.help/articles/#!knowledgebase/433
publication: Knowledgebase
---

# OutOfMemory на фронте

Ошибка в ранних версиях .Net Framework 4.0.

Наш дистрибутив содержит базовую версию 4.0.30319.1. Microsoft не предоставляет единого инсталлятора, содержащего полную версию .Net Framework 4.0 со всеми обновлениями (для .Net 3.5, кстати, выпускались Service Pack'и). Нам остаётся только рекомендовать пользователям устанавливать исправления .Net Framework штатными средствами Windows Update.

Если на машине где работают с front установлена windows 7 или выше необходимо установить framework 4.6 или выше,

Например отсюда <https://www.microsoft.com/en-us/download/details.aspx?id=53344>

Если ОС windows XP или подобные POS ready 2009, то необходимо установить пакет [KB2974335](/resources/Storage/knowledgebase/unoff_NDP40-KB2974335-x86.exe) и поставить все обновления через WindowsUpdate
