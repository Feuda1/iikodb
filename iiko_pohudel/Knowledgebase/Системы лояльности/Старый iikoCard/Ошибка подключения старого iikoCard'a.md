---
title: Ошибка подключения старого iikoCard'a
source: https://ru.iiko.help/articles/#!knowledgebase/292
publication: Knowledgebase
---

# Ошибка подключения старого iikoCard'a

> [!NOTE]
> Данная статья приведена для старого iikoCard'a. На сегодняшний день он не поддерживается и не обновляется.   Информация для тех партнеров, клиенты которые еще пользуются им.

*Описание проблемы:*

При установке была выбрана опция "Интеграция с iikoCard"

На сервере с установленным iikoCard (сервер iikoCard) можно из офиса работать с вкладкой iikoCard: настраивать, снимать отчеты.

На соседнем компьютере или любом удаленном с установленным точно также офисом с iikoCard работать нельзя из-за ошибки подключения.

Решение:

На проблемном компьютере в файле конфигурации:\
C:\Program Files (x86)\iikoRMS\Office\iikoCard.BackOffice.config  прописать путь до сервера iikoCard в блоке <client>

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <client> <endpoint address="http://localhost:8000/CardService/POS" binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_IPOSService" contract="IPOSService" name="IPOSService" behaviorConfiguration="cardclient_behaviors"/> <endpoint address="http://localhost:8001/CardService/Management" binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_IManagementService" contract="IManagementService" name="IManagementService" behaviorConfiguration="cardclient_behaviors"/> <endpoint address="net.tcp://localhost:8002/iikoCard/Reporting" binding="netTcpBinding" bindingConfiguration="NetTcpBinding_IReportingService" contract="IReportingService" name="IReportingService" behaviorConfiguration="cardclient_behaviors"/> </client> ``` |

Заменить localhost на IP или DNS -запись компьютера с ролью iikoCard сервер и перезапустить iikoOffice.
