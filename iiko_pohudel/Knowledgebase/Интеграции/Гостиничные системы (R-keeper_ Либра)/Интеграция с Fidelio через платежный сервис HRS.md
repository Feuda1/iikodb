---
title: Интеграция с Fidelio через платежный сервис HRS
source: https://ru.iiko.help/articles/#!knowledgebase/467
publication: Knowledgebase
---

# Интеграция с Fidelio через платежный сервис HRS

Установка драйвера
==================

 Для интеграции с фискальным сервисом драйвер не требуется. Протокол взаимодействия с фискальным сервисом реализован в коде iiko (файлы agent.dll, Resto.CashServer.Devices.dll, Resto.CashServer.PaymentSystem.Hrs.dll)

Настройка типа оплаты
=====================

После запуска фронта с установленным плагином должен быть доступен для добавления новый тип оплаты. В iikoOffice добавляем новый тип оплаты: Тип - внешний тип оплаты (External payment type), NonCashType=Оплата счета на комнату, отмечает галочку "Является фискальным"

\

в файле **config.xml** необходимо отключить проверку на задвоение, т.к. эта функция уже реализована в фискальном сервисе

|  |
| --- |
| `<checkDuplicatePrint>false</checkDuplicatePrint>` |

Настройка виртуального ФР
=========================

\

\

Необходимо включить чекбоксы "Эмулировать печать чеков", "Печатать блюда на чеке", "Печатать НДС".

Настройка плагина
=================

Скопировать папку Plugin.Front.Hrs в C:\Program FIles\iiko\iikoRMS\Front.Net\Plugins\

Настроить конфигурационный файл %appdata%\iiko\CashServer\Hrs.front.config.xml (будет создан при первом запуске фронта после копирования плагина)

