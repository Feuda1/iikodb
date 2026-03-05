# Работа нескольких аппаратов на одном ПК в режиме RNDIS — Teletype

Source: https://teletype.in/@poscenter/2kkt

Перед началом настройки следует у одного из аппаратов установить в таблице 1 поле 1 значение 2

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcw25XOakx6fZhPyTlnvXkrlObin9jBFVFetZ7bINWq4ZDiKzE5-pQ4ahT2GGcCxIERdIr8A2BMzwWGNKL7jSxK9vO1_Yl4QmND2OsyIA-SzWaXTUUxGTqcdwlD8ibOEvbZ2i71LsO5rlAFVU6rXMQXUD-t?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_hkis2.jpg)

У второго аппарата оставить в таблице 1 поле 1 значение 1, по умолчанию.

Теперь аппараты не путаются, если их включить не в том порядке. У них будут разные идентификаторы оборудования и система будет их видеть как разные устройства.

Следует выключить оба аппарата, а затем уже в любом порядке включить.

В инструкции ниже указаны определенные IP. На самом деле можно указывать любые IP по правилам:

*   первые три цифры IP у адаптера и аппарата должны быть одинаковые, а последняя цифра - разная
*   Ни один IP не должен совпадать с другим IP в том числе с другими устройствами в сети

Правильно:

IP в таблице 16 у первого аппарата: 192.168.137.87

IP у адаптера RNDIS у первого аппарата: 192.168.137.55

IP в таблице 16 у второго аппарата: 192.168.137.211

IP у адаптера RNDIS у второго аппарата: 192.168.137.116

IP в таблице 16 у первого аппарата: 192.168.5.33

IP у адаптера RNDIS у первого аппарата: 192.168.5.255

IP в таблице 16 у второго аппарата: 192.168.199.2

IP у адаптера RNDIS у второго аппарата: 192.168.199.3

Неправильно:

IP в таблице 16 у первого аппарата: 192.168.137.99

IP у адаптера RNDIS у первого аппарата: 192.168.137.99

IP в таблице 16 у второго аппарата: 192.168.136.211

IP у адаптера RNDIS у второго аппарата: 192.168.137.116

Настройка первого аппарата
==========================

Устанавливаем связь с первым аппаратом.

И придумываем ему имя:

![](https://img2.teletype.in/files/1f/07/1f070c35-ffd6-42b6-99bb-31100d8971f6.png)

![](_media/pos_h5z6t.png)

Включаем режим RNDIS в таблице 21:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdVrv4BHJio4JQjeATXjFENzZhQi27XSVWz43RLtKhYZIKWMZ9HJLi77vDOK0P9PvDmhLcPNXVBVDtpaGz633rT2QwA-QtNxPPCTjV1oU-kT6sf1NrqZ_oQ6GdhDUjtKA-mOL9rNmwZh1C9dA7Zn9CJrWY?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_izgptd.jpg)

Настраиваем IP в таблице 16:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdZ8myT-R8fB7aixozMQGUjFpPl5UMNfRbBvHre711qBPqJ36_l5z7WfJFitOwnjYCYTkp3-j-yl6w8CI_bLNRj5TZl9c2lwQ0A-N2J7efQxnddE3GsfZ4Sau1NmePo_1XkGX7TgycVlKH746JIJ1mNyqM?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_ck1c0t.jpg)

В поле 19 включаем связь со службой kktproxy и указываем IP адрес адаптера, который не должен совпадать с IP в полях 3-6 на картинке выше:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdho3sp0QccGIFe96U-JnnERBldntUqRakW-q9VIw1lGZYDWKNMFAdqayaQyPgsfaRYTOxVan4yj9WYW53rUjO5bE0FfM8dOiSEU1oBphP4SF6-N7cJsOruceuUT5AdPugs3D01GYjuPnREbVw_wpByXqs?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_rz8gt7.jpg)

Этот айпи должен совпадать с аресом Ipv4 ниже

Перезагружаем аппарат и настраиваем адаптер в панели управления:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfQz0Hj0Hqq_DkquX7BNRUtDnXO8kzpZ2HAncA_cb34faNem9nXVvSFpDnvI56hvUFZFK1UrqXZYLC9apmqBcpjFwXiD5YORTMwKwGcc4xGLMh0VnOVuJCQw6c-MfxjhzzB-ipRMiE3xpxwG6FQYagCerQ?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_61s9d6.jpg)

