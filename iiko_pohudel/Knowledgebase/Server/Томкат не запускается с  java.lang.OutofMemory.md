---
title: Томкат не запускается с  java.lang.OutofMemory
source: https://ru.iiko.help/articles/#!knowledgebase/296
publication: Knowledgebase
---

# Томкат не запускается с  java.lang.OutofMemory

> [!NOTE]
> Статья актуальна лишь для старых версий iiko (Ориентировочно для версий iiko до 5.x)

Ошибка может проявляться на больших базах и при больших открытых периодах редактирования.

Заканчивается место, выделенное для переменных Java по умолчанию.

Для решения проблемы в настройки Java в конфигураторе томкет необходимо добавить строчку:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` -XX:MaxPermSize=256m ``` |

и перезапустить службу iikoTomcat:

![](_media/296-2020-01-18.png)