|  |
| --- |
| `<?xml version="1.0"?>`  `<Config xmlns:xsd="`[http://www.w3.org/2001/XMLSchema"](http://www.w3.org/2001/XMLSchema) `xmlns:xsi="`[http://www.w3.org/2001/XMLSchema-instance"](http://www.w3.org/2001/XMLSchema-instance)`>`  `<Host>127.0.0.1` `</Host>`  `<Port>5197</Port>`  `<SalesOutletId>1</SalesOutletId>`  `<LineWidth>42</LineWidth>`  `<Taxes>`  `<Item>`  `<Index>0</Index>`  `<TaxRate>10.0</TaxRate>`  `</Item>`  `<Item>`  `<Index>1</Index>`  `<TaxRate>21.0</TaxRate>`  `</Item>`  `<Item>`  `<Index>2</Index>`  `<TaxRate>15.0</TaxRate>`  `</Item>`  `<Item>`  `<Index>3</Index>`  `<TaxRate>0.0</TaxRate>`  `</Item>`  `</Taxes>`  `<PaymentTypes>`  `<Item>`  `<Id>8a265996-1cfc-4257-97a1-b8fc417c7fa8</Id>`  `<Name>Voucher 500,-</Name>`  `<Number>1</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>9aab060b-d076-44f4-9174-f1228bc5b600</Id>`  `<Name>Lunch (discount)</Name>`  `<Number>2</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>19b5de80-9569-4fd8-9cc3-ec7f40ed1e28</Id>`  `<Name>Lunch</Name>`  `<Number>3</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>5b63d67a-522e-4af2-bbce-7cb6835fb081</Id>`  `<Name>Credit</Name>`  `<Number>4</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>277f2ebe-5244-4e0d-bf4a-81b9596d6a4c</Id>`  `<Name>Credit (discount)</Name>`  `<Number>5</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>dcecdc0b-14e0-4a0d-8736-f9ea4cbc82a3</Id>`  `<Name>Credit refill</Name>`  `<Number>6</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>8e53385f-fa71-49a9-beff-eaf7e2b64d95</Id>`  `<Name>Credit refill (discount)</Name>`  `<Number>7</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>3bb502c1-d599-422f-8d0f-f8880ee5ebf5</Id>`  `<Name>AMEX</Name>`  `<Number>8</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>a2cae4a3-ef79-47eb-810e-2a653a2b54be</Id>`  `<Name>VISA</Name>`  `<Number>9</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>a27ccd50-cf2a-4db2-9772-9fb47e11e64f</Id>`  `<Name>Maestro</Name>`  `<Number>10</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>37e9accb-b03f-4d25-af6c-d9ae93499e45</Id>`  `<Name>Faktura</Name>`  `<Number>11</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>09322f46-578a-d210-add7-eec222a08871</Id>`  `<Name>Cash</Name>`  `<Number>12</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>e94461b0-b4e1-40a9-a8ab-ed45ff12a20d</Id>`  `<Name>Invent</Name>`  `<Number>13</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>722bb5bc-43b2-48e3-85df-7f42b73808c2</Id>`  `<Name>Odpis snidani</Name>`  `<Number>14</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>190e22fd-ee00-4596-9486-9cf747af3fbe</Id>`  `<Name>Emplyee Meal</Name>`  `<Number>15</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `<Item>`  `<Id>00e7db93-2984-4d65-99ef-e146b0e1a0e2</Id>`  `<Name>Оплата на комнату</Name>`  `<Number>16</Number>`  `<SendToHrs>true</SendToHrs>`  `</Item>`  `</PaymentTypes>`  `<AdditionalTextInHeader />`  `<AdditionalTextInFooter>``Комната``: {0}`  `Гость: {1}`  `</AdditionalTextInFooter>`  `</Config>` |

**Host, Port** - Адрес и порт фискального сервиса HRS. Используется только при работе с виртуальным ФР, иначе настройки берутся из свойств ФР в iikoOffice

**SalesOutletId** - ID точки продажи. Должен быть разным для плагинов, установленных на разных фронтах.

**LineWidth** - ширина строки в символах. Используется при передаче образа закрытого чека (только для транзакций, закрытых на комнату гостя).

**Taxes** - список налоговых ставок. Используется только при работе с виртуальным ФР. Если же к фискальному сервису подключен ФР, то список налоговых ставок запрашивается из ФР

**AdditionalTextInHeader, AdditionalTextInFooter** - дополнительный текст в шапке и подвале чека. Допустимо использовать подстановки: {0} - номер комнаты, {1} - имя гостя

**SendToPms** - отправлять ли оплату в отельную систему Pms

**SendToFiscal** - отправлять ли оплату в фискальник

**NumberOfCopies**-количество чеков при оплате данным типом оплаты. Если комбинированная оплата, то выбирается максимальное количество чеков

**Настройки в конфиге верхнего уровня:**

**PrintZReport**-отправлять ли в фискальный сервис команду печати Z-отчета

**PrintXReport**-отправлять ли в фискальный сервис команду печати X-отчета

**DefaultOperationTimeoutInMs** - таймаут выполнения всех команд, за исключением X,Z отчета

**Encoding**-номер или название кодовой страницы при преобразовании строк в массив байт

**ConfirmExtraCopies** - подтверждать печать дополнительных чеков, если из больше одного

**Настройка при работе нескольких касс**

На каждой кассу нужно скопировать плагин и настроить конфигурационный файл. Конфигурационные файлы, скорее всего, будут полностью одинаковыми за исключением поля SalesOutletId (ID точки продажи)

 

**Ошибки в работе и решение проблем:**

Если при оплате получаете ошибку вида Expected 9 fields, but 10 fields received, это означает , что данная версия сервиса HRS присылает больше параметров чем мы обрабатываем и нужно для связки.

Для исключения этоой проблемы В конфиг добавлен новый параметр IgnoreFieldsExcess.\
 Для отключения контроля превышения параметров в ответе, необходимо дописать в конфиг фронта <IgnoreFieldsExcess>true</IgnoreFieldsExcess> .
