---
title: Benefitty.Loyalty
source: https://ru.iiko.help/articles/special-iiko/benefitty-loyalty
publication: Специальные решения iiko
---

# Benefitty.Loyalty

Разработчик плагина: iiko

**Шаг 1. Установка плагина**
----------------------------

1. Скачайте файлы плагина с FTP-сервера.
2. Скопируйте их в рабочую директорию плагинов: C:\Program Files\iiko\iikoRMS\[Front.Net](https://front.net/)\Plugins.

![](_media/benefitty-loyalty-2024-11-22.png)

**Шаг 2. Настройка конфигурационного файла**
--------------------------------------------

1. Откройте файл Resto.Front.Api.BenefittyPlugin.dll.config для редактирования.
2. Основные настройки:

* **Server**: Укажите <https://api.benefitty.ru/open/cash-machines/v1>
* **Roles**:  Для настройки плагина через iikoFront в конфигураторе должна быть назначена роль, например, **“Системный администратор”**. Пользователь, под которым вы входите в **iikoFront**, также должен иметь эту роль.
* **api\_token**: уникальный токен для авторизации на сервере Benefitty.
* **company\_id**: идентификатор компании, зарегистрированной в системе Benefitty.
* **place\_id**: идентификатор точки обслуживания, где используется плагин
* **terminal\_id**: уникальный идентификатор терминала, через который осуществляется работа с плагином.
* **pos\_inn**: вместо pos вы пишите название точки продаж, его можно посмотреть в iikoOffice. В правой части указать инн
* **exclude\_categories**: список категорий товаров или услуг, которые нужно исключить из обработки плагином (например, алкоголь или табачные изделия).\

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>         <Resto.Front.Api.BenefittyPlugin.Properties.Settings>             <setting name="server" serializeAs="String">                 <value>https://api-staging.benefitty.ru/open/cash-machines/v1</value>             </setting>             <setting name="roles" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>Системный администратор</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="pos_inn" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>ИП|123456789</string>                     </ArrayOfString>                 </value>             </setting>             <setting name="exclude_categories" serializeAs="Xml">                 <value>                     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">                         <string>Алкоголь</string>                         <string>cat2</string>                     </ArrayOfString>                 </value>             </setting>         </Resto.Front.Api.BenefittyPlugin.Properties.Settings>     </applicationSettings>     <userSettings>         <Resto.Front.Api.BenefittyPlugin.Properties.Settings>             <setting name="api_token" serializeAs="String">                 <value>17556-13373-GJFEn-CgMh6-qDtqc</value>             </setting>             <setting name="company_id" serializeAs="String">                 <value>1377209319</value>             </setting>             <setting name="place_id" serializeAs="String">                 <value>189626546</value>             </setting>             <setting name="terminal_id" serializeAs="String">                 <value>1</value>             </setting>         </Resto.Front.Api.BenefittyPlugin.Properties.Settings>     </userSettings> ``` |

**Шаг 3. Запуск плагина**
-------------------------

1. Запустите iikoFront и дождитесь его полной загрузки.
2. Проверьте наличие ошибок:

* Если никаких сообщений не появилось, значит, все в порядке — плагин установлен.
* При лицензионных ограничениях сверху появится предупреждение.
* Проверьте лог-файл: %appdata%\iiko\CashServer\Logs\Resto.Front.Api.BenefittyPlugin.log.

Если этот файл есть, и в нем нет ошибок, то плагин запустился корректно.

**Шаг 4. Настройка скидки в iikoOffice для корректной работы плагина**
----------------------------------------------------------------------

1. Запустите iikoFront.
2. В iikoOffice перейдите в раздел **Дисконтная система** → **Скидки и надбавки** → **Добавить**.
3. Настройте параметры:

* Укажите произвольное название и название для чека. Например (Benefitty)
* Нажмите “Далее”.
* Выберите тип скидки: **Фиксированная сумма**.
* Активируйте скидку и сохраните изменения.

![](_media/benefitty-loyalty-2024-11-22-1.png)

**Шаг 5. Настройка типа оплат в iikoOffice**
--------------------------------------------

1. Запустите iikoFront.
2. В iikoOffice перейдите в **Розничные продажи** → **Типы оплат** → **Добавить**.
3. Заполните поля:

* **Наименование**: название для отображения в iikoFront.
* **Тип**: выберите **Внешний тип оплаты**.
* **Безналичный тип**: выберите **Benefitty**.

Если этого пункта нет, проверьте лог-файл (Шаг 3).

     4. Выберите ранее созданную скидку.

![](_media/benefitty-loyalty-2024-11-22-2.png)\

### Создание типа оплаты BenefittyDiscount (применение скидок) и настройка параметров, необходимых для использования системных скидок.

1. Перейдите в **Розничные продажи** → **Типы оплат** → **Добавить**.
2. Укажите:

* Наименование и название в чеке.
* **Тип**: выберите **Внешний тип оплаты**.
* **Безналичный тип**: выберите **BenefittyDiscount**

     4. Отметьте нужные чекбоксы и сохраните изменения.

     5. Выберите ранее созданную скидку.

![](_media/benefitty-loyalty-2024-11-22-3.png)

\

### **Настройка категорий, которые нужно исключить из обработки плагином, чтобы на товары из этих категорий не рассчитывались скидки.**

1. **Создание категорий в iikoOffice:**

* Откройте **iikoOffice**.
* Создайте новые категории, например: **Алкоголь** и **Табак**.

     2. **Добавление категории к товару:**

* Создайте новый товар или отредактируйте существующий.
* Перейдите в карточке товара на вкладку **“Дополнительная информация”**.
* Выберите нужную категорию из списка.\

![](_media/benefitty-loyalty-2024-11-29.png)

     3. **Настройка исключения категорий:**

* Откройте **конфигурационный файл плагина**.
* Найдите параметр exclude\_categories.
* Укажите в этом параметре категории, которые нужно исключить.\

![](_media/benefitty-loyalty-2024-11-29-1.png)

\

### Передача чеков в Benefitty: настройка ИНН

1. **Настройка точки продаж:**

* Откройте **iikoOffice**.
* Перейдите в раздел **“Настройка торгового предприятия”**.
* Выберите **“Основная группа”**.
* В поле **“Точка продаж”** укажите любое название. Например: ИП

     2. **Добавление ИНН:**

* Перейдите в раздел **“Мой ресторан”**.
* Введите **ИНН** предприятия.

     3. **Настройка файла конфигурации:**

* Откройте **файл конфигурации**.
* Найдите параметр pos\_inn.
* Укажите:
  + Название точки продаж.
  + ИНН предприятия.

![](_media/benefitty-loyalty-2024-11-29-3.png)

\

### Настройка плагина через iikoFront

В iikoFront в дополнениях можно изменить следующие настройки:

* Токен
* идентификатор ресторана
* идентификатор компании
* идентификатор терминала

Для того чтобы в iikoFront была возможность редактировать настройки, в конфигурационном файле пользователь должен иметь соответствующую роль, например “**Системный администратор**”. Пользователь, под которым осуществляется вход в iikoFront, также должен обладать этой ролью.В конфигурационном файле можно задать любую роль.

![](_media/benefitty-loyalty-2024-11-29-4.png)\

