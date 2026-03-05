---
title: Эквайринг UCS
source: https://ru.iiko.help/articles/#!knowledgebase/416
publication: Knowledgebase
---

# Эквайринг UCS

\

Работает в версиях 4.0 и выше. 



> [!WARNING]
> Работает в х86. Если установлено на х64 можно попробовать запустить фронт как 32-х битное приложение (статья [[Запуск приложений в x64 среде]]). Вероятность того, что будет работать нормально 90%



Настройка микромодуля UCS (для клиентов - выполняется специалистами UCS)

1. Установить приложенный [driver-ucs-mm](_media/driver-ucs-mm.zip) драйвер. По умолчанию он встанет в c:\Program Files (x86)\UCS\UCS\_MM-P
2. В эту папку скопировать конфиги custom.cfg и customef.cfg. При необходимости поменять ком-порт в custom.cfg. Возможно также придётся заменить содержимое дефолтного файла micromgl.cfg на custom.cfg
3. Зарегистрировать com-драйвер [UCS\_MA.ocx](_media/driver-ucs-mm.zip) (с помощью команды regsvr32) Как показывает практика сотрудники банка забывают это сделать в 90% случаев



Настройка API- плагина UCS

1. Получить лицензию на модуль «paymentPluginUCS» (id 0021007008).
2. Установить плагин Resto.Front.Api.PaymentSystem.UcsAcquiring в папку Front.net/Plugins/Resto.Front.Api.PaymentSystem.UcsAcquiring. (С учетом статьи [[Пути API плагинов фронт]])
3. В файле Resto.Front.Api.PaymentSystem.UcsAcquiring.dll.config ([пример конфига - во вложении](/resources/Storage/Resto.Front.Api.PaymentSystem.UcsAcquiring.dll.config)) задать актуальные данные: путь к установленному драйверу, TerminalId, имя cfg-файла.
4. Запустить iikoFront.Net. Cделать сверку (инкассацию) для проверки связи            (Экран "Доп. операции" -> "Плагины" -> "UCS: инкассация").
5. Добавить в BackOffice соответствующий внешний тип оплаты.

Теперь на экране оплаты добавится новый безналичный платеж.\
Если на каком-либо этапе возникнут проблемы, собрать *cash-server.log и plugin-Resto.Front.Api.PaymentSystem.UcsAcquiring.log* и завести заявку с описанием проблемы.



 



**Дополнительно:**



1. Нельзя одновременно выполнять служебные операции и общаться с фронтом. фронт надо перезапускать (Если делали инкассацию с пинпада или общались с пин-падом через утилиту ucs, то фронт лучше перезапустить)
2. На принтер самого пинпада печатаются только служебные операции. чеки оплаты печатаются на принтер квитанций
3. Операции В ДОП -> Плагины -> UCS печатаются на принтер отчетов.  Баг **RMS-36871**

**Дополнение от нашего партнера - Интрио:\** Подключали несколько раз банковские терминалы UCS. Хотел бы поделиться информацией, вдруг кому поможет. Просьба добавить её в 416 статью



Файл конфига во вложении, там описаны все блоки. Работает как с COM подключением так и с LAN, надо лишь заменить 2 параметра.



Как проверить работает ли пинпад или нет:



      1) ставим программу [driver-ucs-mm](_media/driver-ucs-mm.zip)



      2) закидываем файл [micromgl.cfg](/resources/Storage/micromgl.cfg) и eftpos.cfg в c:\Program Files                                          (x86)\UCS\UCS\_MM-P\



      3) в micromgl.cfg меняем нужные параметры



      4) запускаем cmd от Имени администратора, переходим в каталог c:\Program                  Files (x86)\UCS\UCS\_MM-P\BIN\



Вводим команду ucs\_dt.exe 1234 #, 



где 1234 - id банковского терминала. Обычно 8 цифр, например 77121598



нажимаем enter и должна пройти сверка итогов на пинпаде...



Если этого не происходит и в логах есть ошибка [MicroS] ReadBlock: 5X00199990172009

Ошибка соединения с Хостом TC0



Логи надо смотреть в *C:\Program Files (x86)\UCS\UCS\_MM-P\BIN\ucs\_comm.log*



\* Данная ошибка означает, что терминал не может соединиться с публичными адресами банка



или ошибка



*5X00771215902208Invalid messages sequence [L:04]*



Данная ошибка возникает если пинпад не может достучаться до терминала по COM порту.



Заметки по UCS:



* На пинпаде банковского терминала пароль для сверки итогов 000000



* Менять ip адрес на пинпаде можно, но после сверки итогов он сбросится на начальный.
* Для смены сетевых настроек надо обращаться в банк. Часто меняют данные по телефонному звонку.



 



**Известные проблемы:**



Перестает работать плагин, в логе плагина запись вида:



|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR [ 1] - Couldn't create plugin instance, constructor thrown an exception: System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> System.InvalidOperationException: No unity section defined    at Resto.Framework.Common.UnityHelper.GetFactoryContainer() in p:\BuildAgent\work\master-installer\dev\Framework\dev\Net\Resto.Framework\Src\Common\Helpers\UnityHelper.cs:line 27    at Resto.Framework.Common.LogFactory.get_Instance() in p:\BuildAgent\work\master-installer\dev\Framework\dev\Net\Resto.Framework\Src\Common\Log\LogFactory.cs:line 12 ``` |



 



Ошибка говорит о том, что файл по пути ниже  стал невалидным:\
 *%appdata%\iiko\CashServer\EntitiesStorage\Plugins\Resto.Front.Api.PaymentSystem.UcsAcquiring\UcsAcquiringInfo.xml*\
 Там хранится номер последнего чека. И почему-то этот файл не может сериализоваться.



Проблему клиента можно решить удалением данного файла (*UcsAcquiringInfo.xml*), чтобы автоматика его заново создала. Или приведением его в валидный вид.
