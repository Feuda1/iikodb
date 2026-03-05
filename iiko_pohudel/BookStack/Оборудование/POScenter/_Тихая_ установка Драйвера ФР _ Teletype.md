# "Тихая" установка Драйвера ФР — Teletype

Source: https://teletype.in/@poscenter/sil

[Актуальная версия Драйвера ФР](https://disk.yandex.ru/d/YkNiR-o2Xi57Ig/04.%D0%9A%D0%9A%D0%A2/%D0%94%D1%80%D0%B0%D0%B9%D0%B2%D0%B5%D1%80_%D0%9A%D0%9A%D0%A2) поддерживает "тихую" установку

Ключи:

**/VERYSILENT**  
Тихая установка

**/VERYSILENT /SUPPRESSMSGBOXES** Тихая установка (не выводит окон даже с ошибками)

**/NOCLOSEAPPLICATIONS**  
Предотвращает закрытие запущенных приложений, использующих драйвер (в этом случае драйвер може не установиться).

**/LOG="Путь к логу.txt"** Указание пути, куда будет писаться лог вместо пути по умолчанию в Program Data

**/TASKS="desktopicon", "migrate"** desktopicon  
установкая ярлыков на рабочий стол  
migrate копировать настройки из прошлой версии Драйвера ККТ версии 5.17 и ниже

**/DIR="x:\\dirname"**

Вручную указать место для установки вместо пути по умолчанию в Program Files

**/storagetype=hklm**

Настройки Драйвера ФР хранятся в системном реестре ОС.Для сохранения ключей требуются права Администратора.

**/storagetype=hkcu**

(по умолчанию) Настройки Драйвера ФР хранятся в системном реестре раздельно для каждого пользователя. Наличие прав Администратора при запуске Драйвера ФР не требуется.

**/COMPONENTS= "main,webrmk,kktproxy,pppnetservice,samples,images,usbdrivers"**

![](https://img2.teletype.in/files/d4/8e/d48ea7b9-eb77-42e2-8011-4ad72ead72dc.png)

![](_media/pos_t9lx6.png)

[Скачать пример файла](https://optposcenter.ru/file-storage/file3130/)

При установке драйверов появляется запрос:

![](https://img3.teletype.in/files/a4/b1/a4b171b5-2b6c-40c6-a716-0331e3b530bf.png)

![](_media/pos_3mctom.png)

Если требуется избежать этого-пропустите установку. Они необходима только на Windows 7 для ККТ с прошивкой версии D.3, либо установите [сертификат](https://optposcenter.ru/file-storage/file3125/).