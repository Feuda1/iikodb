---
title: Тонкие настройки iikoFront
source: https://ru.iiko.help/articles/iikofront-9-x/topic-30
publication: iikoFront 9.x
---

# Тонкие настройки iikoFront

### Как сделать одинаковую ширину пунктов меню

#### Проблема

По умолчанию пункты меню располагаются в три колонки. Размер пункта меню изменяется в зависимости от количества блюд. Если блюд мало, то они размещаются в одной колонке на всю ширину. При таком изменении не всегда удобно использовать меню.

![](_media/0149.png)\
Если блюд мало, и остается одна колонка, кнопки занимают всю ширину меню\

Можно настроить меню так, чтобы кнопки всегда были одного размера.

#### Решение

Ширину пунктов меню можно зафиксировать в файле конфигурации config.xml. Для этого в блок fastMenuConfig добавьте строки:

* <commonProductPanelWidth>**3**</commonProductPanelWidth> — указываем, что в основном меню должно быть три колонки с блюдами.
* <fixCommonProductPanelSlotSize>**true**</fixCommonProductPanelSlotSize> — фиксируем размер кнопки, чтобы кнопки не занимали все пространство, а оставались в пределах своей колонки.\

Пример фрагмента файла config.xml с этими настройками:

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <?xml version="1.0"?> <config xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">   <fastMenuConfig>     <commonProductPanelWidth>3</commonProductPanelWidth>     <fixCommonProductPanelSlotSize>true</fixCommonProductPanelSlotSize>     <fastProductPanelHeight xsi:nil="true" />     <fastProductPanelWidth xsi:nil="true" />     <fastLabelsPanelHeight xsi:nil="true" />   </fastMenuConfig>   <orderEditTimeout>600</orderEditTimeout>   <newOrderMaxCount>1</newOrderMaxCount>   <logout_time>600</logout_time> ..... </config> ``` |

Что получится в результате:

![](_media/0148.png)\
Когда блюд мало, кнопки не заполняют собой всю колонку меню 

