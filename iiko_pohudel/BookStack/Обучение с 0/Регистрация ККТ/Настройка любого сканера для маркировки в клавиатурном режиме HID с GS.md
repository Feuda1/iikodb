В коде маркировки есть неотображаемый, но важный символ GS. Он почти всегда передается в COM портовом режиме сканера, но iiko нестабильно работает с сканерами в COM режиме - пропадает связь, перестает сканировать. Возможным решением будет настройка сканера для считывания &lt;GS&gt; символов в HID режиме. Иногда это называется включение **Alt mode** или **Alt Num mode**.

***Метод настройки в iiko практически любого сканера для маркировки основан на статье для СЦ iiko по замене символов в штрихкоде iiko***

***Работает только на iiko 8.4 и выше !!!***

1. Находим инструкцию к вашему сканеру и сбрасываем его к заводским настройкам или просто переводим его в клавиатурный HID режим
2. Переводим язык системы на английский и проверяем что он сканирует в блокнот код маркировки если сканирует идём дальше
3. Заходим на сайт <u>[https://keyboard-tester.com/](https://keyboard-tester.com/)</u> и сканируем код маркировки
4. Коды маркировки имеют определенную структуру и в них есть цифра 93, перед которой должен передаваться символ GS, но не все сканеры его могут передать в HID режиме.

[![image.png](_media/bIdPwtnHRSpkaSL0-image.png)](_media/bIdPwtnHRSpkaSL0-image.png)

 5. На примере выше видно что в блокноте идёт 993, а на сайте между 9 и 93 сканер передает нажатие F8 - запоминаем его. Могут быть и другие разные символы или сочетания символов.

 6. На экране ввода пин-кода iiko нажимаем на логотип iiko.

[![image.png](_media/aWQd34ErMBBUx3BJ-image.png)](_media/aWQd34ErMBBUx3BJ-image.png)

 7. Сканируем марку - Сканер должен появиться в списке. Если не появился, значит он уже в списке сканеров или как клавиатура.

[![image.png](_media/tyO5eFwbWQkxOS2g-image.png)](_media/tyO5eFwbWQkxOS2g-image.png)

8\. Нажимаем на наш сканер. Если Тип стоит Клавиатура - меняем на Сканер штрихкода. Регистр - Без изменений. Сохраняем.

9\. Закрываем iiko Front. Открываем Мой компьютер в адресе папки пишем - %appdata% нажимаем Enter.

[![image.png](_media/V8J43TbuC7VxONnW-image.png)](_media/V8J43TbuC7VxONnW-image.png)

 10. Заходим в iiko - CashServer Делаем копию исходного файла readerDevicesConfig.xml на всякий случай и нажимаем на readerDevicesConfig.xml правой кнопкой - Изменить (или открыть с помощью блокнота).

 11. Находим наш Сканер штрихкода HID среди устройств.

[![image.png](_media/vCW64XzXoeTvJk6y-image.png)](_media/vCW64XzXoeTvJk6y-image.png)

12\. IsAutoSettings должен стоять false - если стоит true меняем на false.

13\. Если есть строчки ReplaceChars - убираем их (но по умолчанию не должно быть)

14\. После строчки &lt;Mask /&gt; добавляем строки, где вместо F8 ставим те символы, которые передает именно ваш сканер, которые мы увидели выше.

<span id="bkmrk-%3Creplacechars%3E%3Citem%3E-1" lang="en-US"><span id="bkmrk-%3Creplacechars%3E%3Citem%3E-2">***&lt;ReplaceChars&gt;  
&lt;Item&gt;  
&lt;OldValue&gt;\[F8\]&lt;/OldValue&gt;  
&lt;NewValue&gt;&amp;#29;&lt;/NewValue&gt;  
&lt;/Item&gt;  
&lt;/ReplaceChars&gt;***</span></span>

*&lt;*<span lang="en-US">*OldValue*</span>*&gt;\[*<span lang="en-US">*F*</span>*8\]&lt;/*<span lang="en-US">*OldValue*</span>*&gt; - **сюда вставляем неверный символ, который отображается**  
&lt;*<span lang="en-US">*NewValue*</span>*&gt;&amp;#29;&lt;/*<span lang="en-US">*NewValue*</span>*&gt; **НЕ МЕНЯЕМ – это 29 символ таблицы ASCII которым кодируется символ*** <span lang="en-US">***GS***</span>

<a name="_GoBack"></a>**Смысл этих строк в том, чтобы iiko меняла символ (в примере это F8) на символ GS.**

 15. Должно получиться примерно так:

[![image.png](_media/AuDD0AcpKVSx2ed2-image.png)](_media/AuDD0AcpKVSx2ed2-image.png)

<p class="callout success"> 16. Сохраняем файл, запускаем iiko и проверяем.</p>

<details id="bkmrk-%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D1%81%D0%BA"><summary>Примеры настройки сканера</summary>

##### ***Примеры замен в контексте от ситуации:***

- **Передается символ GS если он отображается в обычном блокноте**
- **&lt;OldValue&gt;{GS}&lt;/OldValue&gt;**
- **Передается Пробел**
- **&lt;OldValue&gt; &lt;/OldValue&gt;**
- **Передается**<span lang="en-US"> **TAB**</span>
- <span lang="en-US">**&lt;OldValue&gt;\[TAB\]&lt;/OldValue&gt;**</span>
- **Передается**<span lang="en-US"> **Ctrl+\]**</span>
- <span lang="en-US">**&lt;OldValue&gt;\[Control+\\\]\]&lt;/OldValue&gt;**</span>
- **Передается**<span lang="en-US"> </span>**Нажатие**<span lang="en-US"> </span>**клавиши**<span lang="en-US"> **Ctrl+F1**</span>
- <span lang="en-US">**&lt;OldValue&gt;\[Control+F1\]&lt;/OldValue&gt;**</span>

#### **Если сканер не передает ничего перед 93**

**Не все сканеры передают что-то перед 93. Некоторые нужно донастроить, стоит обратиться к инструкции сканера. Вот несколько примеров для моделей.**

**Пример настройки Paytor DS-2008 <u>[Инструкция сканера](https://paytor.ru/upload/iblock/857/oit24ytev5g3lfbog97xtvjjwj4gf4am.pdf)</u>**

[![image.png](_media/cNJttiwC4yldG7MA-image.png)](_media/cNJttiwC4yldG7MA-image.png)

[![image.png](_media/IHxeR9dm4mieK6nL-image.png)](_media/IHxeR9dm4mieK6nL-image.png)

[![image.png](_media/2d5sBAKMiNhRZaij-image.png)](_media/2d5sBAKMiNhRZaij-image.png)

 **Пример настройки Mindeo 6600HD <u>[Инструкция сканера](https://dzen.ru/away?to=https%3A%2F%2Fdisk.yandex.ru%2Fi%2FmGJcwmWojvmmJw)</u>**

[![image.png](_media/ayCMfoqwARZj62oe-image.png)](_media/ayCMfoqwARZj62oe-image.png)

**Пример настройки ATOL SB2108 <span lang="en-US">Plus</span> (<span lang="en-US">rev</span>.1) <u>[Инструкция сканера](https://dzen.ru/away?to=https%3A%2F%2Fdisk.yandex.ru%2Fd%2FwITfBN1XLsouwA)</u>**

**Данная инструкция подходит для первой ревизии сканера, будьте внимательны!**

**Сканер второй ревизии настраивается иначе.**

**Инструкции: [https://disk.yandex.ru/d/wITfBN1XLsouwA](https://disk.yandex.ru/d/wITfBN1XLsouwA)**

**1. Сброс сканера.**

**Необходимо сбросить сканер до заводских настроек.**

[![image.png](_media/pAwSnzFhOrCskS6l-image.png)](_media/pAwSnzFhOrCskS6l-image.png)

 **2. Устанавливаем разделитель группы пробел.**

[![image.png](_media/YodMOvzTCrx12P0Q-image.png)](_media/YodMOvzTCrx12P0Q-image.png)

[![image.png](_media/LMsQsl7YUGnTIiBp-image.png)](_media/LMsQsl7YUGnTIiBp-image.png)

 **Пример настройки Newland HR2081 Panga <u>[Инструкция](https://dzen.ru/away?to=https%3A%2F%2Fwww.datecs-polska.pl%2Ffiles%2FOferta%2FCzytniki%2FNewland%2FInstrukcje%2FNewland_HR20-RF_instrukcja_V1_0_2_EN.pdf)</u>**

[![image.png](_media/epAnd0cRLE0PeScG-image.png)](_media/epAnd0cRLE0PeScG-image.png)

**Mertech 2200, 2210, 2310, 610 и другие Mertech и Mercury по умолчанию передают F8. + <u>[настроечные коды для проводных мертех с включением GS](https://dzen.ru/away?to=https%3A%2F%2Fdrive.google.com%2Ffile%2Fd%2F1dY_PUfEnag4w8Aol8sR4GBiXbckJKC-F%2Fview%3Fusp%3Dsharing)</u>**

**Mertech Sunmi NS021 - Может передавать GS**

[![image.png](_media/5FXtrr3PWVjpWIES-image.png)](_media/5FXtrr3PWVjpWIES-image.png)

**Настройка считывания скрытых GS символов для маркировки в HID Honeywell 1450g**

**Проверку считывания рекомендую проводить не в простом блокноте, а в Notepad++. Как только мы его скачали и открыли, заходим в Вид - Отображения символов - Отображать все символы. Так мы сможем увидеть передает ли наш сканер &lt;GS&gt; или нет.**

[![image.png](_media/gMX7sRR8nrs6gBWo-image.png)](_media/gMX7sRR8nrs6gBWo-image.png)

**1 - GS передается. 2 - его нет.**

**Сканируем марку воды или молока - у них точно символ &lt;GS&gt; должен быть!!!**

**Проверяем что у нас сканер Honeywell 1450g прошиваем (<u>[CP000116BBA.moc, инструкция и прошивка есть тут](https://dzen.ru/away?to=https%3A%2F%2Fwww.ss-20.ru%2Findex.php%3Faction%3Ddownloads%3Bsa%3Ddownfile%26id%3D2528)</u>) CP000116BBA.moc или <u>[CP000109BAA](https://dzen.ru/away?to=https%3A%2F%2Fatol-kassa.ru%2Fhoneywell-voyager-1450g%2F)</u> через <u>[Honeywell EZConfig Scanning](https://dzen.ru/away?to=https%3A%2F%2Fatol-kassa.ru%2Fhoneywell-ezconfig-scanning%2F)</u> 4.5.53 или более новую.**

***Дальше настраиваем:***

[![image.png](_media/kYZqGmRkI52t7aEj-image.png)](_media/kYZqGmRkI52t7aEj-image.png)

 [![image.png](_media/VWpue8KbLVnFvkSF-image.png)](_media/VWpue8KbLVnFvkSF-image.png)

[![image.png](_media/XIFlxlSySnt7So4A-image.png)](_media/XIFlxlSySnt7So4A-image.png)

**Это как раз тот ШК который включает GS (Alt mode).**

**После чего проверяем корректность в Notepad++ и в вашем ПО и Честном знаке.**

</details>