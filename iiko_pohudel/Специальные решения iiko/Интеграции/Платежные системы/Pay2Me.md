---
title: Pay2Me
source: https://ru.iiko.help/articles/special-iiko/pay2me
publication: Специальные решения iiko
---

# Pay2Me

Разработчик плагина: iiko

> [!WARNING]
> * Может наблюдаться некорректная работа плагина Pay2Me при наличие следующих плагинов на кассе : Get.Front.DxBxExciseStamps * Плагин устанавливается на главной кассе с параметром check\_orders = True (можно установить и на другой кассе с ФР, но главное, чтобы в группе был только 1 плагин с check\_orders = True). На остальных терминалах, на которых требуется печать QR на пречеке, ставится плагин с параметром check\_orders = False.

Чек-лист для подключения плагина:

1. Обращение ресторана\
2. Заказ лицензии
3. Регистрация сотрудников
4. Сервис-партнер iiko обращается к Pay2Me за конфигурацией
5. Установка плагина
6. Добавление типа оплаты «Pay2Me»
7. Подготовка терминалов
8. Тестирование

### 1. Обращение ресторана

Ресторан обращается к Сервис-партнер iiko с просьбой установить плагин Pay2Me, передав также ID организации, его можно найти во вкладке "Статус"

![](_media/pay2me-2024-10-01.png)

### 2. Заказ лицензии

Сервис-партнер iiko заказывает лицензию iikoConnector for Pay2Me

### 3. Регистрация сотрудников

Для регистрации сотрудников в сервисе чаевых необходимо запросить адрес регистрации у Pay2Me по номеру 8 (800) 550-44-19 или написав на почту [support@pay2me.ru](mailto:support@pay2me.ru "support@pay2me.ru")\
![](_media/pay2me-2024-08-20-4.png)![](_media/pay2me-2024-08-20-3.png)

### 4. Сервис-партнер iiko обращается к Pay2Me за конфигурацией

Сервис-партнер обращается к Pay2Me для получения сформированного конфигурационного файла через 8 (800) 550-44-19 | [support@pay2me.ru](mailto:support@pay2me.ru). Плагин скачивается по ссылке <https://rapid.iiko.ru/plugins/Smart%20Pay2Me/>

Конфигурационный файл

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>         <Resto.Front.Api.Pay2MePlugin.Properties.Settings>             <setting name="client_id" serializeAs="String">                 <value>iiko_sandbox</value>             </setting>             <setting name="timeout" serializeAs="String">                 <value>300</value>             </setting>             <setting name="pin" serializeAs="String">                 <value>1111</value>             </setting>             <setting name="secret_key" serializeAs="String">                 <value>E2C6BB6417F3EC4399B83455FF419D32</value>             </setting>             <setting name="bill_url" serializeAs="String">                 <value>{URL сервиса чаевых, запросить у Pay2Me};uuid=${order_uuid}&amp;cid=${client_id}&amp;tid=${waiter_phone}&amp;sum=${result_sum}&amp;tot=${payment_sum}</value>             </setting>             <setting name="server_list" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>https://dev1.pay2me.com/psp</string>                         <string>https://dev1.pay2me.com/psp1</string>                         <string>https://dev1.pay2me.com/psp2</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="always_gen_url" serializeAs="String">                 <value>True</value>             </setting>             <setting name="period" serializeAs="String">                 <value>10</value>             </setting> <setting name="before_qr_text" serializeAs="String">                 <value>Текст перед QR</value>             </setting>             <setting name="before_qr_size" serializeAs="String">                 <value>f2</value>             </setting>             <setting name="after_qr_text" serializeAs="String">                 <value>Текст после QR</value>             </setting>             <setting name="after_qr_size" serializeAs="String">                 <value>f1</value>             </setting>             <setting name="qr_size" serializeAs="String">                 <value>large</value>             </setting>             <setting name="check_orders" serializeAs="String">                 <value>True</value>             </setting>             <setting name="manual_return_enabled" serializeAs="String">                 <value>True</value>             </setting>             <setting name="bill_order_before_payment" serializeAs="String">                 <value>True</value>             </setting>         </Resto.Front.Api.Pay2MePlugin.Properties.Settings>      </applicationSettings> ``` |

Описание параметров:

* **client\_id** - id клиента, предоставляется сервисом Pay2Me;
* **timeout** - таймаут запроса списока заказов (в секундах);
* **pin** - пин-код пользователя iiko, которым будут закрываться заказы;
* **secret\_key** - секретный ключи подключения к сервису, предоставляется сервисом Pay2Me;
* **bill\_url**- адрес, для создания ссылки на страницу оплаты в виде QR на пречеке (рекомендуется оставить по умолчанию);
* **server\_list** - массив резервных серверов, предоставляется сервисом Pay2Me;
* **always\_gen\_url** - при true ссылка всегда создается из bill\_url  и доп. параметров, если false, то ссылка либо получается от сервиса Pay2Me (запрошен заказ по столу), либо создается изbill\_url и доп. параметров;
* **period** - период актуальности — получать запросы за period минут от сервиса Pay2Me (можно оставить по умолчанию);
* **before\_qr\_text** - текст перед QR кодом;
* **before\_qr\_size** -  размер текста перед QR кодом (значения f0,f1,f2);
* **after\_qr\_text** - текст после QR кода;
* **after\_qr\_size** -  размер текста после QR кода (значения f0,f1,f2);
* **qr\_size** - размер QR кода (значения small - маленький, large - большой, medium- средний);
* **check\_orders** - включение функционала работы с терминалами, если true, то будут печататься QR на пречеке и закрываться заказы, оплаченные на терминале или по QR, если false - печать только QR на пречеке (используется для ведоммых касс);
* **manual\_return\_enabled** - если true, то возват выполнятеся без подтверждения от API;
* **bill\_order\_before\_payment** - если true, то плагин распечатает пречек заказа перез закрытием его (используется при убраной галочки "Разрешать оплату заказа без пречека" в настройках отделения)

### 5. Установка плагина

### 

Сервис-партнеру требуется:

* Скачайте плагин по ссылке https://rapid.iiko.ru/plugins/Smart%20Pay2Me/
* Состав сборки:\
  *Resto.Front.Api.Pay2MePlugin.dll* – основной файл\
  *Resto.Front.Api.Pay2MePlugin.dll.config* – конфигурационный файл\
  Остальное - дополнительные файлы, необходимые для корректной работы плагина.
* Поместите все эти файлы в папку:\
  *C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.Pay2MePlugin*

### 6. Добавление типа оплаты «Pay2Me»

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.
* Проверьте корректность запуска по лог-файлу: *%appdata%\iiko\CashServer\Logs\plugin-Resto.Front.Api.Pay2MePlugin.log\*Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.
* Запустите iikoOffice.
* Перейдите **Розничные продажи** - **Типы оплат** - **Добавить** и добавьте оплату как указано ниже\
  ![](_media/pay2me-2024-08-20-6.png)\

### 7. Настройка терминалов

### 

Сотрудник Pay2Me производит настройку терминалов

### 8. Тестирование

### 

Сотрудник Pay2Me проводит несколько тестовых оплат.

### 9. Использование

Your browser does not support the video tag. 

