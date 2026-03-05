---
title: Повреждения БД SQLite
source: https://ru.iiko.help/articles/#!knowledgebase/637
publication: Knowledgebase
---

# Повреждения БД SQLite

Повреждения БД SQLite
---------------------

### Про что эта статья?

При работе в iikoFront с не самым надежным оборудованием могут возникнуть ситуации, когда:

* в базу данных фронта были некорректно записаны данные или вовсе не успеть записаться;
* имеющаяся информация в результате резких выключений могла повредиться.

Как следствие при последующей перезагрузке база данных не может пройти валидацию и приложение не запускается. Выглядит это так:\
![](_media/637-2025-10-02.png)\
\
Примеры ошибок, которые поможет вылечить текущая статья:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-01 12:01:49,153] FATAL [BackgroundIndexing] [MainController:CurrentDomain_UnhandledException] - Unhandled exception code = Corrupt (11), message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed database disk image is malformed    at System.Data.SQLite.SQLite3.Step(SQLiteStatement stmt)    at System.Data.SQLite.SQLiteDataReader.NextResult()    at System.Data.SQLite.SQLiteDataReader..ctor(SQLiteCommand cmd, CommandBehavior behave)    at System.Data.SQLite.SQLiteCommand.ExecuteReader(CommandBehavior behavior)    at System.Data.SQLite.SQLiteCommand.ExecuteNonQuery(CommandBehavior behavior)    at LinqToDB.Data.DataConnection.ExecuteNonQuery(DbCommand command)    at LinqToDB.Data.DataConnection.ExecuteNonQuery()    at LinqToDB.Linq.QueryRunner.NonQueryQuery(Query query, IDataContext dataContext, Expression expr, Object[] parameters, Object[] preambles)    at LinqToDB.Linq.QueryRunner.<>c__DisplayClass32_0.<SetNonQueryQuery>b__0(IDataContext db, Expression expr, Object[] ps, Object[] preambles)    at LinqToDB.Linq.QueryRunner.Delete`1.Query(IDataContext dataContext, T obj, String tableName, String serverName, String databaseName, String schemaName, TableOptions tableOptions)    at Resto.CashServer.Services.SearchService.UpdateSearchIndex(CommonEntitiesSet entities) ... ``` |

\

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-01 14:19:12,148] FATAL [BackgroundIndexing] [MainController:CurrentDomain_UnhandledException] - Unhandled exception code = Corrupt (11), message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed database disk image is malformed    в System.Data.SQLite.SQLite3.Step(SQLiteStatement stmt)    в System.Data.SQLite.SQLiteDataReader.Step(SQLiteStatement statement)    в System.Data.SQLite.SQLiteDataReader.PrivateRead(Boolean ignoreSingleRow)    в LinqToDB.Linq.QueryRunner.<ExecuteQuery>d__12`1.MoveNext()    в System.Linq.Enumerable.ToDictionary[TSource,TKey,TElement](IEnumerable`1 source, Func`2 keySelector, Func`2 elementSelector, IEqualityComparer`1 comparer)    в Resto.CashServer.Services.SearchService.<>c__DisplayClass11_0.<.ctor>b__0() ... ``` |

### Какие БД есть у iikoFront

Сломаться могут 4 разные базы фронта:

| Название БД Фронта | Путь, где лежит | Что содержит |
| --- | --- | --- |
| entities.db | %Appdata%\iiko\CashServer\EntitiesStorage\Entities | Справочники (номенклатура, приказы, гости, оборудование, данные о других терминалах, склады и т.д.), текущие заказы со всеми атрибутами: предоплаты, статусы приготовления кухонных заказов; задолженности сотрудников; личные смены сотрудников |
| events.db | %Appdata%\iiko\CashServer\EntitiesStorage\Events\ServerEvents | События оплат и списания заказов, содержание заказов, изъятия, внесения, 045 отчет |
| transactions.db | %Appdata%\iiko\CashServer\EntitiesStorage\Events\Transactions | Проводки оплат, внесений и изъятий |
| search.db | %Appdata%\iiko\CashServer\EntitiesStorage\Search | Содержит виртуальные таблицы для полнотекстового поиска гостей и адресов |

Каждая из баз содержит разные по значимости данные. Например, search.db не хранит в себе уникальной информации, по сути это вспомогательная база, которая помогает удобнее осуществлять поиск и ее потеря незначительна, фронт при старте просто создаст новую.

