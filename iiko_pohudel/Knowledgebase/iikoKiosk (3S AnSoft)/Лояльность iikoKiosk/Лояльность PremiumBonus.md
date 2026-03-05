---
title: Лояльность PremiumBonus
source: https://ru.iiko.help/articles/#!knowledgebase/loyalnost-premiumbonus
publication: Knowledgebase
---

# Лояльность PremiumBonus

Настройки iikoKiosk
-------------------

#### включить Систему лояльность / Сканирование отключено

![](_media/image-2024-10-13_15-6-15.png)\

\

#### выбрать тип лояльности PremiumBonus

#### 

#### Настроить блок PremiumBonus

1. Сбросить или создать блок
2. Заполнить два параметра

![](_media/image-2024-10-13_15-9-14.png)

Настройки плагина Resto.Front.Api.AnSoftPlugin
----------------------------------------------

**файл Resto.Front.Api.AnSoftPlugin.dll.config**

1. В настройках плагина для **Bonus** выставляем **true**
2. Для **iikoCard**выставляем**false**
3. Для **PaymentDiscountType**выставляем**Bonus\**Тип оплаты созданный в **iikoOffice** для **PremiumBonus**

Настройка типа оплаты в iikoOffice
----------------------------------

> [!NOTE]
> Чтобы добавить **BonusApiPayment**, предварительно необходимо настроить и запустить плагин см. "**Настройка плагина Resto.Front.Api.AnSoftPlugin**"

![](_media/BackOffice_AXzjk62fxA.png)\

\
