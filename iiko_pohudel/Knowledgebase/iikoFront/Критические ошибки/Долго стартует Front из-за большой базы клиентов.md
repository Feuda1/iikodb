---
title: Долго стартует Front из-за большой базы клиентов
source: https://ru.iiko.help/articles/#!knowledgebase/473
publication: Knowledgebase
---

# Долго стартует Front из-за большой базы клиентов

Используется доставка и iikoChain.

Долго стартует фронт, на запуск уходит 3-8 минут.

Самая большая задержка наблюдается здесь

[2015-03-13 11:44:54,035]  INFO [LoadingScreenController] [EntitiesManager+FrontEntitiesManager:LoadEntities] - Trying to load front entities from disk

[2015-03-13 11:48:15,830]  INFO [LoadingScreenController] [EntitiesManager+FrontEntitiesManager:LoadEntities] - 227117 front entities loaded

т.е. 3-4 минуты чтение локальных данных.

[2015-03-13 12:58:32,391]  INFO [ 1] [MainController:OnCashServerStarted] - Front.Net started at 206890 ms

Если нет возможности увеличить мощность компьютера, на котором установлен iiko.Front, то возможно следующее решение: не допускать загрузку клиентов в RMS из Chain.

Для этого нужно:

1. Исключить на Chain исходящую репликацию клиентов. 
   * Для этого берем файл replication.xml от той версии, которая установлена (файл лежит внутри RestoServer.jar в подпапке spring - распаковываем его любым zip-архиватором).
   * Исключаем из секции INCOMING класс resto.front.customer.Customer: ищем и комментируем блок (он встретится дважды в этом файле, требуемая секция <entry key="INCOMING">).

|  |
| --- |
| <r:class replicatedClass="resto.front.customer.Customer">      <r:exclude>          <r:fields>discountCardType</r:fields>      </r:exclude>  </r:class> |

Получится

|  |
| --- |
| <!--<r:class replicatedClass="resto.front.customer.Customer">      <r:exclude>          <r:fields>discountCardType</r:fields>      </r:exclude>  </r:class>--> |

* Измененный файл кладем в папку C:\Program Files (x86)\iikoRMS\Server\exploded\WEB-INF\classes\spring\replication.xml (путь к установке iikoChain нужно подправить, если он отличается).
* Перезапускаем сервер iikoChain (клиента iikoChain тоже лучше перезапустить).

2. Удалить из БД iikoRMS всех клиентов, для которых не существует доставок, резервов и банкетов; перезапустить BackClient.

|  |
| --- |
| select id      into Customers\_to\_delete\_SPRT9345  from Customer  where not exists      (select 1 from Delivery where customerId = Customer.Id       UNION       select 1 from Reserve where customerId = Customer.Id);    delete from CustomersAddresses  where customerId in (select id from Customers\_to\_delete\_SPRT9345);    delete from CustomersPhones  where customerId in (select id from Customers\_to\_delete\_SPRT9345);    delete from CustomersEmails  where customerId in (select id from Customers\_to\_delete\_SPRT9345);    delete from Customer  where id in (select id from Customers\_to\_delete\_SPRT9345);  drop table Customers\_to\_delete\_SPRT9345; |

3. Удалить БД CashServer (%appdata%\iiko\CashServer\EntitiesStorage\Entities\entities.sdf), чтобы она заново выкачалась с iikoRMS уже без "лишних" клиентов.

4. Если на iikoRMS настроена связь с iiko.Biz, то гости выкачаются заново в случае сброса состояния выгрузки IikoNetExchangeState (например, это произойдёт автоматически при обновлении на версию 4.1).

\
