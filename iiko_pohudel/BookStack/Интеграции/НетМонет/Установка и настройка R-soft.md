#### R-Soft необходимо установить на главный терминал, где находится фискальный регистратор, куда и была произведена распаковка плагина.

#### Для установки выполните следующие действия:

- **Скачайте** [**setup.exe**](https://storage.yandexcloud.net/rkeeper-bucket/Installer/x86/setup.exe)
- **Скачайте** [**Setup-x86.msi**](https://storage.yandexcloud.net/rkeeper-bucket/Installer/x86/Setup-x86.msi)

#### **Важно! Оба файла должны быть в одной папке.** 

#### setup.exe **запустить от имени администратора,** при запуске  он проверит наличие библиотеки [windowsdesktop-runtime-6.0.12-win-x86.exe](https://download.visualstudio.microsoft.com/download/pr/b11d3075-2191-4fe9-be05-e880f58d4577/3199263ba5d86952f5521f5e665e63bb/windowsdesktop-runtime-6.0.12-win-x86.exe) если она отсутствует, установщик скачает и установит ее в тихом режиме, после запустит Setup-x86.msi и предложит его установить. Проходим стандартные шаги установки нажимаем Далее, см рисунок 6.

### Настройка

#### **После установки Setup-x86.msi, на рабочем столе появится ярлык Launcher Installer, запустите его см рисунок** 

#### [![image.png](_media/bPn3I4ibRaMPzDzM-image.png)](_media/bPn3I4ibRaMPzDzM-image.png)

#### **После запуска Launcher, выполните шаги описанные ниже см рисунок 8.**

#### **Система управления:**

- **iiko: система автоматизации ресторана**
- **Установить: установка служб NM SOFT и NM UPDATE**
- **Управление службами: переход к настройкам R-Soft**

#### [![image.png](_media/LjkEkq0Xcgr8G0QA-image.png)](_media/LjkEkq0Xcgr8G0QA-image.png)

#### Заполняем поля и сохраняем настройки.

#### **MRC:**

- Токен: уточняйте у ИТ-специалиста нетмонет

#### **iiko:**

- Endpoint: [http://127.0.0.1:8042](http://127.0.0.1:8042/)
- Pin:12344321 (всегда указываем данный пароль)

####  

#### Перезапускаем **iikoFront** и проверяем подключение см рисунок 9.

#### **Важно! Не забываем про сохранение настроек перед проверкой**

#### [![image.png](_media/YQ8jdoS2fnbPoDUb-image.png)](_media/YQ8jdoS2fnbPoDUb-image.png)

#### Далее необходима перейти на вкладку управления и запустить службу NM SOFT, см рисунок

<p class="callout warning">**Важно! После любых изменений настроек необходимо нажать кнопку “Сохранить” и перезапустить службы NM UPDATER и NM SOFT**</p>

[![image.png](_media/FUzkGWsOYhZQLd5F-image.png)](_media/FUzkGWsOYhZQLd5F-image.png)