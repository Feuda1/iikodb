---
title: Томкэт не запускается (no IPv4 addresses found)
source: https://ru.iiko.help/articles/#!knowledgebase/109
publication: Knowledgebase
---

# Томкэт не запускается (no IPv4 addresses found)

Томкэт не запускается, в startup.log ошибка вида:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` INFO [Resto Executor] (resto.licensing.HardwareIdHelper) No IPv4 addresses found. Skipped. [2011-08-17 09:40:13,953] INFO [Resto Executor] (resto.licensing.HardwareIdHelper) No mac addresses found or not enough permissions [2011-08-17 09:40:13,968] INFO [Resto Executor] (resto.RestoRuntimeManager) Server state is START_FAILED [2011-08-17 09:40:13,984] WARN [Resto Executor] (resto.RestoRuntimeManager) Failed to start java.lang.IllegalArgumentException: No hardware id found at resto.utils.Exceptions.illegalArgument(Exceptions.java:32) at resto.licensing.LicenseService.loadLicenses(LicenseService.java:816) ``` |

1. Убедитесь, что у Вас включен сетевой адаптер и доступна локальная сеть. Служба Tomcat не может сгенерировать аппаратный ключ.
2. Из-за строгой политики безопасности Tomcat и приложения iiko необходимо запускать от имени Администратора (Run as Administrator).
3. В связи с особенностями работы механизма лицензирования нужно обеспечить наличие в системе доступного на момент старта сервера сетевого адаптера, у которого есть хотя бы один IPv4 адрес. Для стационарных серверов это правило выполняется. Проблемы могут быть с ноутбуками (где есть несколько сетевых интерфейсов, работающих по очереди) и различными решениями типа "все в одном", где вообще может не быть сети.

В этом случае нужно настроить виртуальный сетевой адаптер:

1. Временно задизэйблить в диспетчере устройств все реальные адаптеры (если есть)
2. Через диспетчер устройств добавить Microsoft Loopback Adapter. (см. статью БЗ [[MS Loopback adapter]])
3. Запустить сервер, получить HwId, запросить и установить лицензию
4. Включить реальные адаптеры

В версиях 4.5 и выше проблема скорее всего в нерабочих сервисах WMI

Если В логах есть записи вида :\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2019-02-22 16:17:48,923] DEBUG [Resto Executor] (resto.utils.SystemUtil) <><> getPropertyFromCmd args: wmic baseboard get serialnumber /format:"C:\Windows\system32\wbem\texttable.xsl" [2019-02-22 16:17:50,266] INFO [Resto Executor] (resto.licensing.hardware.HardwareIdHelper) <><> wmic.exe call failed: Command execution failed (exit code 44135): baseboard - Alias not found.  ДО записи No hardware id found ``` |

Сервисы WMI (Инструментарий Windows ) явно нерабочие

Нужно решить проблему с WMI как например описано в

<http://winitpro.ru/index.php/2014/08/12/ustranenie-nepoladok-v-wmi/>

Еще один вариант как мы решения у прямого клиента:

1. Остановить службу Windows Management Instrumentation (net stop winmgmt) Инструментарий управления Windows
2. Переименовать папку %windir%\System32\Wbem\Repository в %windir%\System32\Wbem\Repository\_bad
3. Запустить службу Windows Management Instrumentation (net stop winmgmt )
4. Настроить автозапуск и запуск службу Windows Management Instrumentation Driver Extensions
5. Настроилть автозапуск и запустили службу WMI Performance Adapter
6. Запустить из командной строки от имени администратора команду:

          rundll32 wbemupgd, RepairWMISetup
