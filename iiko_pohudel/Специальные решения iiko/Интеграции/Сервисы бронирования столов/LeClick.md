---
title: LeClick
source: https://ru.iiko.help/articles/special-iiko/connector-for-le-lick
publication: Специальные решения iiko
---

# LeClick

Разработчик плагина: iiko

Принцип работы
--------------

Плагин Connector for LeСlick позволяет видеть на экране резервы, поступающие от сервиса LeClick и работать с ними в привычном режиме.

Подробно об использовании плагина — в [руководстве пользователя (pdf)](_media/Руководство_LeClick.pdf).

![](_media/connector-for-le-lick-img0001.png)

Установка
---------

Чтобы установить и настроить плагин системы LeClick:

1. Скачайте плагин и сопутствующие файлы с ftp:

* Плагин — Resto.Front.Api.LeclickPlugin.dll.
* Конфигурационный файл — Resto.Front.Api.LeclickPlugin.dll.config.
* Отладочный файл — Resto.Front.Api.LeclickPlugin.pdb.
* Дополнительные библиотеки — Newtonsoft.Json.dll, Newtonsoft.Json.

2. Уточните у сотрудников LeClick **id** ресторана и **pincode**.
3. Закройте iikoFront.
4. Создайте папку Resto.Front.Api.LeClick в каталоге C:\Program Files\iiko\iikoRMS\Front.Net\Plugins.
5. Скопируйте в папку Resto.Front.Api.LeClick скаченные файлы.
6. Отредактируйте Resto.Front.Api.LeclickPlugin.dll.config в соответствии с полученными от LeClick настройками.\
   Пример настроек файла Resto.Front.Api.LeclickPlugin.dll.config:\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  XML |
   | ``` <?xml version=”1.0” encoding=”utf-8” ?> <configuration>   <configSections>     <sectionGroup name=”applicationSettings” type=”System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089” >       <section name=”Resto.Front.Api.LeclickPlugin.Properties.Settings” type=”System.Configuration.ClientSettingsSection,            System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089” requirePermission=”false” />     </sectionGroup>   </configSections>   <applicationSettings>     <Resto.Front.Api.LeclickPlugin.Properties.Settings>       <setting name=”pin_code” serializeAs=”String”>         <value>1111</value>       </setting>       <setting name=”server” serializeAs=”String”>         <value> http://old.leclick.ru/iiko/actions</value>       </setting>       <setting name=”restaurant_id” serializeAs=”String”>         <value>111</value>       </setting>     </Resto.Front.Api.LeclickPlugin.Properties.Settings>   </applicationSettings> </configuration> ``` |

   \
   Добавьте полученные **id** ресторана и **pincode** в <value> параметров <setting name="restaurant\_id"  serializeAs="Sting"> и <setting name="pin\_code" serializeAs="Sting"> соответственно.
7. Запустите iikoFront.
8. Направьте запрос сотруднику LeClick о готовности интеграции. Плагин активируется.

