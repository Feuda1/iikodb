---
title: TravelLine - Настройка плагина под новый ФЗ-54
source: https://ru.iiko.help/articles/special-iiko/travelline-nastroyka-plagina-pod-novyy-fz-54
publication: Специальные решения iiko
---

# TravelLine - Настройка плагина под новый ФЗ-54

Разработчик плагина: iiko

**Внимание:** Плагин **TravelLine** не поддерживает выполнение частичных возвратов. В рамках плагина доступен только полный возврат заказа. По вопросам реализации частичных возвратов необходимо обращаться непосредственно в **TravelLine**.
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Шаг 1. Установка и настройка плагина
------------------------------------

Состав плагина:

* *Resto.Front.Api.TravellinePlugin.dll* – основной файл
* *Resto.Front.Api.TravellinePlugin.config* – конфигурационный файл
* Остальное файлы - дополнительные библиотеки, нужные для корректной работы плагина.
* Копируйте папку Resto.Front.Api.TravellinePlugin в *C:\Program Files\iiko\iikoRMS\Front.Net\Plugins*

После необходимо отредактировать конфигурационный файл.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <applicationSettings>     <Resto.Front.Api.TravellinePlugin.Properties.Settings>       <setting name="server" serializeAs="String">         <value>https://partner.tlintegration.com/</value>       </setting>       <setting name="api_key" serializeAs="String">         <value>4с4f66e2-07d8-4u75-ba91-d423cb43679g</value>       </setting>       <setting name="X" serializeAs="String">         <value>0</value>       </setting>       <setting name="Y" serializeAs="String">         <value>0</value>       </setting>       <setting name="service_provider_id" serializeAs="String">         <value>2C1267AD-E678-89FA-BF1D-ABEBE334D3AD</value>       </setting>       <setting name="currency" serializeAs="String">         <value>RUB</value>       </setting>       <setting name="fz_54" serializeAs="String">         <value>True</value>       </setting>       <setting name="credit_payment_key" serializeAs="String">         <value>TravelLine Кредит</value>       </setting>       <setting name="deposit_payment_key" serializeAs="String">         <value>TravelLine Депозит</value>       </setting>     </Resto.Front.Api.TravellinePlugin.Properties.Settings>   </applicationSettings>   <userSettings>     <Resto.Front.Api.TravellinePlugin.Properties.Settings>       <setting name="window_width_percent" serializeAs="String">         <value>80</value>       </setting>       <setting name="window_height_percent" serializeAs="String">         <value>80</value>       </setting>       <setting name="font_size" serializeAs="String">         <value>30</value>       </setting>     </Resto.Front.Api.TravellinePlugin.Properties.Settings>   </userSettings> ``` |

\

Описание параметров конфигурационного файла:

* **server** - Адрес сервера TravelLine
* **api\_key** - Уникальный ключ API для доступа к сервису TravelLine.
* **service\_provider\_id** - Идентификатор поставщика услуг в системе TravelLine.
* **currency** - Валюта операций (например, `RUB`).
* **fz\_54** - Установить значение true для нового ФЗ-54 (Печать фискального чека перед оплатой)
* **credit\_payment\_key** - Название способа оплаты для кредита (например, `TravelLine кредит`).
* **deposit\_payment\_key** - Название способа оплаты для депозита (например, `TravelLine Депозит`).
* **window\_width\_percent** - Ширина окна в процентах от экрана
* **window\_height\_percent** - Высота окна в процентах от экрана
* **font\_size** -  Размер шрифта в интерфейсе

Шаг 2. Проверка запуска плагина
-------------------------------

* Запустите iikoFront и дождитесь его полной загрузки. Если никаких сообщений не появилось, значит, все в порядке — плагин установлен. При лицензионных ограничениях сверху появится предупреждение

* Проверьте корректность запуска по лог-файлу
* %appdata%\iiko\CashServer\Logs\Resto.Front.Api.TravellinePlugin.log

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-1.png)

Шаг 3. Настройка типа оплаты в iikoOffice
-----------------------------------------

**Настройка типа оплаты "Кредит":**

* В iikoOffice перейдите в Розничные продажи - Типы оплат - Добавить.
* Введите наименование типа оплаты (укажите то название, которое вы прописали в конфигурационном файле).
* В поле Тип  выберите "Безналичный расчет"
* В поле выбора контрагента, установите галку "Гость"
* Установите галку, что тип оплаты является фискальным
* Сохраните изменения

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-3.png)

После добавьте еще один тип оплаты "Депозит", так как добавили на предыдущем шаге "Кредит"

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-4.png)

Шаг 4. Добавление номеров
-------------------------

* В iikoOffice перейдите в **Контрагенты** - **Гости** - **Добавить**. (Добавьте все существующие номера в отеле)
* Укажите имя в системе (В нашем случае мы указываем номера комнат)
* Установить галку контрагент "Гость"

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-5.png)\

* Далее вкладка "Дополнительные сведения"
* Снять галку "Нельзя проводить операции по счету без прокатывания карточки контрагента"
* Сохранить изменения

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-6.png)

Как закрыть заказ в кредит
--------------------------

* Добавьте товары и блюда в заказ
  + Выберите нужные позиции из меню и добавьте их в заказ. \
* Перейдите в окно оплаты
* Выберите тип безналичной оплаты
  + Перейдите во вкладку **"Безналичный расчет".**
  + Выберите нужный тип оплаты (TravelLine Кредит).\

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-7.png)

* Укажите номер комнаты гостя
  + Кассир выбирает номер комнаты из списка.
  + Нажимает кнопку **"ОК".**\

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-8.png)

* Подтвердите ФИО гостя
  + Откроется окно с данными гостя (ФИО).
  + Кассир проверяет информацию и подтверждает выбор. \

![](_media/travelline-nastroyka-plagina-pod-novyy-fz-54-2025-06-24-9.png)

* Напечатайте фискальный чек
  + Нажмите кнопку **"Печать фискального чека".**
  + Дождитесь завершения печати.
* Завершите оплату
  + Нажмите кнопку **"Оплатить",** чтобы закрыть заказ.

Готово! Оплата успешно проведена.\

\

