---
title: Удаление БД  Resto через CMD
source: https://ru.iiko.help/articles/#!knowledgebase/265
publication: Knowledgebase
---

# Удаление БД  Resto через CMD

При первоначальной установке системы возникла необходимость удалить БД.

Как это сделать без SQL Managment Studio?

В командной строке (*cmd от имени администратора*) выполнить строку:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` sqlcmd -E -S localhost\Resto -Q "DROP DATABASE RESTO" ``` |

\
