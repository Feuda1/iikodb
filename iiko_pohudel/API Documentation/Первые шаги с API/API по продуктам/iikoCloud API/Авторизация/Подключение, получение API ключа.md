---
title: Подключение, получение API ключа 
source: https://ru.iiko.help/articles/api-documentations/podklyuchenie-poluchenie-api-klyucha
publication: API Documentation
---

# Подключение, получение API ключа 

Для работы c iikoCloud API нужно создать **API-ключ**, который в дальнейшем используется в запросах.

Процесс создания API-ключа
--------------------------

Для создания API-ключа:

1. Перейдите в ЛК iikoWeb по ссылке *https://xxx-xxx-xxx.iikoweb.ru/navigator/ru-RU/index.html#/main* (дается при [получении демо-стенда](https://ru.iiko.help/articles/api-documentations/~kak-poluchit-demo-stend))  или из iikoOffice (Обмен данными - iikoTransport: Настройка iikoTransport)![](_media/connect-to-iiko-cloud-2023-01-30.png)
2. Перейдите в раздел "**Настройки Cloud API**"![](_media/connect-to-iiko-cloud-2024-02-26.png)
3. Вы открывшимся окне нажмите на кнопку  **"Добавить интеграцию"![](_media/connect-to-iiko-cloud-2024-02-26-1.png)**
4. Введите **Имя api логина и Email .** В  **Имя api логина**можно указать, для чего он используется — для сайта или мобильного приложения Driver App. Автоматически сгенерируется сам **Api-ключ** и установится галочка **Активный**. Заполните **Email** - на него будут приходить важные уведомления системы.![](_media/connect-to-iiko-cloud-2024-02-26-2.png)
5. Подключите рестораны для этого перейдите на вкладку **"ПОДКЛЮЧЕННЫЕ ТОЧКИ"**, которые работают с этим API-ключом: нажмите **Добавить точку,** установите галочки напротив нужных ресторанов**.**
6. **![](_media/connect-to-iiko-cloud-2024-02-26-4.png)**
7. Нажмите кнопку **Сохранить.**
8. Настройка завершена.

После создания ключа необходимо перейти на вкладку "Организации"

![](_media/connect-to-iiko-cloud-2024-04-04.png)

\

Далее нужно выбрать точку, где необходимо включить работу транспорта.

![](_media/connect-to-iiko-cloud-2024-04-04-1.png)\

Далее ставим галочки на против терминалов:

![](_media/connect-to-iiko-cloud-2024-04-04-2.png)

Нажмите кнопку **Сохранить.**

**[[Настройка Cloud API]]**

Как проверить, что ресторан на Cloud-тарифе
-------------------------------------------

Выполните метод получения данных [организации](https://api-ru.iiko.services/docs#tag/Organizations/paths/~1api~11~1organizations/post), в ответе метода будет выведена переменная "isCloud" со значением true/false.

\

