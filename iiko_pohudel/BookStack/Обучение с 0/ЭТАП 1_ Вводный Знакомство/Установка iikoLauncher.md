<p class="callout success">**IikoLauncher - внутренняя разработка Денвик - утилита , разработанная для удобства запуска iiko из KeePass.**</p>

На рабочем компьютере **iikoLauncher** можно посмотреть через следующий путь: *C:\\Program Files\\iikoLauncher*

**Открываем файл *config* с помощью *Блокнота.***

[![image.png](_media/9tDeuS9pEjbZIzwQ-image.png)](_media/9tDeuS9pEjbZIzwQ-image.png)

**Состав конфигурационного файла:**

*{*

 *"iikoPath": "d:\\\\iiko",*

 *"iikoDefaultLogin": "denvic",*

 *"partnersLogin": "",*

 *"partnersPwd": "",*

 *"phpsessioniiko": "dphh01ilstc8l4kb0f2vlnkt14",*

 *"useIikoUser": false*

*}*

<p class="callout warning">**Нас интересует 2 первых параметра.**</p>

 *1) "iikoPath": "d:\\\\iiko" - расположение установленных дистрибутивов айко.*

*2) "iikoDefaultLogin": "denvic" - логин по умолчанию (практически всегда остается "denvic" ).*

**Данный компонент работает через KeePass.**

На скриншоте ниже (как пример) стрелочкой обозначен доступ к iiko-серверу клиента. Разработка показывает, какая актуальная версия iiko установлена у клиента.

[![image.png](_media/RLXtavxxj3ujtOlN-image.png)](_media/RLXtavxxj3ujtOlN-image.png)

#####   


#####   


<p class="callout danger">**НЕ УДАЛОСЬ ПОДКЛЮЧИТЬСЯ?**</p>

Если через KeePass не удается подключиться, заходим в [https://pp.iiko.ru/ru/cabinet/clients.html](https://pp.iiko.ru/ru/cabinet/clients.html) и выбираем параметр "Пароль iikoUser".

[![image.png](_media/47SCeSX6d7vgytGE-image.png)](_media/47SCeSX6d7vgytGE-image.png)

Вставляем в окно входа iiko логин: **iikoUser** и сгенерированный в партнерке пароль, затем осуществляем вход в сервер нужной нам организации.