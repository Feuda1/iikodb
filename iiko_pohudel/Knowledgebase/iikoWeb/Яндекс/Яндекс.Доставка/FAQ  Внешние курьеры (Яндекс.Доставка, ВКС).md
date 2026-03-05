---
title: FAQ  Внешние курьеры (Яндекс.Доставка, ВКС) 
source: https://ru.iiko.help/articles/#!knowledgebase/567
publication: Knowledgebase
---

# FAQ  Внешние курьеры (Яндекс.Доставка, ВКС) 

**Внешние курьеры (Яндекс.Доставка, ВКС)**

В статье разобраны часто задаваемые вопросы и известные ошибки возникающие при работе с интеграцией. Для работы интеграции ВКС Яндекс.Доставка требуется выполнить [[Интеграция iiko с курьерской службой Яндекс.Доставка]].

Для диагностики и выявления проблем интеграции iiko с сервисом Яндекс.Доставка рекомендуем изучить статью  [[Порядок разбора проблем с назначением курьеров Яндекс.Доставка]].\

\

***При добавлении курьера к заказу нет никакого ответа от Яндекс в логах транспорта и плагина ВКС ошибка Deliver point coordinates must be defined.\***

Вероятно вызов курьера завершился ошибкой в транспорте:

\

Для новой версии

