---
title: Восстановление пароля администратора iiko
source: https://ru.iiko.help/articles/#!knowledgebase/237
publication: Knowledgebase
---

# Восстановление пароля администратора iiko

На точке сменили пароль встроенного администратора (пользователь *admin*)

Необходимо восстановить его на пароль по умолчанию:

1. Остановить службу iikoTomcat
2. Средствами менеджмент студио снять резервную копию базы Resto
3. На базе Resto выполнить скрипт:

|  |
| --- |
| [Copy Code](javascript:void(0))  MySQL |
| ``` update entity set xml = stuff(cast(xml as nvarchar(MAX)), charindex('<passwordHash>', cast(xml as nvarchar(MAX))) + 14,40,'2155245b2c002a1986d3f384af93be813537a476') where type='User' and xml like '%<loginName>admin</loginName>%' ``` |

      4. Запустить службу iikoTomcat и зайти с паролем по умолчанию
