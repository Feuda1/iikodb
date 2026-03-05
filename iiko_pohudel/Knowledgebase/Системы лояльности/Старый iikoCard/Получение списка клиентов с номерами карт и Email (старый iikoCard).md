---
title: Получение списка клиентов с номерами карт и Email (старый iikoCard)
source: https://ru.iiko.help/articles/#!knowledgebase/217
publication: Knowledgebase
---

# Получение списка клиентов с номерами карт и Email (старый iikoCard)

> [!NOTE]
> Данная статья приведена для старого iikoCard'a. На сегодняшний день он не поддерживается и не обновляется.   Информация для тех партнеров, клиенты которые еще пользуются им.

**Задача:** получить из iikoCard список клиентов с номерами карт и адресами Email

Стандартными средствами получить такие данные из интерфейса бек-офиса нельзя.

Можно вытащить скриптами напрямую из базы:\
\
В менеджмент студии выполните запрос и сохраните результат как csv

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` USE iikoCard  GO  SELECT c.name,ca.Number,a.ExternalId,c.EMail,o.Name  FROM accessor a  JOIN Client c ON a.OwnerClientId=c.Id  JOIN CardAccessor ca ON a.Id=ca.Id  JOIN Organization o ON o.Id=c.OrganizationId  ORDER BY 5 ``` |

Держатель карты – номер карты – контакт и баланс:

Порядок полей: Имя клиента, номер карты, трек карты, электронная почта, организация\
Второй вариант с вытаскиванием в дополнение текущего баланса:

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` select c.Name, ca.Number, c.EMail, abc.CounterValue from CardAccessor ca join Accessor a on ca.Id = a.Id left outer join Client c on c.Id = a.OwnerClientId join Account ac on ac.AccountableId = a.Id join AccountCounter acc on acc.AccountId = ac.Id join AbstractCounter abc on abc.Id = acc.Id where EMail <> '' ``` |

Держатель карты – номер карты – трек карты и баланс. Или еше и с треком карты (если он отличается от номера).

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` USE iikoCard GO select c.Name as Name, ca.Number as Number,a.ExternalId as Track, abc.CounterValue as Balance from CardAccessor ca join Accessor a on ca.Id = a.Id left outer join Client c on c.Id = a.OwnerClientId join Account ac on ac.AccountableId = a.Id join AccountCounter acc on acc.AccountId = ac.Id join AbstractCounter abc on abc.Id = acc.Id ``` |

1. Владелец карты, активные карты со следующими полями:

2. Тип карты

3. Организация

4. Трек

5. Номер

6. Баланс

|  |
| --- |
| [Copy Code](javascript:void(0))  PL/SQL |
| ``` USE iikoCard  GO  select c.Name as OwnerName, ag.Name as CardType,o.Name as Organization, ca.Number as Number,a.ExternalId as Track, abc.CounterValue as Balance  from CardAccessor ca  join Accessor a on ca.Id = a.Id  left outer join Client c on c.Id = a.OwnerClientId  join Account ac on ac.AccountableId = a.Id  join AccountCounter acc on acc.AccountId = ac.Id  join AbstractCounter abc on abc.Id = acc.Id  JOIN Organization o ON o.Id=c.OrganizationId  join AccessorGroup ag on ag.Id=a.GroupId ``` |

\

\
