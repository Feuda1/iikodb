---
title: Wahelp.Cards
source: https://ru.iiko.help/articles/special-iiko/wahelp-cards
publication: Специальные решения iiko
---

# Wahelp.Cards

Разработчик плагина: iiko

### Шаг 1. Установка плагина

### Состав сборки

Resto.Front.Api.Wahelp.Cards.dll – основной файл

\

Resto.Front.Api.Wahelp.Cards.dll.config – конфигурационный файл

\

Для установки необходимо поместить все эти файлы в папку

\

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.Wahelp.Cards

\

После необходимо отредактировать конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>     <Resto.Front.Api.WahelpsPugin.Properties.Settings>       <setting name="server" serializeAs="String">         <value>https://test.api.wahelp.cards/api/v1</value>       </setting>       <setting name="token" serializeAs="String">         <value>871b2a76f533849317b4cb2c18d8d0e6</value>       </setting>       <setting name="phone_enabled" serializeAs="String">         <value>True</value>       </setting>       <setting name="qr_enabled" serializeAs="String">         <value>True</value>       </setting>       <setting name="error_count" serializeAs="String">         <value>5</value>       </setting>       <setting name="server_port" serializeAs="String">         <value>7002</value>       </setting>     </Resto.Front.Api.WahelpsPugin.Properties.Settings>   </applicationSettings> ``` |

**Основные настройки:**\

* **Server -** путь к web сервису Wahelp.Cards.
* **Token -**  ключ авторизации
* **Phone\_enabled -** режим работы по номеру телефона
* **Qr\_enabled -** режим работы по QR-коду
* **Server\_port** - Укажите порт для работы с iikoWaiter\

### Шаг 2. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\Resto.Front.Api.Wahelp.Cards.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

### Шаг 3. Настройка скидки в iikoOffice для корректной работы плагина

* Запустить iikoFront.
* В iikoOffice перейдите в Дисконтная система - Скидки и надбавки - Добавить.
* Название и название в пречеке можете указать любое. После нажимаем далее
* Укажите размер скидки 100%
* Активировать скидку и сохранить\

![](_media/wahelp-cards-2024-07-05.png)

### 

### Шаг 4. Настройка типа оплаты в iikoOffice

* Запустить iikoFront.
* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты
* В поле Тип  выберите "Внешний тип оплаты"
* В поле Безналичный тип выберите «Wahelp». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Проводить как скидку"
* В поле Скидка выберите заранее созданную скидку

![](_media/wahelp-cards-2025-05-12.png)\

### Как работает лояльность

Чтобы авторизировать гостя, в режиме заказа есть кнопка "Check-in" нажав на нее, можно ввести номер телефона (без 7) или номер карты (так же можно считать QR-код клиента 2D сканером) 

\

![](_media/korston-2024-06-18.png)

\

Если клиент хочет оплатить часть покупки бонусами, то кассир на экране кассы нажимает **Безналичная оплата – Wahelp.Cards.** Название типа оплаты зависит от настроек в iikoOffice.\

\

### Настройка плагина Wahelp с iikoWaiter:

**Шаг 1.** В конфигурационном файле **C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\Resto.Front.Api.Wahelp.Cards\Resto.Front.Api.Wahelp.Cards.dll.config** в параметре “**server\_port**” укажите номер сетевого порта (например, 7002), по которому будет подключение iikoWaiter к плагину (предварительно убедитесь, что данный порт свободный).

**Шаг 2.** Запустите iikoFront

**Шаг 3.** Запустите страницу настроек iikoWaiter (обычно это адрес http://127.0.0.1:8100/) и перейдите в **Settings**

![](_media/wahelp-cards-2024-11-14.jpg)

**Шаг 4.** Найдите секцию "ExternalLoyalty" и заполните параметры:

![](_media/wahelp-cards-2024-11-14-1.png)

* **Server address** - http:// [IP-адрес]:[PORT]. Где IP - адрес кассы, на которой установлен плагин (если плагин и iikoWaiter на одной кассе, то использовать 127.0.0.1). PORT - сетевой порт, указанный в конфиге в параметре server\_port;
* **Bonus payment type** – выбрать тип оплаты бонусами, который добавлен для плагина;
* **Deposit payment type** – по умолчанию;
* **Enabled** – необходимо поставить галочку для работы лояльности.

**Шаг 5.**Нажмите кнопку **Check Connection**, если плагин настроен правильно и указан верный порт, то будет выдано сообщение **«Successfully connected»**.

**Шаг 6.** Нажмите на кнопку **Save settings**

\

