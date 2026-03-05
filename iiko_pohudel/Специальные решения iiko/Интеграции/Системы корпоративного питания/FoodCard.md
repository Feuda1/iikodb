---
title: FoodCard
source: https://ru.iiko.help/articles/special-iiko/foodcard
publication: Специальные решения iiko
---

# FoodCard

Разработчик плагина: iiko

Для работы интеграции необходима лицензия на продукт iikoCheckOut. Интеграция работает с версии iiko 4.3

Установка плагина:
------------------

1. Закройте iikoFront.
2. Скопируйте файлы Resto.Front.Api.FoodCardPlugin.dll и Resto.Front.Api.FoodCardPlugin.dll.config в папку плагинов C:\Program Files\iikoRMS\Front.Net\Plugins.
3. Настройте конфигурационный файл Resto.Front.Api.FoodCardPlugin.dll.config. Уточните у представителей ресторана или представителей FoodCard, какой ip адрес получил терминал Foodcard.
   \

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  XML |
   | ``` <?xml version="1.0"?> <configuration>   <configSections>     <sectionGroup name="applicationSettings"     type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">   <section name="Resto.Front.Api.FoodCardPlugin.Properties.Settings"   type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"   requirePermission="false" />    </sectionGroup>   </configSections>   <applicationSettings>     <Resto.Front.Api.FoodCardPlugin.Properties.Settings>       <setting name="DevicePort" serializeAs="String">         <value>7777</value>       </setting>       <setting name="DeviceIP" serializeAs="String">         <value>192.168.0.61</value>       </setting>       <setting name="ServCode" serializeAs="String">         <value>2</value>       </setting>     </Resto.Front.Api.FoodCardPlugin.Properties.Settings>   </applicationSettings>   <startup><supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0"/></startup> </configuration> ``` |

```

```

4. Запустите iikoFront. После успешного старта плагина лог должен выглядеть так:
   \

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Код |
   | ``` [2016-07-20 14:10:02,707]  INFO [ 1] - ================================================================================ [2016-07-20 14:10:02,715]  INFO [ 1] - Resto.Front.Api.Host ver. 4.3.5024.0 [2016-07-20 14:10:02,715]  INFO [ 1] - ================================================================================ [2016-07-20 14:10:02,715]  INFO [ 1] - Host process Resto.Front.Api.FoodCardPlugin (33288) for “Resto.Front.Api.FoodCardPlugin.FoodCardPaymentTypePlugin” class from “C:\Program Files (x86)\iikoRMS\Front.Net\Plugins\Resto.Front.Api.FoodCardPlugin.dll” assembly is running in background mode with legacy support. [2016-07-20 14:10:02,717]  INFO [ 1] - Plugin assembly info: iiko Resto.Front.Api.FoodCardPlugin v1.1.0.0,  (Resto.Front.Api.FoodCardPlugin.dll v1.1.0.0, Resto.Front.Api.FoodCardPlugin) [2016-07-20 14:10:02,761]  INFO [ 1] - Created plugin domain “Resto.Front.Api.FoodCardPlugin” using “C:\Program Files (x86)\iikoRMS\Front.Net\Plugins\Resto.Front.Api.FoodCardPlugin.dll.config” [2016-07-20 14:10:02,761]  INFO [ 1] - Initializing runtime compatibility helper... [2016-07-20 14:10:02,771]  INFO [ 1] - Initializing UI dispatcher... [2016-07-20 14:10:03,003]  INFO [ 5] - UI dispatcher started [2016-07-20 14:10:03,004]  INFO [ 1] - Registering ipc channel... [2016-07-20 14:10:03,229]  INFO [ 1] - Plugin context initialized, creating plugin instance... [2016-07-20 14:10:03,315]  INFO [ 1] - Resolving log4net manually... [2016-07-20 14:10:03,319]  INFO [ 1] - Instance of “Resto.Front.Api.FoodCardPlugin.FoodCardPaymentTypePlugin” created [2016-07-20 14:10:03,704]  INFO [ 1] - Payment system 'FoodCard': 'FoodCard Payment' was successfully registered on server. [2016-07-20 14:10:03,706]  INFO [ 1] - Initialized as V3 plugin. ``` |

```

```

5. Запустите iikoOffice и добавьте тип оплаты. Пример настройки приведен на картинке:
![](_media/FoodcARD.png)6. Проверьте в iikoFront, добавился ли тип оплаты FoodCard.

