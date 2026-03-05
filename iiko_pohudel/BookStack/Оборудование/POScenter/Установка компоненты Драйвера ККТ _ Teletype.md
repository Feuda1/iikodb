# Установка компоненты Драйвера ККТ — Teletype

Source: https://teletype.in/@poscenter/1Cdrv

Скачать актуальную версию Драйвера ККТ можно по первой ссылке в поиске в интернете "док штрих" [https://teletype.in/@poscenter/doc.shtrih-m.ru](/@poscenter/doc.shtrih-m.ru)

[Драйвер ККТ 5.20 с поддержкой БПО 4.6 x32](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D1%80%D0%B0%D0%B9%D0%B2%D0%B5%D1%80_%D0%9A%D0%9A%D0%A2)

[Драйвер ККТ 5.20 с поддержкой БПО 4.6 x64](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D1%80%D0%B0%D0%B9%D0%B2%D0%B5%D1%80_%D0%9A%D0%9A%D0%A2)

[Драйвер ККТ 5.19 с поддержкой БПО 4.4 x32](https://optposcenter.ru/file-storage/file3109/)

[Драйвер ККТ 5.19 с поддержкой БПО 4.4 x64](https://optposcenter.ru/file-storage/file3110/)

[Драйвер ККТ 5.17 с поддержкой БПО 4.1 и 3.2 x32](https://optposcenter.ru/file-storage/file2940/)

[Драйвер ККТ 5.17 с поддержкой БПО 4.1 и 3.2 x64](https://optposcenter.ru/file-storage/file2924/)

Установка компоненты
--------------------

Требуется выполнить "чистую" установку компоненты без использования встроенных в конфигурацию 1С, которые могут быть более ранних версий.

### Определение разрядности и установка ТД

Предварительно необходимо определить разрядность конфигурации 1С чтобы понять какую из версий Драйвера ФР использовать (х32 или х64). Допускается установка сразу двух версий- х32 и х64. Совместная установка не приводит к коллизиям.

Открываем диспетчер задач (нажать Ctrl+Shift+Esc на клавиатуре)

Проверяем версию 1С - х32 или х64 бит:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeK446T1v38r-g50iIvfkoggPkd7LI1pZNtWcIjCQ15AcHZKuJSDV8RuBUgfhjkrRQBJsvQ8uXq7_ox7dxJ-k9015XGni2oSnVTSMVvNchyvOJlAayBitflxXTFqzS_NY1xY40e5fDeakFdYzeCs2xlINw4?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_lbn3uo.jpg)

Так как версия 1С не отмечена как 32-битная, то ее разрядность 64-бит. В этом случае необходимо выбирать версию Драйвера ККТ также 64-битную.

Ссылки для скачивания версий Драйвера ККТ приведены в начале страницы.

Устанавливаем, проверяем связь, запоминаем параметры связи:

![](https://img1.teletype.in/files/47/db/47db88ce-7818-400a-9947-3b2be257c4ce.png)

![](_media/pos_upo9nw.png)

### Добавление компоненты

В конфигурации 1С переходим в раздел "Подключаемое оборудование":

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfKOJ8O7WVNjFWRmi8ktJ0c-ZhW5KWAtnhS2MqirS0ySThuOla5LdJipVUq5jtcS-520snmLdVp_PnkfGQd91BhFuKrRKl1a6P6aM0kqvZvrknvQWCGNWmL6VCXbGIbvbrNC-w6hMq6X8HeABJiwCjRzks?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_f8tbt.jpg)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe1XhnBaINs1T837XfRMBOX24wjFEaI38MWdY7k13IZOWD4cj1rbMC1qB6dtMeWEzLfhwwaxoBPveAA384TJKJjiAc5BurVtP3UsdNfhiR5MszXyzer4Hth30xJPYHBUgkV7SZEBfqZVTpuUrSOjVTwyII?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_01rdjc.jpg)

Открываем список "Драйверы оборудования":

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXevBnQrPgObQrwaP8a68uWxmqqVIKxM8jV25qln7M4qdVoswBtL6ZWthl-EnQya4M9nT405MWONyA3N-g3LYV8MB-0WylQcw67FoOoq0jGw17VneVOeLIvffHbJCYFqic0sQEDDul6WOKd42hPgAqRVOw?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_lyqwcj.jpg)

Добавляем новый в базу:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfWh_994aUldVR4PjVrlN9MJKlPFWbOnl5NdlXYGgixNZFDGdgi_ffpvohgEaDQNjbUbTpYfIYD-DC1Ea84TYLv8dCnUOYX1l7CoslkGGM_E8RbnQWQyw0TiCrsRsThJz9dyu1iIw_pUAbawFuNA-rUKd0?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_fuh1xr.jpg)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdAuBb93aHNixPuAkntcOR9xiQm60szKYqySVliuxaNEFkAEp2zEFifAOvk8YkINtWqFWBNegD3NKM0py7effvih6KWA7vXLJv_86HZ0UCIArxuTIwEtn3zhv8Sq0WP5rUqsgTBna7P5sa4jHAYl80QJ4Y?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_4k5768.jpg)