С events.db и transactions.db другая ситуация, эти базы хранят в себе данные за текущий день и потеря их в середине дня повлияет на отчетность фронта: на их основе фронт подсчитывает суммы перед закрытием КС. Потеря этих баз при закрытой смене или сразу после открытия кассовой смены (когда ничего еще не успели сделать с заказами, внесениями и изъятиями) не повлечет за собой потерю информации. Скажем так, утрата этих баз в середине рабочего дня сломает отчеты фронта за текущую кассовую смену, но не парализует заведение. Корректные данные о продажах уходили и уходят на сервер, т.е. бухгалтер в конце дня в OLAP по продажам увидит корректные данные.

БД entities.db самая нагруженная из всех имеющихся. Мало того что она хранит в себе тяжелые справочники (гостей, картинки, улицы, приказы), так еще и данные о текущих и предстоящих заказах, куда вносили предоплаты, доставках. Здесь хранится информация об открытых личных сменах сотрудников, справочники о торговом предприятии (терминалы, склады, торг.предприятия), данные о поставщиках и так далее. Потеря этой базы повлечет за собой утрату всех данных о текущих заказах, содержащихся в них предоплатах, будут утеряны данные о личных сменах. Справочники (блюда, приказы, оборудование, улицы, гости, незакрытые банкеты) будут восстановлены при обмене с сервером. \
С банкетами есть особенность: ввиду того, что банкетный заказ состоит из двух частей, одна хранится в таблице reserves, а вторая во frontentities, сервер получает и синхронизирует только одну таблицу, reserves. При утрате БД entities.db таблица frontentities, которая не синхронизируется с сервером заказами, теряется безвозвратно. Именно поэтому так проблемно восстанавливать банкеты с предоплатами.

### Как узнать что сломалось

