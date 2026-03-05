---
title: Inpas Dual Connector
source: https://ru.iiko.help/articles/#!knowledgebase/406
publication: Knowledgebase
---

# Inpas Dual Connector

Доступен в версиях 3.8.5 и выше

Инструкция по настройке:

Выделенное красным должны сделать банковские специалисты:\
Установить DualConnector с <https://owncloud.itgrp.ru/index.php/s/x1qolROTa79MN71> .  Настроить необходимые данные в DualConnector.xml (com-порт, уровень логирования и т.д.)\
Скопировать в c:\Program Files (x86)\iikoRMS\Front.Net\Plugins\Resto.Front.Api.PaymentSystem.DualConnector\ (в версиях до 4.2.x включительно c:\Program Files (x86)\iikoRMS\Front.Net\Plugins\) содержимое Resto.Front.Api.PaymentSystem.DualConnector, который публикуется вместе со сборкой.

В конфиге \Plugins\Resto.Front.Api.PaymentSystem.DualConnector.dll.config задать\
Путь к установленному DualConnector\
TerminalId (при внедрении его узнать у банковских специалистов, для тестового пинпада iiko он 40000031) и прочие параметры\
Прочие параметры при необходимости\
Запросить лицензию inpas 0021005008 (означает заказываете лицензию Plugin\
INPAS DualConnector у ваших персональных менеджеров), установить её\
Запустить фронт.\
В бэке появится тип "внешняя оплата" Inpas Dual Connector, создать её (рисунок во вложении)

![](_media/407-2020-01-21.png)

Конфиги DualConnector.xml:

При подключении через USB (DualConnector.xml):\
<ROOT>\
    <LOG>\
        <TYPE>DEBUG</TYPE>\
    </LOG>\
    <DEVICES>\
        <DEVICE>\
            <TYPE>TERMINAL</TYPE>\
            <CONNECTION>\
                <TYPE>USB</TYPE>\
                <PORT>COM9</PORT>\
                <BAUDRATE>9600</BAUDRATE>\
            </CONNECTION>\
            <SA>\
                <WAITACK>6</WAITACK>\
                <WAITPACKET>45</WAITPACKET>\
            </SA>\
        </DEVICE>\
    </DEVICES>\
    <OUTPUT>\
        <SSL>OFF</SSL>\
        <CHECKNAME>OFF</CHECKNAME>\
        <CERTNAME>Server sertificate</CERTNAME>\
    </OUTPUT>\
</ROOT>

При подключении через Wi Fi (DualConnector.xml):\
<ROOT>\
<LOG>\
<TYPE>Advanced</TYPE>\
</LOG>\
<DEVICES>\
<DEVICE>\
<TYPE>TERMINAL</TYPE>\
<CONNECTION>\
<TYPE>IP</TYPE>\
<IPADDR>192.168.145.230:27015</IPADDR>\
</CONNECTION>\
<SA>\
<WAITACK>6</WAITACK>\
<WAITPACKET>45</WAITPACKET>\
</SA>\
</DEVICE>\
</DEVICES>\
<OUTPUT>\
<SSL>OFF</SSL>\
<CHECKNAME>ON</CHECKNAME>\
<CERTNAME>Server sertificate</CERTNAME>\
</OUTPUT>\
</ROOT>

Возможные проблемы, пути решения:

Изначально была проблема связи: "код ошибки 13"\
Решено переустановкой DualConnector и\
регистрацией вручную в cmd\
C:\Program Files (x86)\INPAS\DualConnector\\
regasm DualConnector.dll \codebasel

Хотелось бы добавить пару моментов:\
На кассе помимо DualConnector’а стоял драйвер Smart Connector. Сотрудник банка утверждал, что они иногда конфликтуют, поэтому мы его снесли.\
В файле DualConnector.xml был параметр скорости <BAUDRATE>115200</BAUDRATE>. Его удалили, т.к. это от COM порта\
Скорее всего одно из этих действий помогло. Проверяли запуском файла test.bat из папки дуалконнектора – терминал начинал ругаться на несоответствие каких-то ID, что говорило как минимум о том, что есть связь между DualConnector’ом и пинпадом\
Сообщение о лицензии на пинпаде решается звонком в ТП банка
