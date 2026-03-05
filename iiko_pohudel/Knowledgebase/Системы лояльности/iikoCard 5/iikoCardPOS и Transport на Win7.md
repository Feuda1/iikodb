---
title: iikoCardPOS и Transport на Win7 
source: https://ru.iiko.help/articles/#!knowledgebase/601
publication: Knowledgebase
---

# iikoCardPOS и Transport на Win7 

В статье разобраны обходные способы (WA) для работы iikoCardPOS на ПК с ОС Win 7.

Лучший способ это использовать ОС Win 10 и выше.

\

**Не устанавливается POS-сервер 0x8000fff Разрушительный сбой**\

\

Проверьте настройки TLS/SSL в свойствах Интернета:

Установщики часто используют системные компоненты Windows (WinHTTP/WinInet) для сетевых запросов, которые зависят от настроек Internet Explorer/Edge (даже если вы не используете эти браузеры). Для современных серверов требуются защищенные протоколы, такие как TLS 1.2 или TLS 1.3. Более старые протоколы (SSL 3.0, TLS 1.0, TLS 1.1) часто отключены на серверах или в самой Windows по соображениям безопасности.

Как проверить:

Нажмите Win + R, введите inetcpl.cpl и нажмите Enter.

Перейдите на вкладку "Дополнительно".

Прокрутите список до раздела "Безопасность".

Убедитесь, что установлены флажки "Использовать TLS 1.2" и, при наличии, "Использовать TLS 1.3".

Лучше всего снять флажки для SSL 2.0, SSL 3.0, TLS 1.0 и TLS 1.1 (если они существуют), поскольку они считаются небезопасными и могут вызывать конфликты.

Нажмите "Применить" и "ОК".

Попробуйте запустить программу установки еще раз.

\

**The remote certificate is invalid**\

Ошибка в логе POS:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR - Uniform synchronization failed. RabbitMqClient.RabbitMqConnectionException: RabbitMQ: Cannot establish connection  with corpit:*****@posmq.iiko.biz:5671. ---> RabbitMQ.Client.Exceptions.BrokerUnreachableException:  None of the specified endpoints were reachable ---> System.AggregateException:  One or more errors occurred. ---> System.Security.Authentication.AuthenticationException:  The remote certificate is invalid according to the validation procedure. ``` |

\
\

Ошибка в логе фронтового плагина транспорта:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` ERROR [32] - Error handshake:  The remote certificate is invalid according to the validation procedure ``` |

\

Сертификаты которые были установлены в Windows 7 больше не действуют, и требуют обновления. \

Ниже приведены возможные варианты решения:\

1) Установка [обновления](https://support.microsoft.com/ru-ru/topic/%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%BA%D0%B0-%D1%81%D1%80%D0%BE%D1%87%D0%BD%D1%8B%D1%85-%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9-%D0%B4%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D1%85-%D0%BA%D0%BE%D1%80%D0%BD%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D0%B2-%D0%B4%D0%BB%D1%8F-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B-%D0%BA%D0%BE%D1%80%D0%BD%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D0%B2-windows-%D0%B2-windows-a4ac4d6c-7c62-3b6e-dfd2-377982bf3ea5) ОС Win. Возможно установка обновлений из [статьи tls](https://docs.microsoft.com/en-us/dotnet/framework/network-programming/tls) решит проблему.\

Попробуйте установить обновление - Windows6.1-KB3004394-v2\
Так же ознакомьтесь со [статьей по обновлению сертификатов](https://zen.yandex.ru/media/id/5c20b39e88825a00ab2ea494/perestali-otkryvatsia-mnogie-saity-na-windows-7-i-oshibki-podkliucheniia-kak-ispravit-obnovit-sertifikaty-615962ab2182a53acd7b48cb)  \

\

2) Вручную добавить в систему корневой сертификат центра сертификации Let’s Encrypt:

\

- Скачиваем и сохраняем корневой сертификат компании "Let`s Encrypt" по ссылке https://letsencrypt.org/certs/isrgrootx1.pem\
! Внимание! Может выползти предупреждение о недоверии этому сайту - переживать не стоит, эта ссылка официальная (можно проверить с другого компьютера по-новее, браузер предупреждений не выдаст)

- Открываем командную строку cmd.exe в режиме администратора и выполняем команду:\
certutil -addstore -f "Root" <pathtocertificatefile>

, где <pathtocertificatefile> - полный путь к скаченному сертификату, например c:\certs\isrgrootx1.pem.

3) Необходимо на фронтовых машинах установить 3 сертификата центра сертификации GlobalSign.

Пуск – управление сертификатами компьютера – доверенные корневые центры сертификации – сертификаты

\

Для старых версий ОС выберите параметр Выполнить в меню Пуск, а затем введите certmgr.msc.

Должны быть обязательно:

GlobalSign R1, R3, R5

Сертификаты взяты с официального [сайта](https://support.globalsign.com/ca-certificates/root-certificates/globalsign-root-certificates)

Необходимо по очереди запустить каждый файл - выбрать "Установить сертификат", далее выбрать "Локальный компьютер", далее "Автоматически выбрать хранилище на основе типа" \

![](_media/601-2022-09-09.png) \

Проверка что все сертификаты установлены успешно:

Запустить в браузере:

[https://api-ru.iiko.services](https://api-ru.iiko.services/)

\

После выполнения вышеуказанных действий проблема "The remote certificate is invalid" будет решена.\
