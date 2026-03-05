---
title: Ограничение кол-ва одновременно запускаемых копий Office
source: https://ru.iiko.help/articles/#!knowledgebase/405
publication: Knowledgebase
---

# Ограничение кол-ва одновременно запускаемых копий Office

В программе такого ограничения нет.\
Это нормально для сетей, когда одним беком могут цепляться к разным базам.\
\
Локально можете сделать ограничение средствами Виндовс.

Вариант 1:

Файл [BackOffice.bat](/resources/Storage/knowledgebase/BackOffice.bat) из аттача положите в папку бека\
В ярлыке на рабочем столе в строке запуска исправьте BackOffice.exe на BackOffice.bat

Второй экземпляр БекОфиса просто не запустится

Вариант 2:

Файл [BackOffice.vbs](/resources/Storage/knowledgebase/BackOffice.vbs) из аттача положите в папку бека\
В ярлыке на рабочем столе в строке запуска исправьте BackOffice.exe на BackOffice.vbs\
Второй экземпляр БекОфиса не запустится и выведет сообщение о том, что программы уже запущена.

PS Для желающих разрешить запуск двух копий, но не больше можно видоизменить скрипт в варианте 2 , заменив в BackOffice.vbs строку

If colProcesses.Count = 0 Then

на

If colProcesses.Count < 2 Then

\
