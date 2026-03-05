---
title: Настройка iikoArrivals
source: https://ru.iiko.help/articles/#!knowledgebase/605
publication: Knowledgebase
---

# Настройка iikoArrivals

Настройка iikoArrivals
----------------------

---

короткая инструкция по быстрой настройке

\

В данной инструкции буду производить настройку рассчитанную на несколько ПК.

Инструкция - [https://ru.iiko.help/articles/#!special-iiko/iikoarrivals/](https://ru.iiko.help/articles/special-iiko/iikoarrivals)

\

1. Скачиваем Resto.Front.Api.WebServer - <https://rapid.iiko.ru/plugins/FrontWebApi/>

2. Помещаем плагин в папку фронта по пути установки iikoFront/plugins/
3. Открываем папку плагина и открываем в notepad++ конфиг плагина - Resto.Front.Api.WebServer.dll.config
4. Устанавливаем значения в BaseAddress - 127.0.0.1, что бы получилось следующее:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ```       <setting name="BaseAddress" serializeAs="String">         <value>127.0.0.1</value> ``` |

5. Устанавливаем значение в Port - 9042

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ```       <setting name="Port" serializeAs="String">         <value>9042</value> ``` |

6. Дальше открываем cmd от администратора и прописываем, по отдельности:

|  |  |
| --- | --- |
| netsh http add urlacl url=http://\*:9042/ user=Все | RU Windows |
| netsh http add urlacl url=http://\*:9042/ user=Everyone | EN Windows |

7. Запускаем Фронт смотрим что плагин запустился и видна строчка:

INFO [ 6] - Web server started.<http://127.0.0.1:9042/>

8. Скачиваем сам iikoArrivals, лучше последней версии - <https://rapid.iiko.ru/plugins/Arrivals/>

9. Разархивируем на диске C:/ в папку iikoArrivals (так проще)
10. Открываем папку C:/iikoArrivals/ в ней будет config.js открываем его через Notepad++
11. Ищем пункт -  "webServiceUrl": "<http://localhost:9042>"
12. Изменяем его на ip кассы что бы получилось:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` "webServiceUrl": "http://192.168.0.123:9042" ``` |

13. Пробрасываем порты для монгуста (это служба которая запускает веб интерфейс арайвалса, не путать с WebServer):

|  |  |
| --- | --- |
| netsh http add urlacl url=http://\*:3100/ user=Все | RU Windows |
| netsh http add urlacl url=http://\*:3100/ user=Everyone | EN Windows |

14. Запускаем mongoose.exe, открывается браузер, выбираем нужный стиль, проверяем работает или нет.

Из вне подключемся по адрессу кассы к [http://192.168.0.123:3100](http://localhost:9042) 

\

Важные дополнения

---

\

* При изменении любых настроек и перезапуска мангуста, не забываем сбрасывать кеш или ctrl + f5
* При ошибках работы в браузере, нажать F12 (в самом браузере) и изучать консоль, так как очередь не логируется в файлах(в актуальных версиях в файле config.js необходимо в "**"logConsole": false,**" изменить false на true).
* Если не получается настроить корректную работу WebServer на порту 9042, попробуйте изменить порт на 9043 и т.д
* Так же бывает такое что в логе WebServer видно очень много подключений, в этом случае лучше изменить порт, поскольку может быть что служба другого сервиса работает по этому порту.
* При первом запуске лучше запустить фронт от Администратора.
* Если главная касса не доступна, то проверьте доступность WebServer, подключившись к нему из браузера, будет примерно такая ошибка, это значит что WebServer доступен и работает:

![](_media/sBa3Nxa_nCK4DLFc1zxVfxFgEHd_xNcXWpvC0zj4FHZMpWmGTetiDGqecmI_GxuqzLa5BQG020OuqQK8VBBLFo7hesDTn8EVfVzak6owW7NJ84parDX0utPzwuVu-fhgFZtJF-_ngj23enMVi47k1d19wc0s8A2w2wd3cjEAh8b9lWmHhcCPXqNldeS5uQ.png)

* При каждом открытии ссылки в браузере (ip\_кассы:3100) забивается одна лицензия WebServer. Чтобы сбросить, нужно перезагрузить фронт.

\

Мини FAQ по ошибкам

---

\

- Заблокированы файлы плагина (скачанные dll из архива плагина, или мангуста перед извлечением надо было разрешить (редко, но случается)

- Корректное отображение UI в браузере (не выполнен сброс кеша или ctrl + f5).\

- Имеется несколько резерваций порта, (где + - не правильная, \* - правильная)

Примеры использования netsh:

Добавить:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` netsh http add urlacl url=http://*:9042/ user=Все ``` |

\

Вывести список резервирования портов:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` netsh http show urlacl ``` |

\

Удалить:

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` netsh http delete urlacl url=http://*:9042/ ``` |

\

\
