---
title: Разбор логов POS iikoCard
source: https://ru.iiko.help/articles/#!knowledgebase/507
publication: Knowledgebase
---

# Разбор логов POS iikoCard

*Если некорректно применилась маркетинговая схема, также смотрите [[Анализ лояльности]]:*

***Разбор логов POS iikoCARD5***

Удобнее всего разбирать логи в notepad++\
***Логи POS*** ***находятс******я*** в папке C:\Users\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\LogsЛоги разбиваются по объему - поэтому в папке могут быть логи ikoCard5-full.log, ikoCard5-full.log1 и далее по номерам \
БД POS (2 файла mdf и ldf) находятся в: *C:\Users\iikoCard5POS\AppData\Roaming\iiko\iikoCard5*

Папка PosOrder находится в C:\Users\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\

> [!WARNING]
> Если по каким-либо причинам удаляете БД POS - то обязательно делайте резервную копию БД и папки PosOrder

В некоторых случаях файлы логов, БД и всего каталога iikoCard5POS находятся по такому пути: *C:\Windows\ServiceProfiles\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\Logs*

Либо можно забрать логи из iiko.biz из раздела администрирования "Состояние POS"

Версию установленного POS можно посмотреть на iiko.biz в состоянии POS, в логе *iikoCard5-full.log:*\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2018-06-04 11:18:11,165 (258778424) [corpitPosScheduler_Worker-4] INFO - ****************************************************************************** 2018-06-04 11:18:11,165 (258778424) [corpitPosScheduler_Worker-4] INFO - Version 5.0.1765.1 started. 2018-06-04 11:18:11,165 (258778424) [corpitPosScheduler_Worker-4] INFO - ****************************************************************************** ``` |

Либо в списке установленных программ

> [!NOTE]
> 1. Если проблема с синхронизацией POS и iiko.biz достаточно логов POS сервера 2. Если проблемы с начислением/списанием бонусов, работой маркетинговых акций, гостями - то дополнительно нужно прикладывать логи кассы за этот день и указывать номер заказа и номер телефона или карты гостя и ссылку на маркетинговую акцию

Более подробно по п 1 - разбор ошибок синхронизации POS и iiko.biz:\
Ищем в логе ERROR и анализируем текст ошибки

***Пример синхронизации без ошибки из лога POS:***\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2018-03-19 15:36:02,469 (201474) [corpitPosScheduler_Worker-1] DEBUG - Sync has finished successfully: Guests: 1923 new, 119 updated, 0 bindings, Guest categories bindings: 260 Magnet cards 0 new, 0 updated, User wallets 0 new, 0 updated, Marketing campaigns: 1, Programs: 0, Wallets: 0, Marketing сampaign to wallet bindings: 1, New guest categories: 0, CouponSeries: 0 new / 0 updated, ``` |

***Пример неудачной синхронизации:***\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2019-01-31 06:45:25,599 (24051552) [corpitPosScheduler_Worker-2] WARN - Cannot establish initial RabbitMQ connection. RabbitMQ: Cannot establish connection with corpit:*****@posmq.iiko.biz:5671. None of the specified endpoints were reachable 2019-01-31 06:45:25,600 (24051553) [corpitPosScheduler_Worker-2] ERROR - RabbitMq command failed: RabbitMQ: Cannot establish connection with corpit:*****@posmq.iiko.biz:5671.. 2019-01-31 06:45:39,852 (24065805) [25] ERROR - Template:[Async http request failed: An error occurred while sending the request..] Values: System.Net.Http.HttpRequestException: An error occurred while sending the request. ---> System.Net.WebException: The remote name could not be resolved: 'iiko.biz' ``` |

Здесь проверяем состояние подключения к iiko.biz в бек офисе

***Пример ошибки когда побилась БД с заказами (папка PosOrder)***\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2019-02-05 22:06:55,728 (112882660) [21] ERROR - Unexpected exception while calling to POS API System.InvalidCastException: Unable to cast object of type 'LiteDB.EmptyPage' to type 'LiteDB.HeaderPage'. ``` |

Т.е. нужно начать с пустой БД. Если в БД POS остались исторические данные - то нужно прокачать заказы на сервер карда. Более подробно в статье [[Прогрузка данных из БД POS в Main]]\

