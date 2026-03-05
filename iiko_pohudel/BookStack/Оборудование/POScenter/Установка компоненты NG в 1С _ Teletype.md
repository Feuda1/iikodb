# Установка компоненты NG в 1С — Teletype

Source: https://teletype.in/@poscenter/1Cng

Установленная версия Драйвера ККТ не имеет значения - компонента NG работает независимо от версии. Компонента работоспособна и без предустановленного Драйвера ККТ. Рекомендуем установку Драйвера ККТ для первоначальной настройки связи с ККТ и значений таблиц.

Скачать актуальную версию драйвера NG и Драйвера ККТ можно по первой ссылке в поиске в интернете "док штрих" [https://teletype.in/@poscenter/doc.shtrih-m.ru](/@poscenter/doc.shtrih-m.ru#QPUI), а также в [Базе Знаний Центр-К](https://optposcenter.ru/file-storage/folder2481/#ftop)

[Компонента для 1С с версией БПО 4.7 версии 2.9.0.311](https://github.com/olefard/poscenter_fr_drv_ng/releases/download/1.7.0-34-g57ef3dc/one_s_fr_drv_ng_47_2.9.0.311.zip)

[Компонента для 1С с версией БПО 4.6 версии 2.9.0.311](https://github.com/olefard/poscenter_fr_drv_ng/releases/download/1.7.0-34-g57ef3dc/one_s_fr_drv_ng_46_2.9.0.311.zip)

[Компонента для 1С с версией БПО 4.4 версии 2.9.0.311](https://github.com/olefard/poscenter_fr_drv_ng/releases/download/1.7.0-34-g57ef3dc/one_s_fr_drv_ng_44_2.9.0.311.zip)

[Компонента для 1С с версией БПО 4.1 версии 2.9.0.311](https://github.com/olefard/poscenter_fr_drv_ng/releases/download/1.7.0-34-g57ef3dc/one_s_fr_drv_ng_41_2.9.0.311.zip)

[Компонента для 1С с версией БПО 3.2 версии 2.9.0.311](https://github.com/olefard/poscenter_fr_drv_ng/releases/download/1.7.0-34-g57ef3dc/one_s_fr_drv_ng_32_2.9.0.311.zip)

В случае,если ни одна из версий не заработает, необходимо обратиться к специалисту 1С для обновить библиотеку подключаемого оборудования (БПО). Также можно попробовать использовать компоненты, которые входят в состав Драйвера ККТ, согласно инструкции.

Установка компоненты
--------------------

Необходимо выполнить "чистую" установку компоненты без использования компонент встроенных в конфигурацию 1С, так как они, как правило, более ранних версий.

В конфигурации 1С заходим в раздел "Подключаемое оборудование":

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfKOJ8O7WVNjFWRmi8ktJ0c-ZhW5KWAtnhS2MqirS0ySThuOla5LdJipVUq5jtcS-520snmLdVp_PnkfGQd91BhFuKrRKl1a6P6aM0kqvZvrknvQWCGNWmL6VCXbGIbvbrNC-w6hMq6X8HeABJiwCjRzks?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_21usn3.jpg)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe1XhnBaINs1T837XfRMBOX24wjFEaI38MWdY7k13IZOWD4cj1rbMC1qB6dtMeWEzLfhwwaxoBPveAA384TJKJjiAc5BurVtP3UsdNfhiR5MszXyzer4Hth30xJPYHBUgkV7SZEBfqZVTpuUrSOjVTwyII?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_xjyfj5.jpg)

Открываем список "Драйверы оборудования":

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXevBnQrPgObQrwaP8a68uWxmqqVIKxM8jV25qln7M4qdVoswBtL6ZWthl-EnQya4M9nT405MWONyA3N-g3LYV8MB-0WylQcw67FoOoq0jGw17VneVOeLIvffHbJCYFqic0sQEDDul6WOKd42hPgAqRVOw?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_807uxg.jpg)

Добавляем новый в базу:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfWh_994aUldVR4PjVrlN9MJKlPFWbOnl5NdlXYGgixNZFDGdgi_ffpvohgEaDQNjbUbTpYfIYD-DC1Ea84TYLv8dCnUOYX1l7CoslkGGM_E8RbnQWQyw0TiCrsRsThJz9dyu1iIw_pUAbawFuNA-rUKd0?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_9b5h5g.jpg)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdAuBb93aHNixPuAkntcOR9xiQm60szKYqySVliuxaNEFkAEp2zEFifAOvk8YkINtWqFWBNegD3NKM0py7effvih6KWA7vXLJv_86HZ0UCIArxuTIwEtn3zhv8Sq0WP5rUqsgTBna7P5sa4jHAYl80QJ4Y?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_6ghghk.jpg)

Указываем путь к файлу архива компоненты NG.

![](https://img3.teletype.in/files/20/da/20da9b90-32fe-4e6a-932b-359135c20ed6.png)

![](_media/pos_5gj9s.png)

Настройка компоненты
--------------------

Следует вернуться в закладку “Поддержка оборудования” и перейти в раздел “Подключаемое оборудование:

![](https://img2.teletype.in/files/de/6b/de6bf320-3ab3-4822-8720-40817be5791b.png)

![](_media/pos_w8v0sn.png)

Подключить новое - Тип оборудования: Драйвер ККТ - Драйвер оборудования:

На данном этапе важно проявлять внимательность,чтобы ошибочно не установить встроенную компоненту ПОСЦентр: ККТ с передачей данных в ОФД (ФФД 1.2) NG, которая имеет более раннюю версию и не содержит важных исправлений. Необходимо выбрать **POScenter: Драйвер ККТ с передачей данных в ОФД (54-ФЗ) NG:**

![](https://img2.teletype.in/files/d1/46/d146e40f-16c6-469f-83a5-34b9a1df5079.png)

![](_media/pos_qjcf3g.png)

Укажите  организацию, наименование рабочего места, запишите и закройте окно настроек и перейдите к настройкам параметров подключения:

![](https://img2.teletype.in/files/5c/cb/5ccb2b8d-ec37-4d73-8ad3-891ce4ae62af.png)

![](_media/pos_06ul0v.png)

![](https://img2.teletype.in/files/90/46/90468250-49b2-4d7e-a994-bd0eef3c0045.png)

![](_media/pos_32okzi.png)

Рекомендуется настроить подсчет суммы НДС через ККТ:

![](https://img1.teletype.in/files/44/25/442579aa-324c-4587-9b7b-298e15032930.png)

![](_media/pos_1cjtlw.png)

Если предполагается реализация маркированных товаров, то обязательно настроить часовую зону:

![](https://img3.teletype.in/files/eb/65/eb65fd4d-5468-4ce4-8763-b9b6294e56f1.png)

![](_media/pos_pryln.png)

Настройка справочника "Кассы ККМ"
---------------------------------

Часто дополнительно требуется настроить раздел “Кассы ккм”

Осуществляем поиск в конфигурации 1С по ключевому сочетанию “кк”:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd3FhmHgExLc96pIm5D75dLTKS_POzBONsCIL0PXVKpUZg-bL-QkRBjdi3hpkKfK22aTnnuR-TRl7f1WvBaHlFopyjgowXZetvucS0wrdwIXSUJ4Dq0zuDOUUSGpDWVCoQBcXJAgmm2R_dbxnzClnO168k?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_s7z2jl.jpg)

Если данный пункт не обнаружен, то необходимо произвести настройку иным способом.

Создаем рабочее место, если не было создано ранее:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfs7W7Uh45ilZ2a4s1-H9WlzZ5UeRhDrKdlE_6TRXnEfMbLQKoDKVrmZBUGU4HMnLdcmsiiLiN11GxtP7cIxJ6FPybaE_CRznqL0_X_OzqRqPCIJtijaui32ODKGsofXRiqsNQIBfdz_4nbDNOwXncsQuk?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_s3kwii.jpg)

Указываем требуемые данные и записываем:

![](https://img2.teletype.in/files/1c/d4/1cd4a0fa-eda0-400b-830f-8bbf2a0a34e6.png)

![](_media/pos_pgs0uo.png)

Обратная связь и поддержка: support@poscenter.ru