---
title: Korston
source: https://ru.iiko.help/articles/special-iiko/korston
publication: Специальные решения iiko
---

# Korston

Разработчик плагина: iiko

### Шаг 1. Установка плагина

### Состав сборки

Resto.Front.Api.KorstonPlugin.dll – основной файл

\

Resto.Front.Api.KorstonPlugin.dll.config – конфигурационный файл

\

Для установки необходимо поместить все эти файлы в папку

\

C:\Program Files\iiko\iikoRMS\Front.Net\Plugins\ Resto.Front.Api.KorstonPlugin

\

После необходимо отредактировать конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0" encoding="utf-8" ?> <configuration>     <configSections>         <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >             <section name="Resto.Front.Api.KorstonPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />         </sectionGroup>     </configSections>     <applicationSettings>         <Resto.Front.Api.KorstonPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>https://v1.api.app.korston.ru/</value>             </setting>             <setting name="token" serializeAs="String">                 <value>985E8F524FC52BACAC49BFB995B055EA</value>             </setting>             <setting name="system_id" serializeAs="String">                 <value>1</value>             </setting>             <setting name="pos_id" serializeAs="String">                 <value>2</value>             </setting>         </Resto.Front.Api.KorstonPlugin.Properties.Settings>     </applicationSettings> </configuration> ``` |

#### Основные параметры:

* **server -** укажите https://v1.api.app.korston.ru
* **token** - для авторизации каждому партнеру выдается приватно уникальный код

### Шаг 2. Запуск плагина

Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение.

Проверьте корректность запуска по лог-файлу

%appdata%\iiko\CashServer\Logs\Resto.Resto.Front.Api.KorstonPlugin.log

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

### Шаг 3. Настройка типа оплаты в iikoOffice

* Запустить iikoFront.
* В iikoOffice перейдите в **Розничные продажи - Типы оплат - Добавить.**
* Введите наименование типа оплаты
* В поле **Тип**выберите "Внешний тип оплаты"
* В поле **Безналичный тип**выберите«Korston». Если этого пункта нет в списке, то, скорее всего, не запустился плагин. Проверьте еще раз лог-файл.
* Установить галку "Является фискальным"
* **Способ оплаты** - укажите "Встречное предложение"

![](_media/korston-2024-07-19.png)

\

### Как работает лояльность

Чтобы авторизировать гостя, в режиме заказа есть кнопка "Check-in" нажав на нее, можно ввести номер телефона (без 7) или номер карты (так же можно считать QR-код клиента 2D сканером) 

![](_media/korston-2024-06-18.png)

Если клиент хочет оплатить часть покупки бонусами, то кассир на экране кассы нажимает **Банковские карты – Корстон.** Название типа оплаты зависит от настроек в iikoOffice.

### Информация по операциям

Для просмотра отчетов по операциям перейдите на главном экране iikoFront в **дополнения**  

![](_media/korston-2024-07-22-1.png)

В открытом окне выберите **Korston: Отчет**

![](_media/korston-2024-07-22-2.png)

* Выберите дату начала отчета и нажмите кнопку "Ок"
* Выберите дату окончания отчета

![](_media/korston-2024-07-22-3.png)

\