Если возникла ошибка, то переходим [сюда](/@poscenter/2kkt#MjYq)

Проверяем, что ip присвоился:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcqge9spDzNXupzzxODoOixdztmY2BpLQt7KHO51ujXpYADFBHvCyUtFzTigxh2f6CrKR6kSjmfE8bNMzwzv65QPH9OHwEL34K8HsbhZ59jyRasYAk4pTzQ_aOFQ5feTV_ZNMNNjpxbPewoJgm_sINqJ-s?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_x5dvru.jpg)

Если IP присвоился, то настраиваем второй - переходим [сюда](/@poscenter/2kkt#impy).

Возникли нюансы
---------------

Если IP стоит какой-то другой или возникла ошибка при его присваивании, то перенастраиваем:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdCf0lazzfLzbq2bs8n6U7MGvsG9F8mUY4GazecEIjAPr3kQqOk3xRZFhRq47-lTQW5nczZHE2Se16gvofWcYzVWe8pI4TKnuIhmIfWNRFJgLjsKhW2wg-kFobyrcMS4UoZUOeMt18JCRvIh2f7ebRdTo8?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_bv2bcw.jpg)

Теперь связь с аппаратом если и в таблице 16 указываем новый ip адрес адаптера:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXek5jKA_-aaa2hGMKNp73icLQdaBaZritKDnjBW6tHBBcL2UxbGMqJyORy82F5QxlPj1Tce_rLRr7KoIVxdWDC2CCGBcdQ8KtvajawvnxH-uPE1hIWhj8is3cxv38cPkmQyZIMQXebZDecDWOCt9hKKxg?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_xpnvf.jpg)

Настройка второго аппарата
==========================

Устанавливаем связь со вторым аппаратом и придумываем ему имя:

![](https://img1.teletype.in/files/c9/d9/c9d9b333-d87a-45fe-aa49-ac2abe807195.png)

![](_media/pos_57cwvi.png)

Включаем режим RNDIS в таблице 21:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdVrv4BHJio4JQjeATXjFENzZhQi27XSVWz43RLtKhYZIKWMZ9HJLi77vDOK0P9PvDmhLcPNXVBVDtpaGz633rT2QwA-QtNxPPCTjV1oU-kT6sf1NrqZ_oQ6GdhDUjtKA-mOL9rNmwZh1C9dA7Zn9CJrWY?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_izgptd.jpg)

Настраиваем IP в таблице 16, но уже другой, который не совпадает с предыдущими:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcGoftEVvX4ZqIUFzECnlNMpeZX04aXEk0sEtVI-4aqU6zOlLFeXWJ7YQf-YIZ0p3VtOyAyviRb1aUrT3kCzR_-IrVdTKc0hBPmWY0YVbG2IyrlwnkU3LJ--8sYv0X8fCFRld9489sl1JszPG9KGluXex4?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_rdinq8.jpg)

Указываем IP-адрес адаптера, который тоже не должен совпадать с предыдущими:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXehljwAUg1ZFIT12WUD1STEE38ym28o_0ohKYIqgmQc2cMYasbYNB1JncK6fH5Gcaalp09qreGC8WOxEXi9Ogn0vppji9-K7RKby6kUgtB4PkXGMh30Ep61zwQX6Yka01JmlUVoFO7z9pfbBnPm8IlZdw?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_z18kqb.jpg)

Этот IP должен совпадать с айпи адресом ниже

Перезагружаем аппарат. В настройках указываем этот же IP:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdMABJZpT2a96hUczhmCQfZ60noM2WSXRa4GjtQ4BOY0866CtVGpQqv-yZtwxLDaD7NbLNQPkUI34C03hn6hcz_pzfvB9V4KP7MPW5eGnTtM0qJUDe4kuAfwfYIY_tYg0g_pryE2Xc8wSrG1kij4C3yzw?key=QoyE_kilPLEVkJ4fx8Eogg)

![](_media/pos_wjbf6o.jpg)

Теперь оба передают данные в ОФД, не путаются между собой, не требуют "галочек" и "мостов".

Обратная связь: support@poscenter.ru