#### **Выпуск МЧД и подписание через КриптоПРО инструменты**

**1) Заходим на сайт <u>[https://m4d.nalog.gov.ru/emchd](https://m4d.nalog.gov.ru/emchd)</u> - МЧД - Создать доверенность.**

[![image.png](_media/xtnzkpX8IN6vEOVY-image.png)](_media/xtnzkpX8IN6vEOVY-image.png)

**2)Выбираем тип доверенности, в нашем случае МЧД версии 003 по умолчанию.**

[![image.png](_media/R7axYOrkSYQ00TCN-image.png)](_media/R7axYOrkSYQ00TCN-image.png)

**3)Указываем внутренний номер доверенности (можно указать любой номер) и дату окончания доверенности (обычно делается на год).**

[![image.png](_media/hy0qKZJhSI7ff12B-image.png)](_media/hy0qKZJhSI7ff12B-image.png)

**4) Указываем категорию доверителя.**

[![image.png](_media/Cl2zM9hCC4X5g1Qw-image.png)](_media/Cl2zM9hCC4X5g1Qw-image.png)

**5) Заполняем данные о доверителе. Что-то из списка подтягивается автоматически, что-то нужно заполнять самостоятельно. Для этого необходимо, чтобы перед глазами была Карта партнера.**

[![image.png](_media/gSN0T2ww33eArUAC-image.png)](_media/gSN0T2ww33eArUAC-image.png)

**6)Заполняем категорию Представителя и его данные.**

[![image.png](_media/GLT5Vyco4SyBxK1q-image.png)](_media/GLT5Vyco4SyBxK1q-image.png)

[![image.png](_media/uQbEKUWET4Ct2CVD-image.png)](_media/uQbEKUWET4Ct2CVD-image.png)

**7) Общие сведения о полномочиях -выбираем "Многократное".**

[![image.png](_media/aQcsPyV9ZJdaONsV-image.png)](_media/aQcsPyV9ZJdaONsV-image.png)

**8) Состав полномочий монолитные, сами полномочия Росалкорегулирование.**

[![image.png](_media/iHjxqSVjSSXoKYXM-image.png)](_media/iHjxqSVjSSXoKYXM-image.png)

[![image.png](_media/C8byrfadqeFxWnT5-image.png)](_media/C8byrfadqeFxWnT5-image.png)

**9) Настройки доверенности: без пароля.**

[![image.png](_media/1BjvXLrHKfvX4dq5-image.png)](_media/1BjvXLrHKfvX4dq5-image.png)

---

##### **Далее создается файл <span lang="en-US">xml</span>, берем его и идём на ПК где есть Ключ [ЭЦП](https://moodle.denvic.ru/moodle/mod/lesson/view.php?id=1082 "ЭЦП") Организации.**

[![image.png](_media/gvLeqh9C9boMwX8F-image.png)](_media/gvLeqh9C9boMwX8F-image.png)

**1. Подключаемся к ПК и заходим в инструменты КриптоПро.**

[![image.png](_media/4rdSKK3BdbxFsbuW-image.png)](_media/4rdSKK3BdbxFsbuW-image.png)

**2. Выбираем "Создание подписи", а затем Сертификат ([ЭЦП](https://moodle.denvic.ru/moodle/mod/lesson/view.php?id=1082 "ЭЦП")) организации.**

---

[![image.png](_media/wi6Ml7nnyyKyQ7z6-image.png)](_media/wi6Ml7nnyyKyQ7z6-image.png)

3\. Выбираем файл для подписи (МЧД, которую мы сделали), путь, куда сохранить. Ставим галочку в разделе "Создать отсоединенную подпись".

<p class="callout warning">**На всякий случай** делаем 2 подписи, одну отсоединенную, вторую - нет и идем снова на сайт <u>[https://m4d.nalog.gov.ru/emchd](https://m4d.nalog.gov.ru/emchd)</u></p>

[![image.png](_media/VwZNvCqZHflWbNi8-image.png)](_media/VwZNvCqZHflWbNi8-image.png)

**4. Загружаем МЧД и подпись в реестр.**

[![image.png](_media/KjEkhLcfqNI6IF2G-image.png)](_media/KjEkhLcfqNI6IF2G-image.png)

[![image.png](_media/JQgjWTCChZJPKjJU-image.png)](_media/JQgjWTCChZJPKjJU-image.png)

**Как загрузим можем сразу проверить статус.**

[![image.png](_media/qiacvUhrnYbJyrqp-image.png)](_media/qiacvUhrnYbJyrqp-image.png)

**Указываем уникальный номер доверенности (можем его взять с МЧД, открыть файлм <span lang="en-US">xml</span> через <span lang="en-US">notepad).</span>**

[![image.png](_media/vJiKNbpFxMO2E8IS-image.png)](_media/vJiKNbpFxMO2E8IS-image.png)

[![image.png](_media/vEEeQbwhRLcENwZ7-image.png)](_media/vEEeQbwhRLcENwZ7-image.png)

[![image.png](_media/Ed1pfKEsXBObEFDn-image.png)](_media/Ed1pfKEsXBObEFDn-image.png)

**<span lang="en-US">5. Далее с этими файлами идем на ПК где установлен УТМ и вставлен ключ ЭЦП Физлица, на которого делали МЧД и генерируем ФСРАР сертификат.</span>**

---

####  **Генерация RSA-сертификата**

  
  
**Шаг 1.** Войдите в сервис транспортного модуля ЕГАИС **по адресу localhost:8080** и выберите — **Генерация ключа доступа к ЕГАИС**.

Выберите роль доступа — **Физическое лицо с машиночитаемой доверенностью** и загрузите XML-файл и файл подписи, созданные на предыдущих этапах.

[![image.png](_media/Qc1zLxVPRWevivXV-image.png)](_media/Qc1zLxVPRWevivXV-image.png)

[![image.png](_media/AsGjkuUoYGHA0HtO-image.png)](_media/AsGjkuUoYGHA0HtO-image.png)

**RSA-сертификат через УТМ будет записан на аппаратный ключ также, как и при генерации через ЛС ЕГАИС.**

**Шаг 2.** Выбираем место осуществления деятельности:

[![image.png](_media/xlnbexwYrmu4owRE-image.png)](_media/xlnbexwYrmu4owRE-image.png)

**Шаг 3. Формирование RSA-ключа для уполномоченного сотрудника**

Проверьте все данные и полномочия еще раз, затем согласитесь с условиями и нажмите "Сгенерировать сертификат".

[![image.png](_media/xNwRuSnvbL7X4FTS-image.png)](_media/xNwRuSnvbL7X4FTS-image.png)

**У вас появится сообщение Ключ доступа к ЕГАИС успешно записан на ключевой носитель.**

[![image.png](_media/q6pCYZA3JAU6hdpv-image.png)](_media/q6pCYZA3JAU6hdpv-image.png)

**Вы можете проверить сформированный сертификат RSA:**

[![image.png](_media/Rj69fo5CiDpPelxg-image.png)](_media/Rj69fo5CiDpPelxg-image.png)

**Шаг 4. Перезапуск модуля УТМ ЕГАИС**

**В панели задач нажмите на иконку транспортного модуля и выберите опцию "Перезапустить". После перезапуска информация о сформированном RSA-ключе доступа по МЧД обновится.**