***Если в логе ошибка пароля или получения настроек с фронта:***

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

Нужно переподключиться из чейна (если есть сеть) к iikoCard5 в беке, сохранить, провести репликацию со всеми точками сети чтобы новые пароли разошлись по сети, далее провести принудительную синхронизацию с фронта.

***Если в логе ошибка POS-сервер уже привязан к другой организации:***\

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` 2023-06-28 16:05:15,052 (718926) [72] WARN  - Recieved new login (new crm id) that differs from existing (old crm id). 2023-06-28 16:05:15,052 (718926) [72] ERROR - Update POS settings failed. iikoCard5.Pos.Common.Services.CorpitPosConfigurationService+WrongPosSettingsException: Внимание, POS-сервер уже привязан к другой организации. Если Вы хотите привязать POS-сервер к заданной организации необходимо зайти на iiko.Biz в раздел Администрирование -> Мониторинг POS-серверов и выполнить удаление данных POS-сервера    в iikoCard5.Pos.Common.Services.CorpitPosConfigurationService.ValidateSettings(CorpitPosSettings settings, PosSettings existingSettings)    в iikoCard5.Pos.Common.Services.CorpitPosConfigurationService.UpdateSettingsInternal(ISession session, CorpitPosSettings settings)    в iikoCard5.Pos.Common.Services.CorpitPosConfigurationService.<>c__DisplayClass12_0.<UpdateSettings>b__0(ISession session)    в iikoNet.Common.Hibernate.DAL.HibernateSessionManager.CallTransacted[TResult](Func`2 func, Boolean commit)    в iikoCard5.Pos.Common.Services.CorpitPosConfigurationService.UpdateSettings(CorpitPosSettings settings) ``` |

На сервере iikoCard, в разделе Администрирование -> Мониторинг POS-серверов нужно искать POS со старым crm id из ошибки. Если это невозможно сделать, то решение - Сбросить базу POS.

Действия:

* Остановить службу POS. (Службы -> iikoCardPOS Service -> Остановить).\
* Переместить БД POS (2 файла mdf и ldf) и каталог PosOrder в другое место.
* Запустить службу POS.
* Запустить принудительную синхронизацию данных POS в iikoFront.

БД POS (2 файла mdf и ldf) находятся в: *C:\Users\iikoCard5POS\AppData\Roaming\iiko\iikoCard5*

Папка PosOrder находится в C:\Users\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\

> [!WARNING]
> Если по каким-либо причинам удаляете БД POS - то обязательно делайте резервную копию БД и папки PosOrder

В некоторых случаях файлы логов, БД и всего каталога iikoCard5POS находятся по такому пути: *C:\Windows\ServiceProfiles\iikoCard5POS\AppData\Roaming\iiko\iikoCard5\Logs*

  Предварительно убедитесь что в беке РМС в настройках  iikoCard - расположение POS для касс указано верное значение.

***Примеры заказов на гостя (разбор случаев с начислением/списанием):***\
ищем по номеру заказа или по номеру телефона или карты в логе POS. копируем id заказа и находим все в документе.

Авторизация в логе на фронте будет выглядеть так:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2018-06-04 11:27:40,408] INFO [ 1] [PaymentInitializationController:InitializeIikoCard51PaymentItem] - AuthorizationData received: Credential 0801, SearchScope CardNumber. [2018-06-04 11:27:40,424] INFO [ 1] [CustomerToOrderBindingController:TryFindCustomer] - Try find customer. Credential = 0**1, SearchScope = CardNumber, IikoCard5Enabled = True [2018-06-04 11:27:41,072] INFO [ 1] [CustomerToOrderBindingController:TryFindCustomer] - Customer found in RMS. Name = Николай, Phone = +79******099 в логе POS по прокатке карты (searchScope CardTrack): 2018-06-04 11:27:41,178 (259348437) [22] DEBUG - Starting Authorize... 2018-06-04 11:27:41,192 (259348452) [22] DEBUG - Authorize for order 6141082f-d068-41ab-a5b5-b476bce39680, authData 0801 (searchScope CardTrack) 2018-06-04 11:27:41,410 (259348670) [22] DEBUG - Authorize result for order 1 (6141082f-d068-41ab-a5b5-b476bce39680): Николай (0c191b07-5aec-11e8-bd3c-0800273a0804, +79000000099): 0801(searchScope CardTrack),cardTrack:0801 ``` |

