---
title: Проблема первичной синхронизации POS-Main
source: https://ru.iiko.help/articles/#!knowledgebase/606
publication: Knowledgebase
---

# Проблема первичной синхронизации POS-Main

В статье разобраны часто возникающие проблемы первичной синхронизации iikoCard POS с контуром лояльности iikoCard. \
\

### **Если в логе ошибка пароля или получения настроек с фронта:**

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR - Template:[Async request failed with the following message: Organization (id = '036f488c-29e5-11e9-5569-d8d38565926f') was found by crmId '111222', but password was incorrect..] Values: iikoCard5.Pos.Synchronization.Clients.ProcessRequestOnMainException: Organization (id = '036f488c-29e5-11e9-5569-d8d38565926f') was found by crmId '111222', but password was incorrect. ``` |

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` ERROR - Can't request commands from Main, because POS settings are not specified. ``` |

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` ERROR - Rest protocol error: OrganizationSettings does not exist. You need to run POS synchronization at first. Необходима первичная синхронизация POS. ``` |

**Нужно переподключиться из чейна (если есть сеть) к iikoCard5 в беке, сохранить, провести репликацию со всеми точками сети чтобы новые пароли разошлись по сети, далее провести принудительную синхронизацию с фронта.**

Более подробно см в [[Порядок синхронизации POS сервера]] статье БЗ

Пересоздание БД POS в данном случае не поможет

\

### Ошибка подключения к Rmq в логе:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` --первопричина 2024-03-25 09:36:14,571 (427923675) [31] ERROR - Cannot establish initial RabbitMQ connection.  RabbitMQ: Cannot establish connection with corpit:*****@m1mq.iiko.cards:5671. > None of the specified endpoints were reachable > ACCESS_REFUSED - Login was refused using authentication mechanism PLAIN. For details see the broker logfile. > 2024-03-25 09:36:14,576 (427923680) [31] ERROR - RabbitMq command failed: RabbitMQ: Cannot establish connection with corpit:*****@m1mq.iiko.cards:5671.. ... --последствия 2024-03-25 18:35:01,449 (4008127) [16] INFO  - Access token must not be empty. 2024-03-25 18:35:01,450 (4008128) [16] WARN  - Wrong access token 2024-03-25 18:35:01,454 (4008132) [16] ERROR - Rest protocol error: OrganizationSettings does not exist. You need to run POS synchronization at first. Необходима первичная синхронизация POS. ``` |

Ошибка наблюдается на контуре [m1.iiko.cards](https://m1.iiko.cards) и связано с нарушением статьи [[ Настройка iikoCard для работы с контурами Cloud и LT клиентов ]] . При подобных проблемах необходимо обращаться в поддержку для выставления верных настроек подключения к карду без перезапуска сервера.

### Ошибка: Organization was found by crmId, but password was incorrect:

Возникают редкие ситуации когда синхронизация не запускается после выполнения рекомендаций выше:

### Причина проблемы

1) Возможно, что был откат БД сервера, повторная прогрузка очереди . Если в iikoFront ревизия старше сервера, то и обмен iikoFront - RMS не осуществляется нормально и необходимые настройки подключения не приходят в iikoFront.\

Исправить можно на стороне БД iikoFront (на всех ПК c iikoFront в рамках данного RMS) выполнить запрос:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` update EntitiesVersion    set ServerEntitiesRevision = 1 ``` |

После выполнения запроса необходимо запустить iikoFront и данные с сервера будут прогружены в iikoFront.

Альтернативный вариант решения - изменить в iikoOffice название группы к которой относится iikoFront и сохранить изменения.\

2) Другая причина может быть связана с наличием в БД сервера дублей crmid организации. В некоторых случаях имеет место быть использование crmid (UID) закрывшейся организации для другой новой организации в составе сети Chain. В таком случае в БД будет несколько организаций (старой и новой) с одним и тем же crmid.

Поискать дубли организаций можно запросом к БД сервера RMS:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` MS: select id, deleted, CAST(CAST(XML AS XML).query('r/crmId/node()') AS NVARCHAR(max)) AS crmId,  CAST(CAST(XML AS XML).query('r/name/node()') AS NVARCHAR(max)) As nameT from entity where type = 'Department'  PG: select  id,deleted, (xpath('(/r/crmId)[1]/text()', xml::xml))[1]::varchar AS crmId,  (xpath('(/r/name)[1]/text()', xml::xml))[1]::varchar AS nam from entity where type = 'Department' ``` |

Если есть дубли crmid, то необходимо для неиспользуемых (закрывшихся) организаций исправить в БД сервера значение crmid на NULL. Это исправит проблему с получением и передачей настроек подключения POS к Main в iikoFront.

Пример скрипта исправления crm id на NULL для неактуальных точек

[+]
[MS скрипт](javascript:void(0))

[-]
[свернуть](javascript:void(0))

DECLARE @id uniqueidentifier, @myDoc xml

DECLARE user\_cursor CURSOR FOR

select id

from entity where type = 'Department'

and CAST(CAST(XML AS XML).query('r/crmId/node()') AS NVARCHAR(max)) in ('123456') and id in ('\*\*\*\*-\*\*\*\*-\*\*\*\*-\*\*\*\*') -- перечистить через запятую все crm id и id, которые закрылись в соответствующих полях

order by CAST(CAST(XML AS XML).query('r/crmId/node()') AS NVARCHAR(max)) asc

OPEN user\_cursor;

FETCH NEXT FROM user\_cursor

INTO @id;

WHILE @@FETCH\_STATUS = 0

BEGIN

SET @myDoc = (select CAST([xml] as XML) from entity where id = @id)

SET @myDoc.modify('delete /r/crmId')

SET @myDoc.modify('insert <crmId null="1" /> after (/r/isCallCenter)[1]')

update entity set xml=cast(@mydoc as nvarchar(max)) where id = @id

FETCH NEXT FROM user\_cursor

INTO @id;

END

CLOSE user\_cursor;

DEALLOCATE user\_cursor;

[+]
[PG скрипт (для поддержки)](javascript:void(0))

[-]
[свернуть](javascript:void(0))

UPDATE entity SET xml = replace(xml, '<crmId>123456</crmId>', '<crmId null="1" />'), -- проставить значение crmid которое следует занулить (заменить на Null)

revision=(select revision from DBVersion) + 1

WHERE type='Department' and (xpath('(/r/crmId)[1]/text()', xml::xml))[1]::varchar = '123456' and

id='\*\*\*\*-\*\*\*\*-\*\*\*\*-\*\*\*\*-\*\*\*\*'; -- id точки которая закрылась

```
\
```

### 

\

###