Указываем путь к архиву с компонентой.

Компонента Драйвера ФР расположена в папке Драйвера ФР.

Для драйвера POSCenter путь:

C:\\Program Files (x86)\\Poscenter\\DrvKKT\\Bin\\1C

C:\\Program Files\\Poscenter\\DrvKKT\\Bin\\1C

![](https://img3.teletype.in/files/ab/44/ab44e744-aeb7-4d9c-88cb-fa6f22a610f2.png)

![](_media/pos_0xp1w.png)

Для драйвера KKTLab путь:

C:\\Program Files (x86)\\kktlab\\DrvKKT\\Bin\\1C

C:\\Program Files\\kktlab\\DrvKKT\\Bin\\1C

Для классического Драйвера ФР (имя папки может варьироваться в зависимости от версии)путь:

C:\\Program Files (x86)\\SHTRIH-M\\DrvFR5\\Bin\\1C

C:\\Program Files\\kktlab\\SHTRIH-M\\DrvFR5\\Bin\\1C

На ранних версиях возможен запрос версии компоненты. Допускается указать произвольные цифры:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcm63g-pWcrwgsd7vKjmqQJ6L6KvhOTYWwk_KqQIlZARa8tkv5a_-6riTWOYyO-0Ss06pAe9D2_uibr_yxpz5NHNkVVI74Ty62KjBuQS7pDsvx_eT3zD_XuwtUl_YRW5bIutJ3swzLLyKsVbHP_7zUR_w?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_8s64vd.jpg)

### Настройка компоненты

Следует вернуться в закладку “Поддержка оборудования” и перейти в раздел “Подключаемое оборудование:

![](https://img3.teletype.in/files/e9/8e/e98e135b-01fe-457b-9557-0e1e51e75bb7.png)

![](_media/pos_bh8za.png)

Подключить новое - Тип оборудования: Драйвер ККТ - Драйвер оборудования.

На данном этапе важно проявлять внимательность,чтобы не установить встроенную компоненту ПОСЦентр: ККТ с передачей данных в ОФД (ФФД 1.2) NG, которая, как правило, входит в состав более ранних версий и не содержит важных исправлений, а так же с компонентой POSCenter NG с названием на английском языке. Следует выбрать **Посцентр: Драйвер ККТ с передачей данных в ОФД (ФФД 1.2):**

![](https://img4.teletype.in/files/f1/6c/f16c328f-33ce-4b9e-b893-b41b84034700.png)

![](_media/pos_vhm1k.png)

Укажите  организацию, наименование рабочего места, запишите и закройте окно настроек.

Настройка параметров подключения  ККТ:

![](https://img3.teletype.in/files/2a/7c/2a7cf7b5-5d9c-4719-854a-b2f8835f2817.png)

![](_media/pos_ytqiwl.png)

**Настройки следует указать аналогичные, ранее выполненным в Драйвере:**

![](https://img2.teletype.in/files/5e/b3/5eb35239-b578-4772-b9d1-e7005e9e5b09.png)

![](_media/pos_wycbf.png)

Пользователям, работающим с маркированной продукцией, обязательно настроить часовую зону:

![](https://img3.teletype.in/files/e0/00/e000e0f9-e548-4c77-b9b3-62013becba99.png)

![](_media/pos_u7cb99.png)

Настройка справочника "Кассы ККМ"
---------------------------------

Часто дополнительно требуется настроить раздел “Кассы ккм”

Осуществляем поиск в конфигурации 1С по ключевым символам “кк”:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd3FhmHgExLc96pIm5D75dLTKS_POzBONsCIL0PXVKpUZg-bL-QkRBjdi3hpkKfK22aTnnuR-TRl7f1WvBaHlFopyjgowXZetvucS0wrdwIXSUJ4Dq0zuDOUUSGpDWVCoQBcXJAgmm2R_dbxnzClnO168k?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_nrlf85.jpg)

Создаем рабочее место, если не было создано ранее и выбираем:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfs7W7Uh45ilZ2a4s1-H9WlzZ5UeRhDrKdlE_6TRXnEfMbLQKoDKVrmZBUGU4HMnLdcmsiiLiN11GxtP7cIxJ6FPybaE_CRznqL0_X_OzqRqPCIJtijaui32ODKGsofXRiqsNQIBfdz_4nbDNOwXncsQuk?key=psdgAvdhgdf2ddjhGVyowA)

![](_media/pos_6pb93l.jpg)

![](https://img2.teletype.in/files/d9/c9/d9c90bfc-6d10-4ff4-ad04-3da893fe4558.png)

![](_media/pos_0g61kk.png)

![](https://img1.teletype.in/files/06/e3/06e33090-7614-4a77-a3fa-19a2574feab8.png)

![](_media/pos_kmu73m.png)

Или такой вариант интерфейса:

Указываем требуемые данные и выполняем "Записать и закрыть"

![](https://img1.teletype.in/files/40/a7/40a7ed49-b716-43d8-95ed-ae6ce7f3534d.png)

![](_media/pos_eilcor.png)

Обратная связь и поддержка: support@poscenter.ru