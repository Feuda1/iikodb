---
title: Не стартует Томкат (iiko до 3.7)
source: https://ru.iiko.help/articles/#!knowledgebase/150
publication: Knowledgebase
---

# Не стартует Томкат (iiko до 3.7)

Томкэт набирает не более 20-30 МБ оперативной памяти. Запись в startup.log не идет

> [!WARNING]
> Актуально в версиях **ДО** **3.7**. После 3.7 не проявлялось с переходом на другую Java и Томкет.  В версиях 3.7 и выше эту статью не использовать!

Скорее всего повредился файл по директории

С:\Program Files\iikoRMS\Server\Tomcat\conf\*tomcat-users.xml*

Также проверьте наличие файла resto.xml в папке C:\Program Files\iikoRMS\Server\Tomcat\conf\Catalina\localhost

Достаточно заменить пустое содержимое (или сам файл) на содержимое этого же файла *с любой точки.*

Повредиться файл может в результате работы антивируса.

Также нужно проверить наличие лишних пробелов (например, после </tomcat-users> " ") в этих файлах, их быть не должно\
Содержимое файла *tomcat-users.xml* должно быть таким:

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version='1.0' encoding='utf-8'?> <tomcat-users>   <role rolename="tomcat"/>   <role rolename="role1"/>   <user username="both" password="tomcat" roles="tomcat,role1"/>   <user username="tomcat" password="tomcat" roles="tomcat"/>   <user username="role1" password="tomcat" roles="role1"/> </tomcat-users> ``` |

\

\

Содержимое файла *resto.xml* должно быть таким:

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="UTF-8"?> <Context path="/resto" docBase="..\..\exploded" /> ``` |

\

> [!WARNING]
> Внимание: При редактирования файла на Win7 или Win 2008 Server необходимо открывать блокнот правами администратора

Также возможно ситуация с битым файлом tomcat-util.jar. В таком случае его также необходимо заменить из дистрибутива.
