---
title: MindBox Лояльность
source: https://ru.iiko.help/articles/special-iiko/mindbox-loyalnost
publication: Специальные решения iiko
---

# MindBox Лояльность

Разработчик плагина: iiko

Шаг 1. Установка и настройка плагина
------------------------------------

Состав плагина:

* *Resto.Front.Api.MindBoxPlugin.dll* – основной файл
* *Resto.Front.Api.MindBoxPlugin.config* – конфигурационный файл
* Остальное файлы - дополнительные библиотеки, нужные для корректной работы плагина.

* Создайте папку Resto.Front.Api.MindBoxPlugin в *C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\* и поместите туда все файлы плагина

После необходимо отредактировать конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <Resto.Front.Api.MindBoxPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>https://api.mindbox.ru/v3/operations/sync</value>             </setting>             <setting name="endpoint" serializeAs="String">                 <value>demo-4C-shop</value>             </setting>             <setting name="X" serializeAs="String">                 <value>0</value>             </setting>             <setting name="Y" serializeAs="String">                 <value>0</value>             </setting>             <setting name="product_id" serializeAs="String">                 <value>system1c</value>             </setting>             <setting name="balance_name" serializeAs="String">                 <value>MainBalance</value>             </setting>             <setting name="send_sms_confirm" serializeAs="String">                 <value>True</value>             </setting>             <setting name="payment_type" serializeAs="String">                 <value />             </setting>             <setting name="server_port" serializeAs="String">                 <value>8888</value>             </setting>             <setting name="disable_manual_input" serializeAs="String">                 <value>False</value>             </setting>             <setting name="time_sendProducts" serializeAs="String">                 <value>00:00:00</value>             </setting>             <setting name="discount_type" serializeAs="String">                 <value>MindBox</value>             </setting>             <setting name="send_product_id" serializeAs="String">                 <value>False</value>             </setting>             <setting name="brand" serializeAs="String">                 <value>brand</value>             </setting>             <setting name="send_menu" serializeAs="String">                 <value>True</value>             </setting>         </Resto.Front.Api.MindBoxPlugin.Properties.Settings>     <userSettings>         <Resto.Front.Api.MindBoxPlugin.Properties.Settings>             <setting name="secret_key" serializeAs="String">                 <value>3PXVZHcbvA68LT4NGzNo</value>             </setting>             <setting name="last_send_products" serializeAs="String">                 <value>2024-07-01</value>             </setting>         </Resto.Front.Api.MindBoxPlugin.Properties.Settings>     </userSettings> ``` |

Описание параметров конфигурационного файла:

* **server -** адрес сервера системы лояльности;
* **endpoint** - ендпоинт API системы лояльности;
* **product\_id** - ID продукта, предоставляется системой лояльности;
* **balance\_name** - параметр предоставляет системой лояльности;
* **send\_sms\_confirm** - true, если требуется подтверждение SMS при оплате бонусами;
* **payment\_type** - тип оплаты, необходимый при использовании плагина в заказах доставки;
* **server\_port** - сетевой порт, необходимый для работы плагина с iikoWaiter. Указывается любой свободный сетевой порт на кассе (ниже будет описание настройки работы с iikoWaiter);
* **disable\_manual\_input** - если True, то будет запрещено вводить телефон или карту гостя руками, только через сканер штрих-кода;
* **secret\_key** -  ключ доступа к API, предоставляется системой лояльности;
* **discount\_type** - укажите название скидки так, как она заведена в iikoOffice;
* **send\_product\_id**  - параметр отвечает за передачу значения в externalId продуктов по умолчанию значение False

  **False** - в качестве значения будет передавать Артикул блюда

  **True** - в качестве значения будет передаваться внутренний id продукта
* **brand** - системное имя бренда на проекте Mindbox;
* **time\_sendProducts**- локальное время ежедневного запуска выгрузки номенклатуры;
* **send\_menu**- отвечает за передачу номенклатуры по умолчанию True , если значение False выгрузка меню отключена.\

Шаг 2. Проверка запуска плагина
-------------------------------

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение
* Проверьте корректность запуска по лог-файлу
* %appdata%\iiko\CashServer\Logs\Resto.Front.Api.MindBoxPlugin.log

Пример успешного запуска плагина![](_media/mindbox-2024-01-25.png)

Шаг 3. Добавление скидки
------------------------

* Запустить iikoFront.
* В iikoOffice перейдите в Дисконтная система - Скидки и надбавки - Добавить.
* Название и название в пречеке можете указать любое. После нажимаем далее
* Добавьте скидку как указано на картинках
* Пропишите наименование скидки в параметре **discount\_type** файла конфигурации\

![](_media/mindbox-loyalnost-2025-05-28.png)

Шаг 4. Настройка типа оплаты в iikoOffice
-----------------------------------------

* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип  выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «MindBoxBonus». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Проводить как скидку"
* В поле Скидка выберите заранее созданную скидку

![](_media/mindbox-loyalnost-2025-05-28-1.png)

если плагин будет использоваться и для заказов доставки, то добавьте еще один тип оплаты и пропишите его наименование в параметре **payment\_type** файла конфигурации

![](_media/mindbox-2024-01-25-6.png)

Интеграция плагина MindBox с iikoWaiter

### Настройка

* В конфигурационном файле плагина в параметре server\_port укажите номер сетевого порта, по которому будет подключение iikoWaiter к плагину (предварительно убедитесь, что данный порт свободный)
* Запустите iikoFront
* Перейдите в %appdata%\iiko\CashServer\Logs и откройте лог плагина, в нем найдите строку с ID типа платежа, который у вас используется для бонусов “MindBox” (см. пример на скрине). Скопируйте его в память.

![](_media/mindbox-loyalnost-2025-05-28-2.png)

* Перейдите в %appdata%\iiko\CashServer\PluginConfigs\WaiterServer, откройте файл WaiterServerConfig.json (конфиг iikoWaiter).
* Найдите секцию "ExternalLoyalty" и заполните параметры:
  + BonusPaymentTypeId – ID типа платежа, который получили из лога плагина
  + Enabled – True, т.е. включите работу с лояльностью
  + Url – Http:// [IP-адрес]:[PORT]. Где IP -адрес кассы, на которой установлен плагин (если плагин и iikoWaiter на одной кассе, то использовать 127.0.0.1). PORT - сетевой порт, указанный в конфиге в параметре server\_port
* Перезапустите iikoFront

### Как использовать

* Создайте заказ в iikoWaiter
* В заказе нажмите кнопку ![](_media/mindbox-loyalnost-2025-05-28-4.png)  и выберите чекин

* Выберите ввести вручную и введите номер телефона гостя. Если гость найден в системе лояльности, то будет показан его имя и кол-во бонусов

![](_media/mindbox-loyalnost-2025-05-28-8.png)

* На стрелочку влево перейдите в заказ, нажмите на кнопку ![](_media/mindbox-loyalnost-2025-05-28-5.png) , выберите ”Пречек”. В списке оплат найдите оплату бонусами MindBox, на которой будет указано, сколько бонусов можно списать. Нажмите на нее и автоматом будет подставлена максимальная сумма. При нажатии на сумму откроется окно, где можно изменить сумму оплаты бонусами.

![](_media/mindbox-loyalnost-2025-05-28-10.png)

* Нажмите распечатать пречек
* Нажмите на кнопку и выберите оплата
* Укажите оплату остальной части суммы заказа и нажмите оплатить.\

