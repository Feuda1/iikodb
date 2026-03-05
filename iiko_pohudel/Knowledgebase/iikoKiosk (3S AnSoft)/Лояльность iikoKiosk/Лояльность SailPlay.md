---
title: Лояльность SailPlay
source: https://ru.iiko.help/articles/#!knowledgebase/loyalnost-sailplay
publication: Knowledgebase
---

# Лояльность SailPlay

Настройки в iikoOffice
----------------------

### Настроить тип оплаты для лояльности SailPlay

В iikoOffice заказы закрытые через **Sailplay** отображаются как **скидка** в отчетах

> [!NOTE]
> Чтобы добавить **BonusApiPayment**, предварительно необходимо настроить и запустить плагин см. "**Настройка плагина Resto.Front.Api.AnSoftPlugin**"

![](_media/image-2025-6-2_12-36-37.png)\

Настройка конфигуратора ПО iikoKiosk
------------------------------------

### Включить лояльность

### Выбрать тип лояльности «Sailplay»

**в файле C:\3s\Settings.config**

```
<S3>\
<Loyality>true</Loyality>\
<LoyalityType>Sailplay</LoyalityType>
```

![](_media/image-2025-6-2_11-10-18.png)

> [!NOTE]
> Может быть включена только одна лояльность.  Комбо доступны

### Указать параметры для лояльности

```
<Sailplay>\
    <StoreDepartmentId>86681</StoreDepartmentId>\
    <StoreDepartmentKey>41649779</StoreDepartmentKey>\
    <PinCode>35796</PinCode>\
  </Sailplay>
```

![](_media/image-2025-6-2_12-18-41.png)\

Настройка плагина Resto.Front.Api.AnSoftPlugin
----------------------------------------------

### Включить внешнюю лояльность Bonus

**Resto.Front.Api.AnSoftPlugin.dll.config\**

```
<setting name="Bonus" serializeAs="String">\
<value>True</value>\
</setting>
```

### Отключить лояльность iikoCard

**Resto.Front.Api.AnSoftPlugin.dll.config\**

```
<setting name="IikoCard" serializeAs="String">\
<value>False</value>\
</setting>
```

### Настроить тип оплаты для лояльности SailPlay

**Resto.Front.Api.AnSoftPlugin.dll.config\**

```
<setting name="PaymentDiscountType" serializeAs="String">\
<value>Bonus</value>\
</setting>
```

Отображение в 3S
----------------

![](_media/image-2025-6-2_13-9-15.png)

![](_media/image-2025-6-2_16-52-19.png)

![](_media/image-2025-6-2_17-0-42.png)

![](_media/image-2025-6-4_11-27-56.png)

\

Отображение на чеке
-------------------

### Если чек печатает iiko

![](_media/image-2025-6-2_16-49-46.png)

### Если чек печатает iikoKiosk

![](_media/image-2025-6-4_11-30-35.png)

Сценарий работы
---------------

1. Гость формирует заказ на киоске
2. Переходит в корзину
3. Нажимает кнопку **«Просканируйте карты»**или **«Введите номер (телефона/карта)»**
4. Сканирует **qr код** в мобильном приложении или введите телефон, карты в ручную
5. После успешной авторизации отобразится **имя клиента**
6. Если данные указаны неверно, отобразится сообщение **«Пользователь не найден»**
7. В iiko создается заказ (необходимо для получения информации от iiko)
8. Гость указывает количество бонусов для списания
9. Гость оплачивает заказ
10. В iiko заказ переходит в статус закрытых
11. На кухонном экране появляется блюдо для готовки
12. Печатается банковский слип, нефискальный чек