Для начала, нужно читать лог, причем и до ошибки, и саму ошибку целиком. В случае с поломкой баз, верификация фронтом логируется в cashserver.log. Вот пример FATAL при запуске фронта, где сломана только entities.db:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-09-23 10:19:52,558] FATAL [46] [DatabaseManager:VerifyAndRepairDatabase] - Verification completed, database entities.db is corrupted. Verification log: row 17 missing from index sqlite_autoindex_DeletedEntities_1 [2025-09-23 10:20:08,495] DEBUG [46] [DatabaseManager:BackupCorruptedDbFile] - Backup of the corrupted database: entities.db 2025-09-23 10.19.52.605 (corrupted).zip [2025-09-23 10:20:08,589] ERROR [46] [CashServer:StartUp] - Prepare entities storage raised exception code = Corrupt (11), message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed Database entities.db is corrupted! See details in log.    в Resto.CashServer.LinqToDB.DatabaseManager.VerifyAndRepairDatabase(String connectionString, ILog log)    в Resto.CashServer.Data.BaseDataStorage`1.CheckAndUpdateStorage(Boolean verifyDatabase, Boolean useSqlCeDatabase)    в Resto.CashServer.Data.BaseDataStorage`1.PrepareEnvironment(Boolean verifyDatabase)    в Resto.CashServer.Data.EntitiesStorage.PrepareDatabase(Boolean verifyDatabase)    в Resto.CashServer.EntitiesManager.PrepareEntitiesStorage(Boolean verifyDatabase)    в Resto.CashServer.CashServer.StartUp(CancellationToken cancellationToken) [2025-09-23 10:20:08,651]  INFO [50] [MessageBox:ShowMessageBox] - Title: Ошибка Message: database disk image is malformed Database entities.db is corrupted! See details in log. LeftButtonContent:  MiddleButtonContent: Закрыть RightButtonContent: ``` |

При анализе таких проблем стоит всегда искать самый первый FATAL из лога, т.к. обычно клиент приходит с заявкой когда уже попробовал перезагрузить iikoFront и это будет уже не первый запуск. В данном случае первичная ошибка выглядит так:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-09-23 10:19:07,133] FATAL [36] [MainController:UnhandledExceptionEventHandler] - Unhandled exception code = Corrupt (11), message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed database disk image is malformed  Server stack trace:     в System.Data.SQLite.SQLite3.Step(SQLiteStatement stmt)    в System.Data.SQLite.SQLiteDataReader.NextResult()    в System.Data.SQLite.SQLiteDataReader..ctor(SQLiteCommand cmd, CommandBehavior behave)    в System.Data.SQLite.SQLiteCommand.ExecuteReader(CommandBehavior behavior)    в System.Data.SQLite.SQLiteCommand.ExecuteNonQuery(CommandBehavior behavior)    в LinqToDB.Data.DataConnection.ExecuteNonQuery(DbCommand command)    в LinqToDB.Data.DataConnection.ExecuteNonQuery()    в LinqToDB.Linq.QueryRunner.NonQueryQuery(Query query, IDataContext dataContext, Expression expr, Object[] parameters, Object[] preambles)    в LinqToDB.Linq.QueryRunner.<>c__DisplayClass32_0.<SetNonQueryQuery>b__0(IDataContext db, Expression expr, Object[] ps, Object[] preambles)    в LinqToDB.Linq.ExpressionQuery`1.System.Linq.IQueryProvider.Execute[TResult](Expression expression)    в Resto.CashServer.Data.EntitiesStorage.DeleteOldDeletedEntities()    в Resto.CashServer.Data.CafeSession.CreateAndOpenCafeSession(ICashRegister cashRegister, IUser responsibleManager, IUser cashier, ILockedObjectsToken lockedObjectsToken, Action`1 registerAction)    в Resto.CashServer.Services.CafeSessionService.OpenCafeSession(ICashRegister cashRegister, IUser openedUser, IUser authUser, ILockedObjectsToken lockedObjectsToken) ... ``` |

В первичной ошибке говорится о том, что БД (названия увы тут нет) была повреждена, дано исключение:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed ``` |

По нему можно искать решение.

При повторном запуске фронта видно, что была запущена валидация баз, фронт начал проверку и выяснил, что оказывается сломалась entities.db и явно сообщил об этом в UI. В логе же мы видим даже причину что именно не понравилось фронту при верификации в разделе verification log: \

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` Verification log: row 17 missing from index sqlite_autoindex_DeletedEntities_1 ``` |

Это важная информация, т.к. в зависимости от нее становится понятно что именно сломалось: важные клиентские данные, которые хранятся в таблице frontentities, или те, что можно восстановить (справочники). В текущем варианте вовсе третий вид таблицы - это данные, которые фронт уже сам определил под удаление в таблице DeletedEntities.

Этот лог может выглядеть иначе, например так:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-01 14:33:20,461] FATAL [27] [DatabaseManager:VerifyAndRepairDatabase] - Verification completed, database entities.db is corrupted. Verification log: *** in database main *** Tree 42881 page 42881: btreeInitPage() returns error code 11 Tree 42878 page 42878: btreeInitPage() returns error code 11 Tree 42877 page 42877: btreeInitPage() returns error code 11 Tree 42875 page 42875: btreeInitPage() returns error code 11 Tree 42879 page 42879: btreeInitPage() returns error code 11 ``` |

Такой код ошибки говорит о безвозвратной утрате данных из базы (таблицу, какие данные потерялись, увы не логгируют, но при проверке мы потом это выясним).

Поведение фронта при поломанной search.db выглядит так, что фронт падает казалось бы в случайный момент, например сразу после проверки банкетов и резервов или при проверке открытых заказов. Как аналазировать это в логе? Для начала смотрим что фронт уже проверил, это будут строки вида:

Для entities.db успешная проверка:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-02 13:49:23,070] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Path to db: C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.db [2025-10-02 13:49:23,070] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Connection string: Data Source=C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.db; Version=3; Busy_Timeout=5000; Journal Mode=WAL; [2025-10-02 13:49:23,070] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Check and open db.. [2025-10-02 13:49:23,633]  INFO [29] [EntitiesDataContext:IsDbUpToDate] - Server entities revision: 5286390, customers revision: -1, streets revision: -1, server instance id: 85cd474b-51bc-af5f-0199-8808e6200001 [2025-10-02 13:49:24,117] DEBUG [29] [VersionedDbDataContextBase:LogDatabaseInformation] - Information about database file: C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.db DBVersion: 'c04b9aae-2f2f-4efd-ff93-99c4523b5f6e' File size: 1524891648 bytes Creation time: 2025-10-02 13:43:56 Last access time: 2025-10-02 13:49:23 Last write time: 2025-10-02 13:43:26  [2025-10-02 13:49:24,117] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Database file 'C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Entities\entities.db' succesfully  locked [2025-10-02 13:49:24,117] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Db opened ``` |

Для events и transactions успешная проверка:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Path to db: C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\ServerEvents\events.db [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Connection string: Data Source=C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\ServerEvents\events.db; Version=3; Busy_Timeout=5000; Journal Mode=WAL; [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Check and open db.. [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Database file 'C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\ServerEvents\events.db' succesfully  locked [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Db opened [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Path to db: C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\Transactions\transactions.db [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Connection string: Data Source=C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\Transactions\transactions.db; Version=3; Busy_Timeout=5000; Journal Mode=WAL; [2025-10-02 13:49:28,039] DEBUG [29] [BaseDataStorage`1:CheckAndUpdateStorage] - Check and open db.. [2025-10-02 13:49:28,070] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Database file 'C:\Users\A\AppData\Roaming\iiko\CashServer\EntitiesStorage\Events\Transactions\transactions.db' succesfully  locked [2025-10-02 13:49:28,070] DEBUG [29] [BaseDataStorage`1:PrepareEnvironment] - Db opened ``` |

А дальше есть такой процесс как BackgroundIndexing, это как раз работа фронта с search.db. И в логе именно FATAL содержит в себе ошибку при его работе:

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-02 13:49:29,195] FATAL [BackgroundIndexing] [MainController:CurrentDomain_UnhandledException] - Unhandled exception code = Corrupt (11), message = System.Data.SQLite.SQLiteException (0x87AF054E): database disk image is malformed database disk image is malformed    в System.Data.SQLite.SQLite3.Step(SQLiteStatement stmt)    в System.Data.SQLite.SQLiteDataReader.Step(SQLiteStatement statement)    в System.Data.SQLite.SQLiteDataReader.PrivateRead(Boolean ignoreSingleRow)    в LinqToDB.Linq.QueryRunner.<ExecuteQuery>d__12`1.MoveNext()    в System.Linq.Enumerable.ToDictionary[TSource,TKey,TElement](IEnumerable`1 source, Func`2 keySelector, Func`2 elementSelector, IEqualityComparer`1 comparer)    в Resto.CashServer.Services.SearchService.<>c__DisplayClass11_0.<.ctor>b__0()    в System.Reactive.Concurrency.Scheduler.Invoke(IScheduler scheduler, Action action) в d:\a\1\s\Rx.NET\Source\src\System.Reactive\Concurrency\Scheduler.Simple.cs:строка 253    в System.Reactive.Concurrency.EventLoopScheduler.Run() в d:\a\1\s\Rx.NET\Source\src\System.Reactive\Concurrency\EventLoopScheduler.cs:строка 354    в System.Threading.ExecutionContext.RunInternal(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)    в System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)    в System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state)    в System.Threading.ThreadHelper.ThreadStart() [2025-10-02 13:49:29,195] ERROR [32] [MainController:UnhandledException] - Previous steps 02.10.25 13:49:22.961,  >-> LoadingScreenState ``` |

