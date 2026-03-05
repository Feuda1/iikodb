---
title: Настройка локаторов в iikoKiosk
source: https://ru.iiko.help/articles/#!knowledgebase/nastroyka-lokatorov-v-iikokiosk
publication: Knowledgebase
---

# Настройка локаторов в iikoKiosk

Настройка локаторов в конфигураторе в ПО iikoKiosk
--------------------------------------------------

### Локаторы выключены

**Главные настройки 3S - Настройки локатора**\

![](_media/nastroyka-lokatorov-v-iikokiosk-2025-06-26-3.png)

**в файле C:\3s\Settings.config**

|  |
| --- |
| `<3S>`  <LocatorType>**None**</LocatorType> |

### Включение локатора Блюдо

Данный способ передает в качестве локатора информационное блюдо с нулевой стоимостью.

**Главные настройки 3S - Настройки локатора**

**![](_media/nastroyka-lokatorov-v-iikokiosk-2025-06-26-2.png)\**

**\
в файле C:\3s\Settings.config**

|  |
| --- |
| `<3S>`  <LocatorType>**Product**</LocatorType> |

### **Включение локатора номера стола**

#### ****Главные настройки 3S - Настройки локатора****

****![](_media/nastroyka-lokatorov-v-iikokiosk-2025-06-26-4.png)****

**в файле C:\3s\Settings.config**

|  |
| --- |
| `<3S>`  <LocatorType>**Table**</LocatorType> |

Для включения верификацию столов в разрезе режимов обслуживания необходимо:\
включить параметр **"Предзагрузка локаторов"\
\
![](_media/nastroyka-lokatorov-v-iikokiosk-2025-10-13.png)\
\
\**

### 

\

\
