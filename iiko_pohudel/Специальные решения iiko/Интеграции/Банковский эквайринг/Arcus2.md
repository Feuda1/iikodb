---
title: Arcus2
source: https://ru.iiko.help/articles/special-iiko/arcus2
publication: Специальные решения iiko
---

# Arcus2

Разработчик плагина: iiko

Интеграция работает с версии iiko 4.3.

### Исходные данные

Перед настройкой интеграции на кассе должен быть установлен и настроен банковский терминал. В процессе настройки необходимо присутствие сотрудника банка, который настраивал терминалы.
Обязательно сообщите сотруднику банка, что все диалоговые окна должны отображаться на банковском терминале.
 
\

### Настройка

Чтобы настроить интеграцию по протоколу Arcus2:

1. Обычно сотрудники банка переписывают папку с драйвером на C диск (С:/Arcus2);
   Поскольку сотрудники банка люди простые то сам драйвер они не устанавливают а переписывают, поэтому запускаем командную строку и регистрируем COM компонент.
   В командной строке пишем regsvr32 c:/Arcus2/dll/ArcCom.dll и нажимаем Enter.
   Должно появиться сообщение - DllRegisterServer in C:\Arcus2\dll\ArcCom.dll succeeded. Нажимаем кнопку **OK**.
2. Проверьте наличие лицензии iikoCheckOut. Найдите в папке плагинов iikoFront (архивы во вложениях статьи) файл самого плагина Resto.Front.Api.ArcusPlugin.dll и конфигурационный файл плагина Resto.Front.Api.ArcusPlugin.dll.config. Ниже приведен **пример** **заполнения** конфигурационного файла.
3. Совместно с представителем банка откройте Resto.Front.Api.ArcusPlugin.dll.config для редактирования и проставьте коды операций, какими они должны быть у этого банка. Настройка команд драйвера находится в файле c:\Arcus2\INI\OPS.INI. Команды у нас и у них должны совпадать. Комментарии что за что отвечает смотрите ниже:
   \
   \

   |  |
   | --- |
   | [Copy Code](javascript:void(0))  XML |
   | ``` <?xml version="1.0"?> <configuration>   <configSections>     <sectionGroup name="applicationSettings"     type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">   <section name="Resto.Front.Api.ArcusPlugin.Properties.Settings"   type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"   requirePermission="false" />     </sectionGroup>   </configSections>   <applicationSettings>     <Resto.Front.Api.ArcusPlugin.Properties.Settings>       <-- Путь к файлу со слипом относительно ArcusFolder  -->         <setting name="SlipPath" serializeAs="String">           <value>cheq.out</value>         </setting>         <-- Код команды сверки уточните у сотрудника банка -->           <setting name="VerificationCode" serializeAs="String">             <value>12</value>           </setting>           <-- Это код валюты по умолчанию установлены рубли, не меняем-->             <setting name="CurrencyCode" serializeAs="String">               <value>643</value>             </setting>             <-- Папка где лежит драйвер для Arcus -->               <setting name="ArcusFolder" serializeAs="String">                 <value>C://Arcus2//</value>               </setting>               <-- Код команды вызова меню кассира, уточните у сотрудника банка какой он должен быть -->                 <setting name="ShowMenuCode" serializeAs="String">                   <value>98</value>                 </setting>                 <--Код команды вызова меню администратора, уточните у сотрудника банка какой он должен быть -->                   <setting name="ShowAdminMenuCode" serializeAs="String">                     <value>99</value>                   </setting>                   <--Код команды вызова меню старшего кассира, уточните у сотрудника банка какой он должен быть -->                     <setting name="ShowStCaherMenuCode" serializeAs="String">                       <value>97</value>                     </setting>                     <--Код команды вызова печати последнего слипа, уточните у сотрудника банка какой он должен быть, не у всех банков это есть,                      если у банка такой команды нет установите код вызова меню администратора -->                       <setting name="PrintLastSlip" serializeAs="String">                         <value>95</value>                       </setting>                       <-- Количество слипов -->                         <setting name="ChequeCount" serializeAs="String">                           <value>1</value>                         </setting>                         <-- Путь к файлу с информацией о проведенной оплате относительно ArcusFolder  -->                           <setting name="OutData" serializeAs="String">                             <value>output.dat</value>                           </setting>                         </Resto.Front.Api.ArcusPlugin.Properties.Settings>                       </applicationSettings>                       <startup><supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0"/></startup>                     </configuration> ``` |

   \
4. Запустите iikoFront. Если все хорошо, то появится файл логов CachServer/log/plugin-Resto.Front.Api.ArcusPlugin.log.
5. Запустите iikoOffice.
6. Добавьте новый тип оплаты.
![](_media/typePay.PNG)7. Не забудьте установить на кассе принтер квитанций, на котором будут печататься слип-чеки оплаты.

### Проверка

Чтобы проверить, правильно ли настроена интеграция:

1. В iikoFront должен появиться созданный тип оплаты, а под кнопкой "Плагины" должны появиться кнопки:
   * Arcus:Меню администратора;
   * Arcus:Меню кассира;
   * Arcus:Меню старшего кассира;
   * Arcus:Печать последнего чека;
   * Arcus:Печать сверки.
2. Проверьте весь функционал в присутствии сотрудника банка.
3. Включите логирования самого Arcus2. Для этого в файле C:\Arcus2\INI\cashreg.ini раскомментируйте строки:
   * USEAPPLOG;
   * USEPPADTRACE.

