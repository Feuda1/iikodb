---
title: CMDLine параметры командной строки Backoffice
source: https://ru.iiko.help/articles/#!knowledgebase/483
publication: Knowledgebase
---

# CMDLine параметры командной строки Backoffice

У Бэка есть возможность задавать настройки командной строки. Удобным способом это можно сделать через ярлык.

Формат /flag1=value ..... /flagN=valueN

Флаги:

AdditionalTmpFolder - позволяет задать/переопределить конечную папку для хранения временных данных приложения (кэш, логи, лэйауты и т.п.). Если задан флаг, то данные сохраняются в указанную папку WIN\_USER\AppData\iiko\RMS\[TmpFolder]. Если флаг не задан и приложение запускается впервые то в папку WIN\_USER\AppData\iiko\RMS\Default, если временные данные уже имеются, то они сохраняются в ту же самую папку WIN\_USER\AppData\iiko\RMS\Default или WIN\_USER\AppData\iiko\RMS. Настройка возможна как для RMS, так и для Chain.

Ex: BackOffice.exe /AdditionalTmpFolder=SecondRestaraunt

Указывается в ярлыке в поле Объект( Target).\
Пример для стандартной инсталляции iiko : "C:\Program Files\iiko\iikoRMS\Office\BackOffice.exe" /AdditionalTmpFolder=SecondRestaraunt

Настройка сделана для того, чтобы разнести кеши разных бек-офисов в разные подпапки.

Особенно актуально для хостингов.

Работа одним беком с одним кешем может приводить к куче разных проблем.

Общее правило: Нельзя работать одним бек-офисом с разными серверами.

![](_media/483-2020-01-24.png)
