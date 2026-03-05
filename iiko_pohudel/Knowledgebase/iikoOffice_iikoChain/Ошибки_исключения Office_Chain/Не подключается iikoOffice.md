---
title: Не подключается iikoOffice
source: https://ru.iiko.help/articles/#!knowledgebase/232
publication: Knowledgebase
---

# Не подключается iikoOffice

В логе офиса backlog.log (*%appdata%\iiko\Rms\back-log.log*) записи вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [13:35:35,359] WARN [13] [RemoteMethodCaller:CallErrorHandler] - Service call failed Resto.Data.ConnectionException: CONNECTION_ERROR ---> System.Net.WebException: Unable to connect to the remote server ---> System.Net.Sockets.SocketException: Невозможно выполнить операцию на сокете, т.к. буфер слишком мал или очередь переполнена ХХХ.yyyy.ZZZ.NNN:8080 at System.Net.Sockets.Socket.DoConnect(EndPoint endPointSnapshot, SocketAddress socketAddress) at System.Net.Sockets.Socket.InternalConnect(EndPoint remoteEP) at System.Net.ServicePoint.ConnectSocketInternal(Boolean connectFailure, Socket s4, Socket s6, Socket& socket, IPAddress& address, ConnectSocketState state, IAsyncResult asyncResult, Int32 timeout, Exception& exception) --- End of inner exception stack trace --- at System.Net.HttpWebRequest.GetRequestStream(TransportContext& context) at System.Net.HttpWebRequest.GetRequestStream() at Resto.Data.RemoteMethodCaller.SendRequest(ServerSession session, Object[] args, Boolean enableWarnings, Guid callId) at Resto.Data.RemoteMethodCaller.<>c__DisplayClass9`1.<CallAsync>b__8(Object ) --- End of inner exception stack trace --- ``` |

Просмотреть в журнале событий виндовс, какие процессы вызывают сетевые ошибки.

Отключить сервисы пиринговых сетей (в нашем случае сеть заспамилась сервисом uTorrent).

Отключить сервис uTorrent и предложить клиенту поставить запятую в предложении: "Развлекаться нельзя работать"

Также смотрите статью базы знаний [[Бэк или фронт не подключаются к серверу]]
