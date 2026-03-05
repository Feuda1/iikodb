---
title: Маски для карт (Старый iikoCard)
source: https://ru.iiko.help/articles/#!knowledgebase/356
publication: Knowledgebase
---

# Маски для карт (Старый iikoCard)

> [!NOTE]
> Данная статья приведена для старого iikoCard'a. На сегодняшний день он не поддерживается и не обновляется.   Информация для тех партнеров, клиенты которые еще пользуются им.

Для iikoCard пример настройки такой.:

*;778=23050001=950700562?* На самой карте отпечатан только номер *950700562* и в iikoCard введен именно этот номер, остальную часть трека мы не знаем.

В конфиге *iikoCard.front.config.xml* добавить настройку:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <?xml version="1.0" ?> <Config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"> ...... <CardMasks> <string>778=23050001=NNNNNNNNN</string> </CardMasks> </Config> ``` |

Масок может быть много. Прописывать надо в конфигах всех фронтов.

Для скидочных карт настраивается похожим образом, но нужен плагин *Plugin.Front.DiscountCardsAdapter*.

Конфигурация задаётся в %AppData%\iiko\CashServer\PluginConfigs\Resto.CashServer.DiscountCardsAdapter\DiscountCardsAdapter.config в таком же формате, как и в *iikoCard* и *iikoCrm*:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <?xml version="1.0" ?>  <Config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">      <CardTemplates>          <CardTemplate>778=23050001=NNNNNNNNN</CardTemplate>          <CardTemplate>5482NNNNNNNNN***=********************</CardTemplate>      </CardTemplates>  </Config> ``` |

Если файл конфигурации пуст, плагин ничего не делает.\
Можно задавать несколько шаблонов, тогда карта будет сопоставлена с каждым из них, и поиск будет выполнен по всем совпадениям.\
Стандартный парсер скидочных карт срабатывает после плагинного, только если плагинный ничего не нашёл.

На всякий случай напомню формат шаблона:

* N – любая используемая цифра

* \* – произвольный отбрасываемый символ

* любой другой символ – конкретный отбрасываемый символ
