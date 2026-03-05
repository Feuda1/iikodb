---
title: UCS
source: https://ru.iiko.help/articles/special-iiko/ucs
publication: Специальные решения iiko
---

# UCS

Разработчик плагина: iiko

Исходные требования
-------------------

* На кассовом терминале iiko должен быть установлен модуль CheckOut с оплаченной лицензией.
* В папке C:\Program Files\iiko\iikoRMS\Front.net\Plugins имеется плагин интеграции Resto.Front.Api.PaymentSystem.UCSAcquiring и его начальная конфигурация в файле Resto.Front.Api.PaymentSystem.UCSAcquiring.config.

Зоны ответственности
--------------------

Установка интегрированного решения UCS состоит из двух частей.

* Подключение терминала приема банковских карт, установка и настройка коммуникационной библиотеки "МикроМодуля UCS".
  → Выполняется техническим специалистом компании UCS.
* Установка и настройка плагина интеграции iiko.
  → Выполняется специалистом технической поддержки iiko.

Установка МикроМодуля UCS
-------------------------

Проверьте успешную установку с помощью тестовой утилиты. Для этого запустите iiko\_test.bat в папке C:\UCS\BIN. На терминале приема банковских карт выполнится инкассация.

Успешное выполнение тестовой утилиты гарантирует полную готовность терминала и "МикроМодуля UCS" к настройке интерфейса на стороне iiko.

Передайте специалисту iiko следующие параметры:

* Терминал компании UCS. Интерфейс интеграции "EFTPOS UCS".
* Значение идентификатора установленного терминала (TID) — 8 цифр.
* Каталог установки микромодуля. Типовое значение C:\UCS\.

По согласованию с UCS, "МикроМодуль UCS" может установить специалист технической поддержки iiko. Подробнее смотрите в главе [[UCS]].

Настройка iiko
--------------

1. В каталоге C:\Program Files\iiko\iikoRMS\Front.net\Plugins необходимо внести изменения в конфигурацию плагина Resto.Front.Api.PaymentSystem.UCSAcquiring.config. Ниже приведен **пример** **заполнения** конфигурационного файла. Параметры, которые нужно изменить: каталог установки микромодуля, TID терминала и файл конфигурации микромодуля.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.PaymentSystem.UcsAcquiring.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.PaymentSystem.UcsAcquiring.Properties.Settings>             <setting name="Directory" serializeAs="String">                 <value>C:\UCS\BIN</value>             </setting>             <setting name="TerminalId" serializeAs="String">                 <value>19999907</value>             </setting>             <setting name="PaymentSystemName" serializeAs="String">                 <value>Платежная система UCS</value>             </setting>             <setting name="Config" serializeAs="String">                 <value>micromgl.cfg</value>             </setting>             <setting name="PrintCheque" serializeAs="String">                 <value>True</value>             </setting>         </Resto.Front.Api.PaymentSystem.UcsAcquiring.Properties.Settings>     </applicationSettings> <startup><supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2"/></startup></configuration> ``` |

1. Запустите кассу, введите пин-код или прокатайте карту сотрудника, перейдите в основное меню, затем в раздел **Дополнения**:
   ![](_media/UCS 01.png)
   и выберите **UCS Инкассация**.
   Терминал должен выполнить инкассацию.
2. Настройте тип оплаты. Для этого перейдите в офисное приложение и выберите пункт меню **Типы оплат**, нажмите **Добавить**.\
   ![](_media/UCS 02.png)\
   Выбираем **Внешний тип оплаты** и **Платежную систему UCS**.
3. Выполняем тестовую оплату на терминале.

Установка МикроМодуля UCS. Дистрибутивы и инструкции
----------------------------------------------------

* Консультацию и помощь в установке оказывает техническая поддержка компании UCS. Для этого отправьте сообщение на электронную почту pcpos@ucscards.ru. При обращении необходимо указывать TID терминала и контакты для обратной связи.
* При согласовании интеграции фиксируется физический тип интерфейса:
  + COM-порт;
  + USB;
  + TCP/IP;
  + USB\_ONLY.
* Дистрибутивы "МикроМодуля UCS" размещены на публичном ресурсе: <https://posconfig.ucscards.ru/downloads/MicroModule/>. Для доступа используйте имя пользователя "ucs" и пароль "ucsucs".

В зависимости от типа физического интерфейса и модели терминала необходимо выбрать каталог для скачивания дистрибутива. Выполните инструкцию из того же каталога.

Например:

* Интерфейс TCP/IP:
  + <https://posconfig.ucscards.ru/downloads/MicroModule/IP/>
  + Дистрибутив: MM220202\_IP.zip
  + Инструкция: Install\_MM\_IP.docx
* Интерфейс USB. Терминал Ingenico.
  + <https://posconfig.ucscards.ru/downloads/MicroModule/USB/Ingenico/>
  + Дистрибутив: MM220202\_USB\_IN.zip \
  + Инструкция: Install\_MM\_USB\_Ingenico.docx