[2022-12-22 14:13:51,301]  INFO [34] - [CorrelationId: 3630ed28-63fe-4fd0-8d94-5e91f92a288f, Route: Notifications/Text] ECS claim(s) create: [\
  {\
    "type": "Yandex",\
    "claimId": "0addb2f65c5b4900a5c4f8327f3b2fe6",\
    "status": "IncorrectSettings",\
    "message": "Deliver point coordinates must be defined; passed values are: [0, 0].",\
    "deliveryId": "3647b620-fd0b-4d62-8997-5156e175eccc"\

\

**Описание исправления только для LT клиентов:** Частой причиной этого бывает отсутствие геокодирования на стороне RMS. Нужно проверить ключ в конфиг файле сервера (ключ должен быть рабочий) и настройки ГРиК в iikoOffice.В ГРиК обязательно должно быть выставлено ***использовать карты*** (если карта не используется, то можно оставить пустое поле) + снять галку ***отклонять заказы при ошибках геокодирования***. В full логе сервера можно диагностировать работу настроенного сервиса геокодирования. Если в заказе будут передаваться корректные координаты, то в Яндекс будет возможным передать координаты доставки и найти курьера для ее выполнения.

Однако настройки ГРиК доступны только при наличии соответствующей лицензии. При отстутствии возможности работать с UI iikoOffice есть WA смены настроек в БД сервера. Также для сброса настроек на настройки по умолчанию используется кнопка "Сбросить настройки". По умолчанию используется сервис 2GIS.

\

***В доставку поступил заказ с неверными координатами, улица определяется не корректно.***

В данном случае, что бы избежать ручного исправления таких заказов, рекомендуется передавать КЛАДРid улицы + координаты в запросе на создание заказа через Cloud API (до реализации https://jira.iiko.ru/browse/TRN-2038, после достаточно будет передачи КЛАДР id чтобы отработало геокодирование в облаке). Либо id улицы, но не название. В таком случае улица будет верно найдена среди улиц РМС.

\

***В заказе не появилась информация о курьере. В логах транспортного плагина plugin-Resto.Front.Api.iikoTransport.log на фронте:***

|  |
| --- |
| Code |
| ``` Can change courier only if delivery is Unconfirmed, New or Waiting. ``` |

\

Курьер назначен Яндексом, информация передана в транспорт и дальше во фронт. Однако на этом этапе может возникнуть проблема со статусом доставки.

Предполагалось, что оператор на фронте будет работать с доставкой так, что она в момент назначения курьера будет в подходящем для этого условия статусе:

"**Unconfirmed**" - *"Неподтверждена*", "**New**" - *"Новая"* или "**Waiting**" - "*Ожидает отправки"*.

Если доставка в момент назначения курьера была в статусе "**OnWay**" - *"В пути"* или другом статусе за исключением приведенных выше (оператор на кассе изменил статус не дождавшись отображения курьера в заказе), то вызов курьера Яндекс будет отменен транспортом. Это логично, но не всегда очевдно пользователю так как фронт об этом действии последнего не уведомляет. Задача на доработку данного функционала SPRT-25985.

\

***При добавлении курьера яндекс какая-либо информация в яндекс не отправляется***

Проблемы могут быть связаны с указанием номера телефона, почты и координат ресторана в настройках интеграции ВКС (Внешние курьеры) в iikoWeb. Поля номера телефона, почты и координаты ресторана обязательные для работы итеграции.\

\

***Не удается назначить Яндекс курьера заказу*** ***в логе внешней курьерской службы в iikoFront ошибка вида:***

\

|  |
| --- |
| Code |
| ``` [2021-09-21 23:58:45,037] ERROR [44] - iikoTransport.Call: Error [CorrelationId: "d0c8c33e-e75a-4f81-bdef-b13ad860e28f", ExceptionType: "", Body: ] Resto.Front.Api.Exceptions.ExternalOperationCallingException: An operation with name “0.iikoTransport.Call” isn't registered. Server stack trace: в Resto.Front.Api.ExternalOperationsService.Call(Int32 pluginModuleId, String serviceName, String operationName, ITerminal terminal, Byte[] request, String callerPluginName, Int32 0 isnt registered ``` |

\

Причина - баг RMS-52375. fixVersion = 7.7.5. Обновить клиента на версию выше 7.7.5\

\

***При добавлении курьера к заказу выводится сообщение "Заказ не оплачен онлайн. Вы действительно хотите назначить курьера Yandex". Если ответить "Да", курьер добавляется.\***

До версии 7.5.4 заказ поступивший от api обязательно должен был быть **оплачен** для работы с ВКС. Ограничение на обязательную оплату было снято в рамках задачи RMS-51870.

Начиная с версии 7.5.4 если в заказе нет «сохраненных» платежей (на момент вызова курьера заказ не предоплачен в iiko), то назначить курьера ВКС возможно и без оплаты. Такой вариант предусмотрен на случай оплаты через ЛК Яндекс.  \

**Ограничения**

1. Если курьер был выбран и потом изменили заказ (время, состав), то надо вручную отменять заявку в кабинете Яндекс. И переназначать курьера.

> В: Что делать, если изменили состав заказа, после вызова курьера яндекс?\
>  О: Отменить текущую заявку и создать новую. В яндексе нет возможности изменить состав заказа

2. Если в заказе есть скидки, то заявку НЕЛЬЗЯ отправить в Яндекс. \
 Если в транспорт приходит заявка, со скидкой, то в заказ добавляется проблема: «В заказе есть скидка, невозможно отправить заявку на поиск курьера»

***Не добавляются данные о курьере Яндекс в заказ если кассир не уходит с экрана заказа.\***

В заказ добавили курьера Яндекс, но данные о курьере не появляются в iikoFront. При этом кассир продолжает просматривать экран заказа в ожидании его обновления. В логах фронтового плагина сообщение вида "*One or more objects used in edit session are already in use*":

\

|  |
| --- |
| Code |
| ``` [2021-12-06 11:36:31,057]  WARN [15] - [CorrelationId: 293730c4-a282-40t5-96ad-ac9df91b770f, Route: Orders/UpdateOrderEcsCourier] Can not update order ECS courier: [Request: {   "orderId": "d946e7a1-ea8d-424e-96b2-5ddea7408d1d",   "courierName": "Иванова Анна Петровна",   "courierPhone": "+79999999999 11111",   "courierComment": "Toyota Corolla 0867HT13",   "price": 292.8 }, Exception: Resto.Front.Api.Exceptions.EntityAlreadyInUseException: One or more objects used in edit session are already in use.  Server stack trace:     в Resto.Front.Api.V7Preview7.Editors.EditSessionWriter.LockEntities(ILockedObjectsToken lockedObjectsToken) в I:\BuildAgent\work\master-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\Editors\EditSessionWriter.cs:строка 109    в Resto.Front.Api.V7Preview7.OperationServiceInternal.SubmitChanges(IUser user, IEditSession editSession) в I:\BuildAgent\work\master-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\OperationServiceInternal.cs:строка 1976    в Resto.Front.Api.V7Preview7.OperationServiceInternal.Resto.Front.Api.IOperationServiceInternal.SubmitChanges(ICredentials credentials, IEditSession editSession) в I:\BuildAgent\work\master-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\Operations.g.cs:строка 2427    в System.Runtime.Remoting.Messaging.StackBuilderSink._PrivateProcessMessage(IntPtr md, Object[] args, Object server, Object[]& outArgs)    в System.Runtime.Remoting.Messaging.StackBuilderSink.SyncProcessMessage(IMessage msg)  Exception rethrown at [0]:     в System.Runtime.Remoting.Proxies.RealProxy.HandleReturnMessage(IMessage reqMsg, IMessage retMsg)    в System.Runtime.Remoting.Proxies.RealProxy.PrivateInvoke(MessageData& msgData, Int32 type)    в Resto.Front.Api.IOperationServiceInternal.SubmitChanges(ICredentials credentials, IEditSession editSession)    в Resto.Front.Api.OperationServiceFacade.Resto.Front.Api.IOperationService.SubmitChanges(ICredentials credentials, IEditSession editSession) в I:\BuildAgent\work\master-installer\dev\iikoFront.Net\Api\Resto.Front.Api.V7Preview7\OperationsInterfaces.g.cs:строка 4266    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryEcsCourierProcessor.Update(UpdateOrderEcsCourierRequest request)    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryEcsCourierProcessor.Process(UpdateOrderEcsCourierRequest request, CommandContextLogger log)]. ``` |

\

\

Пока пользователь находится на экране заказа никаких обновлений в iikoFront прийти не может. Все обновления смогут быть прогружены только после того как кассир закроет экран заказа в iikoFront.\

***Заказ в iikoFront не меняет статус на "доставлено" автоматически, если при отправки заказа кассир не проставил статус на "отправить" вручную.***

Когда курьер успешно доставил заказ, транспорт отправляет в iikoFront сообщение Orders/UpdateDeliveryStatus, чтобы фронтовый заказ перешёл в статус "**Delivered**" - *"Доставлена"*. Если в этот момент заказ был в статусе "**New**" - *"Новая"*, то получим ошибку в логе фронтового плагина транспорта "*Can not update order, order status was changed in iikoFront*" где ключевое сообщение "*Current order status: New, new order status: Delivered*":

|  |
| --- |
| Code |
| ``` [2021-11-11 21:39:16,881]  INFO [11] - [CorrelationId: 1ca75b4c-4ee2-461f-aa5c-d2e69bcd68e1, Route: Orders/UpdateDeliveryStatus] Start updating the delivery status. [2021-11-11 21:39:16,928]  INFO [11] - [CorrelationId: 1ca75b4c-4ee2-461f-aa5c-d2e69bcd68e1, Route: Orders/UpdateDeliveryStatus] Current order status: New, new order status: Delivered. [2021-11-11 21:39:16,928]  WARN [11] - [CorrelationId: 1ca75b4c-4ee2-461f-aa5c-d2e69bcd68e1, Route: Orders/UpdateDeliveryStatus] Can not update delivery status: [Request: {   "orderId": "153d0559-9b45-f3f5-017d-0bcb49287695",   "deliveryStatus": 4,   "deliveryDate": "2021-11-11 21:38:46.105" }, Exception: Resto.Front.Api.iikoTransport.Exceptions.OrderValidationException: Can not update order, order status was changed in iikoFront: [OrderId: 153d0559-9b45-f3f5-017d-0bcb49287695].    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryStatusProcessor.Update(UpdateDeliveryStatusRequest request, CommandContextLogger log)    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryStatusProcessor.Process(UpdateDeliveryStatusRequest request, CommandContextLogger log)]. [2021-11-11 21:39:16,959] ERROR [11] - [CorrelationId: 1ca75b4c-4ee2-461f-aa5c-d2e69bcd68e1, Route: Orders/UpdateDeliveryStatus] Can not save problem about update delivery status: [Exception: Resto.Front.Api.Exceptions.EntityAlreadyInUseException: One or more objects used in edit session are already in use.  Server stack trace:     в Resto.Front.Api.V7Preview7.Editors.EditSessionWriter.LockEntities(ILockedObjectsToken lockedObjectsToken) в I:\BuildAgent\work\release-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\Editors\EditSessionWriter.cs:строка 109    в Resto.Front.Api.V7Preview7.OperationServiceInternal.SubmitChanges(IUser user, IEditSession editSession) в I:\BuildAgent\work\release-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\OperationServiceInternal.cs:строка 1985    в Resto.Front.Api.V7Preview7.OperationServiceInternal.Resto.Front.Api.IOperationServiceInternal.SubmitChanges(ICredentials credentials, IEditSession editSession) в I:\BuildAgent\work\release-installer\dev\iikoFront.Net\Api\Resto.Front.Api\V7Preview7\Operations.g.cs:строка 2427    в System.Runtime.Remoting.Messaging.StackBuilderSink._PrivateProcessMessage(IntPtr md, Object[] args, Object server, Object[]& outArgs)    в System.Runtime.Remoting.Messaging.StackBuilderSink.SyncProcessMessage(IMessage msg)  Exception rethrown at [0]:     в System.Runtime.Remoting.Proxies.RealProxy.HandleReturnMessage(IMessage reqMsg, IMessage retMsg)    в System.Runtime.Remoting.Proxies.RealProxy.PrivateInvoke(MessageData& msgData, Int32 type)    в Resto.Front.Api.IOperationServiceInternal.SubmitChanges(ICredentials credentials, IEditSession editSession)    в Resto.Front.Api.OperationServiceFacade.Resto.Front.Api.IOperationService.SubmitChanges(ICredentials credentials, IEditSession editSession) в I:\BuildAgent\work\release-installer\dev\iikoFront.Net\Api\Resto.Front.Api.V7Preview7\OperationsInterfaces.g.cs:строка 4254    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryStatusProcessor.SetSavingStatusProblem(Guid orderId, CommandContextLogger log)]. [2021-11-11 21:39:16,959] ERROR [11] - [CorrelationId: 1ca75b4c-4ee2-461f-aa5c-d2e69bcd68e1, Route: Orders/UpdateDeliveryStatus] Command processed with exception of type OrderValidationException.  Elapsed: 0 ms.  Message: Can not update order, order status was changed in iikoFront: [OrderId: 153d0559-9b45-f3f5-017d-0bcb49287695]. Resto.Front.Api.iikoTransport.Exceptions.OrderValidationException: Can not update order, order status was changed in iikoFront: [OrderId: 153d0559-9b45-f3f5-017d-0bcb49287695].    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryStatusProcessor.Update(UpdateDeliveryStatusRequest request, CommandContextLogger log)    в Resto.Front.Api.iikoTransport.UpdateOrder.UpdateDeliveryStatusProcessor.Process(UpdateDeliveryStatusRequest request, CommandContextLogger log)    в Resto.Front.Api.iikoTransport.Infrastructure.Commands.CommandProcessor`1.ProcessCommand(TRequest request, String route, Guid correlationId) ``` |

Изначально было сделано так, что оператор должен вручную переводить заказ в статус "Доставляется" ***"**OnWay**" - *"В пути"****, когда курьер его забирает, нажимая кнопку отправить в iikoFrnt.\
