---
title: SplitPay
source: https://ru.iiko.help/articles/special-iiko/splitpay
publication: Специальные решения iiko
---

# SplitPay

Разработчик плагина: iiko

Установка и настройка плагина
-----------------------------

1. В IIkoOffice зайдите в "Типы оплат" и добавьте оплата SplitPay как указано на скрине![ÇçÖáràæÖåíåíå âÖðÖðÖê kåêêò, s÷ííððêê ýêåíåíå, TÖàràlàðÖðÖÖê àÖðÖêò÷ååê ÖÖðÖðÖå öÖðÖå](_media/splitpay-2025-01-22.png)
2. Скачайте плагин по ссылке <https://rapid.iiko.ru/plugins/Smart%20SplitPay/>
3. Распакуйте архив с плагином и поместите файлы в каталог *C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\*
4. В папке с плагином отредактируйте файл *Resto.Front.Api.SplitPayPlugin.dll.config*

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.SplitPayPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>         <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.SplitPayPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.SplitPayPlugin.Properties.Settings>             <setting name="pin" serializeAs="String">                 <value>12344321</value>             </setting>             <setting name="pos_inn" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>pos1|123456789</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="payment_type" serializeAs="String">                 <value />             </setting>             <setting name="websocket_server" serializeAs="String">                 <value>________</value>             </setting>             <setting name="pos_id" serializeAs="String">                 <value>________</value>             </setting>             <setting name="token" serializeAs="String">                 <value>1234</value>             </setting>             <setting name="close_order" serializeAs="String">                 <value>False</value>             </setting>         </Resto.Front.Api.SplitPayPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.SplitPayPlugin.Properties.Settings>             <setting name="timeout" serializeAs="String">                 <value>30</value>             </setting>         </Resto.Front.Api.SplitPayPlugin.Properties.Settings>     </userSettings> </configuration> ``` |

Описание параметров:

* **pin**- пин-код пользователя iiko, которым будут закрываться заказы;
* **pos\_inn-** соответствие точки продаж и ИНН данной организации;
* **payment\_type**- наименование типа оплаты, которую вы добавили в п.2;
* **close\_order** - параметр отвечающий за закрытие заказа после оплаты заказа;\
* **websocket\_server -** адрес сервера**,**предоставляет тех.поддержка сервиса SplitPay;
* **pos\_id -** ID терминала**,**предоставляет тех.поддержка сервиса SplitPay;
* **token -** токен доступа, предоставляет тех.поддержка сервиса SplitPay.

5. Запустите IIkoFront.