если ищем по номеру телефона то в логе будет: *searchScope Phone*

***Выдача лимитов по счету, бонусов:***\
в логе POS:\

2018-06-04 11:27:52,500 (259359760) [22] DEBUG - Update for order 1 (6141082f-d068-41ab-a5b5-b476bce39680), coupons , activated manual conditions , FixDiscounts

(состав заказа)\
2018-06-04 11:27:52,500 (259359760) [22] DEBUG - Order contains: [[{"amount":1,"comboInformation":null,"comment":null,"id":"c593099a-6703-40e6-a4d2-ade2268deb12","itemType":0,"parentId":null,"printTime":{"DateTime":"\/Date(1528100869000)\/","OffsetMinutes":180},"printTimeString":"04.06.2018 11:27:49","productCategory":"Категория1","productCode":"00002","productName":"БлюдоКатегории1","size":null,"sum":750.00,"sumAfterAllDiscounts":750.00,"sumAfterDiscount":750.00},{"amount":1,"comboInformation":null,"comment":null,"id":"e0cd3abc-0b24-4d41-86c1-54e647039cab","itemType":0,"parentId":null,"printTime":{"DateTime":"\/Date(1528100869000)\/","OffsetMinutes":180},"printTimeString":"04.06.2018 11:27:49","productCategory":"Чай","productCode":"00004","productName":"Чай1","size":null,"sum":350.00,"sumAfterAllDiscounts":350.00,"sumAfterDiscount":350.00}]]. Total sum: 1100,00, with discount: 1100,00\
(расчет программ)

2018-06-04 11:27:52,512 (259359771) [22] INFO - Бонусы: OfflineStatus=online, no exchange for 273 s, ProgramType=Bonus, Limit(D/W/M)=null/null/null, AllowMinus=False, WhatToPay=OnlySelected. Payment limit strategy: OnlineLimitStrategy.\
2018-06-04 11:27:52,523 (259359783) [22] INFO - PaymentAction (9a832963-656f-11e8-80e1-d8d38565926f): there are products filtered out by mask: were 2, became 1.\
Filtered out products: aftDisc 350,00/toClaim 350,00/1 | Чай1(00004) | 350,00/1].

(дневные/недельные/месячные лимиты)\
2018-06-04 11:27:52,523 (259359783) [22] INFO - Time limit 2 147 483 647,00, Order (masks) limit 750,00, Payment percent limit 750,00, Balance limit 750,00, user balance 2575,00000.\
2018-06-04 11:27:52,523 (259359783) [22] INFO - RefillWalletPercentAction 979571e1-656f-11e8-80e1-d8d38565926f: there are products filtered out by mask: were 2, became 1.\
Filtered out products: aftDisc 350,00/toClaim 350,00/1 | Чай1(00004) | 350,00/1].

(итоговый результат)\
2018-06-04 11:27:52,700 (259359959) [22] INFO - Loyalty result for order 6141082f-d068-41ab-a5b5-b476bce39680, guest 0c191b07-5aec-11e8-bd3c-0800273a0804:\
CanPayFromWallet (Бонусы - 9a832963-656f-11e8-80e1-d8d38565926f),limit 750,00 from wallet 998cdb07-58ea-493b-ac1a-dbac376e0049,allow minus False,real 2 575,00;\
AddMoneyInWallet (Бонусы - 979571e1-656f-11e8-80e1-d8d38565926f),87,50 to 0c191b07-5aec-11e8-bd3c-0800273a0804,wallet Бонусы(8e9daefb-5ae8-11e8-80cd-d8d385655247)\
<no manual conditions>.

Для денежных программ: OfflineStatus=online - POS в режиме онлайн, no exchange for 273 s, ProgramType=Bonus - тип программы, Limit(D/W/M)=null/null/null - лимит в день, неделю, месяц, AllowMinus=False - НЕ разрешено уходить в минус, WhatToPay=OnlySelected - оплачивать только выбранные товары. Payment limit strategy: OnlineLimitStrategy - оплата в режиме онлайн.

