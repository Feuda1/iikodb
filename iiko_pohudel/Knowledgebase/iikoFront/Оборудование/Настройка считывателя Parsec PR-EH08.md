---
title: Настройка считывателя Parsec PR-EH08
source: https://ru.iiko.help/articles/#!knowledgebase/506
publication: Knowledgebase
---

# Настройка считывателя Parsec PR-EH08

1. Скопировать файл prx08.dll в папку Фронта (если отсутствует)

2. Установить драйвер ftdi

3. На 64-х битной системе настроить фронт для запуска как 32-х битный процесс по статье 404 БЗ

4. Настроить config.xml

<parsecReaderEnabled>true</parsecReaderEnabled>

<parsecReaderHex>true</parsecReaderHex> если нужны данные в 16-ричном виде (raw hex), false - номер карты в десятеричном формате

[Parsec](/resources/Storage/knowledgebase/Parsec.7z)
