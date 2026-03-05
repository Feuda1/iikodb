# Интеграция с Mindbox - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/1840185345/Mindbox

Open image-20250917-043235.png

![image-20250917-043235.png](https://media-cdn.atlassian.com/file/40288530-f71d-446f-b32d-b57661563b3c/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-1840185345&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xODQwMTg1MzQ1IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTA1MCwibmJmIjoxNzcwMjE2MTcwLCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.y9fQNXylw9k1d6IixhRyqY1dcU05rlfK8zmyUSGv-8k&width=248)

Платформа автоматизации маркетинга

Интеграция осуществляется на уровне плагина Resto.Front.Api.MindBoxPlugin.dll через External Loyalty (REST API).

Порт для интеграции в настройках WaiterServer Plugin: **7002** (по умолчанию)

Open image-20250917-045556.png

![image-20250917-045556.png](https://media-cdn.atlassian.com/file/2f53c3fe-8540-457f-9d56-f2e9869b4b22/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-1840185345&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xODQwMTg1MzQ1IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxOTA1MCwibmJmIjoxNzcwMjE2MTcwLCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.y9fQNXylw9k1d6IixhRyqY1dcU05rlfK8zmyUSGv-8k&width=670)

Порт может быть изменен через конфиг-файл Resto.Front.Api.MindBoxPlugin.dll.config.

Аткуальное значение порта можно узнать через параметр  
<setting name="server\_port" serializeAs="String">  
<value>7002</value>  
</setting>  
  

* * *

Информация
----------

[Сайт разработчика](https://mindbox.ru "https://mindbox.ru")

[Скачать дистрибутив плагина](https://rapid.iiko.ru/plugins/Smart%20MindBox "https://rapid.iiko.ru/plugins/Smart%20MindBox")

[Инструкция пользователя](https://mindbox.notion.site/IIKO-1c6ae8d0451b406da6c7ba44d78aacc7 "https://mindbox.notion.site/IIKO-1c6ae8d0451b406da6c7ba44d78aacc7")

[Инструкция по установке и настройке](https://mindbox.notion.site/IIKO-f829c23be74042bb8adf8dcc2d1a2c08 "https://mindbox.notion.site/IIKO-f829c23be74042bb8adf8dcc2d1a2c08")

* * *

Поддержка
---------

Контакты службы поддержки для конечных клиентов и сервисных партнеров iiko

[mailto:info@mindbox.ru](mailto:info@mindbox.ru "mailto:info@mindbox.ru")

+7 (495) 921 36 44