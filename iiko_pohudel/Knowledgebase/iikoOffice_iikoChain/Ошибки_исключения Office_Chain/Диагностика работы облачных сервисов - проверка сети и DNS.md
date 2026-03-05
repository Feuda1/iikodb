---
title: Диагностика работы облачных сервисов - проверка сети и DNS
source: https://ru.iiko.help/articles/#!knowledgebase/579
publication: Knowledgebase
---

# Диагностика работы облачных сервисов - проверка сети и DNS

В статье приведено описание действий для диагностики проблем с DNS для выявления проблем работы облачных сервисов - хостинг iiko, iikoCard, iikoTransport, iikoWeb.

Возможны проблемы в работе глобальной системы DNS, чтобы определить, проблема "у нас" (мы можем такую проблему исправить) или проблема "глобальная" (на исправление которой мы не можем влиять), необходимо выполнить несколько команд.\
 Команды приведены для ОС Windows, но, с некоторой адаптацией, подойдут и для Linux + Android (на него предварительно нужно установить дополнительное приложение)

Также для более глубокого изучения проблемы рекомендуем Вам ознакомится со статьей [[Диагностика сети]]. \

### Инструкция

1. Проверяем работу облачного сервиса api-ru.iiko.services.\
2. Запустить командную строку cmd\

   ```
   nslookup api-ru.iiko.services
   ```

   Вывод команды\
    *Нормальный:\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Код |
   | ``` Server:  UnKnown Address:  192.168.*.* Name:    api-ru.iiko.services Address:  185.65.148.157 ``` |

   \
   Вывод команды\
   Е*сть проблемы:\**

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` Server:  UnKnown Address:  192.168.*.*  *** UnKnown can't find api-ru.iiko.services: Non-existent domain ``` |

   \
3. В случае наличия проблемы в предыдущем пункте выполнить команду

   ```
   nslookup -type=SOA iiko.services
   ```

   Вывод команды\
    *Нормальный:*\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` Server:  UnKnown Address:  192.168.*.*  Non-authoritative answer: iiko.services         primary name server = mdns.iiko-systems.com         responsible mail addr = admin.iiko.services         serial  = 2021090101         refresh = 14400 (4 hours)         retry   = 3600 (1 hour)         expire  = 2592000 (30 days)         default TTL = 600 (10 mins) ``` |

   \
   Вывод команды\
   *Есть проблемы*:\

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  Code |
   | ``` Server:  UnKnown Address:  192.168.*.*  *** UnKnown can't find api-ru.iiko.services: Non-existent domain ``` |

   \
4. В случае наличия проблемы в предыдущем пункте выполнить последовательно эти команды\
    Для доменов \*.iiko.it:\

   ```
   nslookup xhosm-test.iiko.it mitdns.iiko-systems.com
   ```

   ```
   nslookup xhosm-test.iiko.it sitdns.iiko-systems.com\
   здесь "demo.iiko.it" необходимо заменить​ на адрес сервера клиента.
   ```

   ```
   nslookup -type=SOA iiko.it mitdns.iiko-systems.com
   ```

   ```
   nslookup -type=SOA iiko.it sitdns.iiko-systems.com
   ```

   Для остальных доменов:\

   ```
   nslookup api-ru.iiko.services mdns.iiko-systems.com
   ```

   ```
   nslookup api-ru.iiko.services sdns.iiko-systems.com
   ```

   ```
   nslookup -type=SOA iiko.services mdns.iiko-systems.com
   ```

   ```
   nslookup -type=SOA iiko.services sdns.iiko-systems.com
   ```

   Вывод команды должен быть схож с теми, что описан в предыдущих пунктах.
5. В случае успеха в предыдущем пункте выполнить команду:\

   ```
   nslookup api-ru.iiko.services 8.8.8.8
   ```

   ```
   nslookup -type=SOA iiko.services 8.8.8.8
   ```

   Вывод команды должен быть схож с теми, что описан в предыдущих пунктах.\

**Какие выводы можно сделать из результатов выполнения проверок:**\
 Выводы очень приблизительные и упрощённые, всегда возможны "варианты"\
 п.2 – успешен: проблема не в DNS, а в чём-то другом, возможно требуется привлечение специалиста к решению\
 п.2 – не успешен, п.3 – успешен: возможно проблема "на нашей стороне", либо опечатка в наименовании домена\
 п.2.-- не успешен, п.3 – не успешен, п.4 – успешен: у нас всё работает, проблема "глобальная" (возможно что-то с DNS у провайдера клиента)\
 п.2.-- не успешен, п.3 – не успешен, п.4 – успешен, п. 5 – успешен: у нас всё работает, проблема "глобальная" (возможно что-то с DNS у провайдера клиента), порекомендуйте клиенту сменить настройки DNS серверов на сервера Google (8.8.8.8 и 8.8.4.4)\
