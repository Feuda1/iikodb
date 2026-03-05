---
title: Восстановление пароля встроенного администратора (PG)
source: https://ru.iiko.help/articles/#!knowledgebase/468
publication: Knowledgebase
---

# Восстановление пароля встроенного администратора (PG)

На хостинге POSTGRESQL сменили пароль встроенного администратора (пользователь admin)

Необходимо восстановить его на пароль по умолчанию

1. Остановить службу iikoTomcat

2. Средствами "SQL Manager for PostgreSQL" снять резервную копию базы Resto

3. На базе Resto выполнить скрипт:

!!! ДЛЯ POSTGRESQL !!!

update entity

set xml = replace(xml, substring(xml, position('<passwordHash>' in xml) + 14, 40), '2155245b2c002a1986d3f384af93be813537a476')

where type = 'User' and xml like '%<loginName>admin</loginName>%'

4. Запустить службу iikoTomcat и зайти с паролем по умолчанию
