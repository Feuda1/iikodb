---
title: Разбор основных ошибок iiko.biz
source: https://ru.iiko.help/articles/#!knowledgebase/513
publication: Knowledgebase
---

# Разбор основных ошибок iiko.biz

Любой разбор проблем с iiko.biz начинаем с состояния подключения к iiko.biz в бек офисе (есть еще jsp http://localhost:8080/resto/service/monitoring/iikoBizTestConnection.jsp) , но удобнее в беке т.к. там можно перезапустить слушателей

1.       Ошибка Delivery Man 400 в мобильном приложении:

Проверяем подключение к iiko.biz и есть ли лицензия на DM

Проверяем в iiko.biz в приложениях – отображается ли DM в списке, если не отображается – то там же нажимаем обновить подключения

![](_media/513-2020-01-24.png)

2.       Ошибка с отключением слушателей (RMS-47634)

Ошибка в jms логе будет такая:

2018-11-21 02:42:07,398 DEBUG <><><>[AMQP Connection 217.174.106.141:5671](ri.IikoBizMqReader) RabbitMQ channel was shut down.

com.rabbitmq.client.ShutdownSignalException: connection error

at com.rabbitmq.client.impl.AMQConnection.startShutdown(AMQConnection.java:868)

at com.rabbitmq.client.impl.AMQConnection.shutdown(AMQConnection.java:858)

at com.rabbitmq.client.impl.AMQConnection.handleFailure(AMQConnection.java:681)

at com.rabbitmq.client.impl.AMQConnection.access$400(AMQConnection.java:47)

at com.rabbitmq.client.impl.AMQConnection$MainLoop.run(AMQConnection.java:582)

at java.lang.Thread.run(Thread.java:745)

Caused by: java.net.SocketException: Unrecognized Windows Sockets error: 0: recv failed

at java.net.SocketInputStream.socketRead0(Native Method)

at java.net.SocketInputStream.socketRead(SocketInputStream.java:116)

at java.net.SocketInputStream.read(SocketInputStream.java:170)

at java.net.SocketInputStream.read(SocketInputStream.java:141)

at sun.security.ssl.InputRecord.readFully(InputRecord.java:465)

at sun.security.ssl.InputRecord.read(InputRecord.java:503)

at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:973)

at sun.security.ssl.SSLSocketImpl.readDataRecord(SSLSocketImpl.java:930)

at sun.security.ssl.AppInputStream.read(AppInputStream.java:105)

at java.io.BufferedInputStream.fill(BufferedInputStream.java:246)

at java.io.BufferedInputStream.read(BufferedInputStream.java:265)

at java.io.DataInputStream.readUnsignedByte(DataInputStream.java:288)

at com.rabbitmq.client.impl.Frame.readFrom(Frame.java:91)

at com.rabbitmq.client.impl.SocketFrameHandler.readFrame(SocketFrameHandler.java:164)

at com.rabbitmq.client.impl.AMQConnection$MainLoop.run(AMQConnection.java:578)

... 1 more

Либо такого вида ошибки:

2018-12-11 19:40:18,380 DEBUG <><><>[AMQP Connection 217.174.106.155:5671](ri.IikoBizMqReader) RabbitMQ channel for deliverySettings was shut down.\
com.rabbitmq.client.ShutdownSignalException: connection error

Поможет перезапуск очередей в состоянии подключения, либо если нет кнопки перезапуска слушателей – то нужен перезапуск сервера

![](_media/513-2020-01-24-1.png)

Данная ошибка влияет на работу доставочного АПИ и других подключенных приложений на iiko.biz

3.