Если не выдались лимиты (например по времени):\
первой строкой - как выглядит программа корпита - например задан лимит оплаты в день 170 рублей Limit(D/W/M)=170,0/null/null\
2019-03-15 08:08:58,225 (127786) [22] INFO - Корпоративное питание: OfflineStatus=online, no exchange for 100 s, ProgramType=Money, Limit(D/W/M)=170,0/null/null, AllowMinus=True, WhatToPay=All, NeedVerifyGuest=False. Payment limit strategy: OnlineLimitStrategy.\
второй строкой какие лимиты выдались гостю - Time limit 0,00, - т.е. не выдался лимит в 170 р - заводим задачу в таком случае\
2019-03-15 08:08:58,252 (127813) [22] INFO - Time limit 0,00, Order (masks) limit 0,00, Payment percent limit 0,00, NeedVerifyGuest FalseWithout balance check.\
должно быть так:\
2019-03-15 10:46:47,848 (7049665) [7] INFO - Time limit 170,00, Order (masks) limit 170,00, Payment percent limit 170,00, NeedVerifyGuest FalseWithout balance check.\
CanPayFromWallet (Корпоративное питание - 8dcd9450-31c0-11e7-80df-d8d38565926f),limit 170,00 from wallet 76cf6ebf-34ee-11e7-80df-d8d38565926f,allow minus True,real -100,00;

> [!NOTE]
> Применение маркетинговых акций в заказе и их проверка - проверять по статье 529 БЗ

Пример оплаты бонусами в cash-server.log:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2018-06-04 11:27:50,380] DEBUG [12] [OrderService:ProcessPaymentsItems] - Processing payment item [191495e7-89fe-440c-8610-779eeabefc99], type [Бонусы iikoCard] for order [6141082f-d068-41ab-a5b5-b476bce39680] [2018-06-04 11:27:50,412] DEBUG [12] [PaymentItem:Process] - Processing IikoCard51PaymentItem[191495e7-89fe-440c-8610-779eeabefc99] of type [cc2f93b4-29ff-4427-bb84-a7d461718b79] [2018-06-04 11:27:50,454] DEBUG [12] [IikoCard51PaymentItem:PerformTransaction] - Performing transaction. Card: [0801], order id: [6141082f-d068-41ab-a5b5-b476bce39680], sum: [750.00] ``` |

Оплата в логе POS:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` 2021-06-02 16:53:30,133 (110157500) [77] DEBUG - Template:[{message}] Values:[Starting Pay...]  2021-06-02 16:53:30,133 (110157500) [77] DEBUG - Pay for order 4686835e-a32d-4640-a7c8-ba414415611f, terminalId 82d4d8bb-311d-4238-a2ec-78b98777322d, payments WalletId:5f850000-90a3-0025-03b8-08d8ead1f434 Sum:478,00. ``` |

Пример ввода купона в логе POS:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` DEBUG - Update for order 47 (7d36de4e-a1d9-4102-a746-7a2078d33cfb), coupons 044754, activated manual conditions , None ``` |

\

**Слетают скидки в заказах созданных через Cloud API при их редактировании на фронте:**

Если в логе есть такая запись в расчете лояльности:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` 2024-11-27 12:18:04,003 (61983821) [11] DEBUG - Template:[{message}] Values:[Starting UpdateOrder...]2024-11-27 12:18:04,005 (61983824) [11] DEBUG - Update for order 21140 (328e1250-0706-4a19-abf6-b8545a976929), coupons NT11, activated manual conditions , None, terminalId c842c43f-5049-4ef3-8f4e-82d31c92dca82024-11-27 12:18:04,020 (61983839) [11] INFO  - Loyalty will not be calculated because order (-1663399778) has fixed iikoCard discounts (created through biz.API). ``` |

\

То это означает что заказ пришел с зафиксированными скидками, которые на фронте не отменить вручную. Единственный вариант сейчас менять состав заказа или применять/убирать другие скидки - это редактирование заказа через cloud CC

\