Если вчитаться в ошибку, там даже есть явное упоминание системы поиска фронта: \

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ```  в Resto.CashServer.Services.SearchService.<>c__DisplayClass11_0.<.ctor>b__0() ``` |

### Как починить entities.db

Примечание: нижеописанные способы реализованы в утилите ordercheck, [ссылка на скачивание](https://clearbat.iiko.online/ru/orderCheck).

#### Recover

В случае поломки entities.db необходимо проверить базу через режим восстановления, recover. Описание как сделать это вручную:

1. [Отсюда](https://www.sqlite.org/download.html) скачать из раздела **Precompiled Binaries for Windows** софт sqlite-tools-win-x64 актуальной версии.

2. Далее распаковать его и положить рядом со сломанной БД фронта.

3. Сделать резервную копию БД фронта.

4. Далее открыть cmd под администратором

5. С помощью команды cd переместиться по пути, где лежит проблемная база и софт sqlite tools

6. Запустить полную проверку\

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` sqlite3 entities.db ".intck" ``` |

7. Попытаться восстановить неповреждённые данные с помощью команды:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` sqlite3 entities.db ".recover" | sqlite3 entities_recovered.db ``` |

Попробовать запустить фронт с исправленной БД.

Если не помогло и в логе всё еще пишутся ошибки с entities.db (ВАЖНО! ЧИНИТЬ ПО ВТОРОМУ КРУГУ entities.db КОГДА У ВАС СЛОМАНО НЕСКОЛЬКО БАЗ И ПРОБЛЕМА В ДРУГОЙ НЕТ СМЫСЛА, ЧИТАЙТЕ ЛОГИ!), то используйте вариант 2, через dump. В утилите ordercheck эта функция тоже есть.

#### Dump

Инструкция как делать вручную:

1. Выполнить пункты с 1 по 5 включительно из предыдущей инструкции recovery.

2. Выполнить

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` sqlite3 entities.db .dump>>dump.sql ``` |

Примечание: все пробелы в синтаксисе важны!

3. Открыть файл dump.sql в текстовом редакторе (например Notepad++). Если дамп сделан корректно, то в конце файла будет стоять команда:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` ROLLBACK; ``` |

Необходимо удалить эту последнюю строку в файле и вместо неё написать:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` COMMIT; ``` |

4. Создать новую, чистую базу из файла dump.sql (строгое соответствие установленным пробелам):

|  |
| --- |
| [Copy Code](javascript:void(0))  Код |
| ``` sqlite3 entitiesRecovered.db <dump.sql ``` |

5. Переименовать базу entitiesRecovered.db в entities.db, старую сломанную entities.db убрать из папки EntitiesStrorage.

6. Проверить запускается ли фронт.

Далее нужно будет анализировать что именно потерялось в ходе восстановления: справочники или заказы. В зависимости от проблемной таблицы будет описан план восстановления данных. Потенциально может возникнуть такая ситуация, что вы найдете в логе после восстановления подобную ошибку:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Verilog |
| ``` [2025-10-01 15:50:33,086] FATAL [BackgroundIndexing] [MainController:CurrentDomain_UnhandledException] - Unhandled exception System.Collections.Generic.KeyNotFoundException: Данный ключ отсутствует в словаре.    в System.ThrowHelper.ThrowKeyNotFoundException()    в System.Collections.Generic.Dictionary`2.get_Item(TKey key)    в Resto.CashServer.Services.SearchService.CreateAddressSearch(IReadOnlyList`1 addresses, IDictionary`2 streets)    в Resto.CashServer.Services.SearchService.CreateCustomerSearch(ICustomerEntity customer, IDictionary`2 streets)    в System.Linq.Enumerable.WhereSelectListIterator`2.MoveNext()    в System.Linq.Buffer`1..ctor(IEnumerable`1 source)    в System.Linq.Enumerable.ToArray[TSource](IEnumerable`1 source)    в Resto.CashServer.Services.SearchService.UpdateSearchIndex(CommonEntitiesSet entities)    в Resto.CashServer.Services.SearchService.InitialUpdateSearchIndex()    в Resto.CashServer.Services.SearchService.<>c__DisplayClass11_0.<.ctor>b__0()    в System.Reactive.Concurrency.Scheduler.Invoke(IScheduler scheduler, Action action) в d:\a\1\s\Rx.NET\Source\src\System.Reactive\Concurrency\Scheduler.Simple.cs:строка 253    в System.Reactive.Concurrency.EventLoopScheduler.Run() в d:\a\1\s\Rx.NET\Source\src\System.Reactive\Concurrency\EventLoopScheduler.cs:строка 354    в System.Threading.ExecutionContext.RunInternal(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)    в System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)    в System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state)    в System.Threading.ThreadHelper.ThreadStart() [2025-10-01 15:50:33,086] ERROR [32] [MainController:UnhandledException] - Previous steps 01.10.25 15:49:35.164,  >-> LoadingScreenState ``` |

Составьте задачу на L3 для получения консультации. Ввиду того, что проблемы с базами только начали проявлять себя при формате с SQLite, у нас еще недостаточно примеров задач, чтобы разработать универсальное решение на любой случай, а с вашей помощью мы сможем это сделать.

### Что собирать в задачу pyrus

В задачу нужно добавить:

1. Описание какой фронт не запустился:
   1. ГК / оф.станция
   2. название группы,
   3. есть ли другие фронты в группе?
2. Копия кэшсервера (всё содержимое папки %Appdata%\iiko\CashServer) без папки logs. В EntitiesStorage оставьте только ту базу, которая сломалась изначально, куча клонов и копий не нужны и очень утяжеляют архив! \
   Не забывайте, что если архив тяжелый (300+ Мб), то запросите ftp у L3, чтобы загрузить его туда, это будет быстрее.
3. Логи за последние 2 суток
   1. с фронта,
   2. журнал событий windows приложение и система в формате .evtx,
   3. msinfo файлом.
4. БД entities.db другого фронта из группы, если он есть.
5. Описать что сделано со стороны L2:

1. проводилось ли восстановление согласно текущей БЗ,
2. какими способами,
3. логи после выполнения восстановлений с точным временем запуска?

### Починка seach.db, events.db, transactions.db

В случае поломки search.db просто удалите ее. Фронт ее создаст без потерь.

В случае поломки events.db или transactions.db стоит попробовать их восстановить аналогично entities.db. Если не получилось и потеря данных не критична (не было закрытия заказов/изъятий/внесений), то эти таблицы можно удалить, фронт так же пересоздаст их при старте. \
Важно понимать, что возможны расхождения при закрытии кс, особенно при включенной фискализации до оплаты!\
Если там были данные, то при сломанных базах в версиях 9.2+ будет некорректное изъятие при закрытии КС. Так как сейчас идет подсчет наличных по events.db и transactons.db фронта.
