---
title: Как составить шаблоны чеков и отчетов Razor
source: https://ru.iiko.help/articles/iikooffice-9-x/topic-6
publication: iikoOffice 9.x
---

# Как составить шаблоны чеков и отчетов Razor

Что такое Razor
---------------

Razor — это синтаксис разметки, основанный на технологии ASP.NET. В iiko Razor встраивается в код xml, который отправляется на принтеры.

Схема печати Razor-шаблонов: Data **→** Razor template → View XML (наша разметка для печати) → Печать.

\

Модели и шаблоны чеков
----------------------

У каждого чека своя модель данных. Модели данных поставляются вместе с дистрибутивом iiko. Все модели и шаблоны чеков хранятся в папке \Resources\Cheques\RazorTemplates.

Что есть в папке:

* TemplateModels.xml — в файле хранятся модели чеков. Модели чеков включают в себя классы iikoFront и серверные классы. Здесь описаны только классы iikoFront.
* RmsEntityWrappers.xml—в файле описаны серверные классы.
* файлы \*.cshtml— шаблоны чеков, которые можно использовать.

Разберем, как настроить шаблон чека на примере чека для окончания приготовления.

В файле TemplateModels.xml есть модель CookingCompleteCheque:

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <Model Name="CookingCompleteCheque" Comment="Чек об окончании приготовления блюда" TemplateRootModel="true" CommentEn="Cooking complete ticket">     <Include PropertiesGroupId="CommonChequeProperties" />     <Property Name="CookingPlace" Type="RestaurantSection" Nullness="NotNull" Comment="Место приготовления, для которого печатается чек" CommentEn="Production place ticket" />     <Property Name="Order" Type="KitchenOrder" Nullness="NotNull" Comment="Заказ" CommentEn="Order" />     <Property Name="Item" Type="KitchenOrderItem" Nullness="NotNull" Comment="Элемент заказа, для которого печатается чек" CommentEn="Order item ticket" />     <Property Name="CompoundItemSecondaryComponent" Type="KitchenOrderProductItem" Nullness="CanBeNull"               Comment="Правая половинка разделенной пиццы, для которой печатается чек" CommentEn="Right half of divided pizza for which ticket is printed" /> </Model> ``` |

В теге <Model> есть атрибут TemplateRootModel = "true". Он показывает, что в элементе <Model> описывается модель чека.

В шаблоне чека CookingCompleteCheque.cshtml укажем, какую модель используем:

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` @inherits TemplateBase<ICookingCompleteCheque> ``` |

В шаблон можно подключить поля и группы полей чека. В примере ниже подключена группа полей CommonChequeProperties. Описания полей и групп можно найти в TemplateModels.xml.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <Include PropertiesGroupId="CommonChequeProperties" /> ``` |

Свойства Order и Item являются объектами iikoFront классов KitchenOrder и KitchenOrderItem, которые описаны в TemplateModels.xml.

Свойство CookingPlace является объектом класса RestaurantSection. Этот тип серверный, поэтому его описание можно найти в файле RmsEntityWrappers.xml.

|  |
| --- |
| [Copy Code](javascript:void(0))  XML |
| ``` <Model Name="RestaurantSection" Comment="Отделение">     <Property Name="Name" Type="string" Nullness="NotNull" Comment="Название отделения" />     <Property Name="PrintProductItemCommentInCheque" Type="bool" Comment="Нужно ли печатать комментарий к элементу заказа (блюду) в чеке" />     <Property Name="PrintBarcodeInServiceCheque" Type="bool" Comment="Нужно ли печатать штрихкод к элементу заказа (блюду) в сервисном чеке" />     <Property Name="DisplayGuests" Type="bool" Comment="Нужно ли показывать гостей в даном отделении" />     <Property Name="PrintSummaryServiceCheque" Type="bool" Comment="Печатается ли в отделении сводный сервисный чек (true) или сервисный чек отделения (false)" /> </Model> ``` |

### 

Модели и шаблоны отчетов
------------------------

Razor-отчеты используют единую модель данных. Описания объектов и шаблоны отчетов находятся в папке\Resources\Reports\Templates.

Что есть в папке:

* CashServerEntityWrappers.xml — описание объектов, которые создаются в iikoFront (заказ, элемент заказа и т.д.). Их можно использовать в отчетах.
* RmsEntityWrappers.xml — описание объектов, которые создаются на сервере (продукт, пользователь, группа, отделение и т.д.).
* EventWrappers.xml— описание событий iikoFront.
* TransactionWrappers.xml— описание транзакций iikoFront.
* файлы \*.cshtml — это шаблоны отчетов.

Модель данных Razor-отчетов:

| **Поле модели**  **[NotNull/CanBeNull] ТипДанных НазваниеПоля** | **Что означает** |
| --- | --- |
| [NotNull] string Name | Название отчёта |
| [CanBeNull] ICashRegister CashRegister | Текущий фискальный регистратор |
| [CanBeNull] ICafeSession CafeSession | Текущая кассовая смена |
| DateTime CurrentTime | Текущие дата и время |
| [CanBeNull] IUser CurrentUser | Текущий пользователь |
| [NotNull] IGroup Group | Текущая группа |
| [NotNull] ICafeSetup CafeSetup | Найстройки точки продаж |
| [NotNull] string CurrentTerminal | Название текущего терминала |
| bool IsOnlyBodyMarkupRequired | Нужна ли только разметка тела отчета (для версий 4.0+) |
| bool? IsXReportFinal | Является ли X-отчет окончательным для кассовой смены (Z-отчетом):   * true — да, X-отчет будет Z-отчетом; * false — нет, X-отчет не будет окончательным для кассовой смены; * null — отчет не будет считаться X-отчетом. |
| [CanBeNull] ISettings ReportSettings | Настройки/параметры отчёта |
| [NotNull] IEntitiesProvider Entities | Провайдер, дающий доступ к сущностям iikoFront |
| [NotNull] IEventsProvider Events | Провайдер, дающий доступ к событиям iikoFront |
| [NotNull] ITransactionsProvider Transactions | Провайдер, дающий доступ к транзакциям iikoFront |
| [NotNull] IOlapReportsProvider OlapReports | Провайдер, дающий доступ к OLAP-отчётам сервера |

### Доступ к сущностям iikoFront

В модели отчета поле Entities дает возможность получить списки разных сущностей iikoFront (заказы, операции, типы оплаты и т.д.).

|  |
| --- |
| [Copy Code](javascript:void(0))  C# |
| ``` // Получить все неудалённые и непривязанные к неначавшимся резервам/банкетам заказы по кассовой смене IEnumerable<IOrder> GetAllNotDeletedNotBoundToNonStartedReservesOrdersBySession([NotNull] ICafeSession session); // Получить все неудалённые отделения со столами по группе IEnumerable<IRestaurantSection> GetAllNotDeletedSectionsWithAnyTablesByGroup([NotNull] IGroup group); // Получить все типы оплаты IEnumerable<IPaymentType> GetAllPaymentTypes(); // Получить все системы оплаты IEnumerable<IPaymentSystem> GetAllPaymentSystems(); // Получить все неудалённые доставки IEnumerable<IDelivery> GetAllNotDeletedDeliveries(); // Получить все проблемные операции IEnumerable<ICommonGroup> GetProblemOperationsEvents(bool allTerminalsEvents, DateTime dateBegin, DateTime dateEnd); ``` |

### Доступ к событиям iikoFront

В модели отчета поле Events дает возможность получить списки разных событий iikoFront.

|  |
| --- |
| [Copy Code](javascript:void(0))  C# |
| ``` // Получить все события продажи блюд по кассовой смене IEnumerable<IItemSaleEvent> GetItemSaleEventsBySession([NotNull] ICafeSession session); // Получить все события внесения и изъятия по кассовой смене IEnumerable<IPayInOutEvent> GetPayInOutEventsBySession([NotNull] ICafeSession session); ``` |

### Доступ к транзакциям iikoFront

В модели отчета поле Transactions дает возможность получить списки разных транзакций iikoFront.

|  |
| --- |
| [Copy Code](javascript:void(0))  C# |
| ```  // Получить все транзакции оплаты заказов IEnumerable<IOrderPaymentTransaction> GetOrderPaymentTransactions(); // Получить все транзакции оплаты заказов по кассовой смене IEnumerable<IOrderPaymentTransaction> GetOrderPaymentTransactionsBySession([NotNull] ICafeSession session); // Получить все фискальные транзакции внесения и изъятия по кассовой смене IEnumerable<IPayInOutFiscalTransaction> GetPayInOutFiscalTransactionsBySession([NotNull] ICafeSession session); // Получить все транзакции оплаты заказа по информации о закрытии заказа IEnumerable<IOrderPaymentTransaction> GetOrderPaymentTransactionsByOrderCloseInfo([NotNull] IOrderCloseInfo orderCloseInfo); ``` |

### Доступ к OLAP-отчетам сервера

В модели отчета поле OlapReports дает возможность получить данные из серверного OLAP-отчета и встроить их. У этого поля доступны методы:

|  |
| --- |
| [Copy Code](javascript:void(0))  C# |
| ``` // Построить olap-отчёт в соответствии с настройками IOlapReport BuildReport([NotNull] OlapReportSettings reportSettings); // Построить несколько olap-отчётов в соответствии со списком настроек List<IOlapReport> BuildReports([NotNull] IEnumerable<OlapReportSettings> reportsSettings); ``` |

\

Настройки и параметры Razor-отчетов
-----------------------------------

Некоторые параметры влияют на данные и разметку отчета. При помощи поля ReportSettings в модели можно получать доступы к параметрам в iikoOffice и iikoFront.

Чтобы получить значение параметра, нужно знать его имя и тип данных. От типа данных (перечисление, логическая величина, период, строка, число) зависит то, как значение будет получено.

Как получить значения:

* Перечисление

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  C# |
  | ``` var settings = Model.ReportSettings; // Получить значение перечисления по имени параметра и сравнить с одним из значений if (settings.GetEnum("GroupDishes") == "GroupByDishes")     // Сделать группировку по блюдам ``` |
* Логическая величина

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  C# |
  | ``` var settings = Model.ReportSettings; // Получить значение логической переменной по имени параметра if (settings.GetBool("ShowOneDishPrice"))     // Показывать цену единицы блюда ``` |
* Период

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  C# |
  | ``` var settings = Model.ReportSettings; // Получить дату начала периода var periodBegin = settings.GetPeriodBegin("ReportInterval"); // Получить дату окончания периода var periodEnd = settings.GetPeriodEnd("ReportInterval"); ``` |
* Строка

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  C# |
  | ``` var settings = Model.ReportSettings; // Получить строковый параметр str var myStr = (string)settings.GetValue("str"); ``` |
* Число

  |  |
  | --- |
  | [Copy Code](javascript:void(0))  C# |
  | ``` var settings = Model.ReportSettings; // Получить числовой параметр number (где Формат - дробное число или сумма) var myNumber = (decimal)settings.GetValue("number"); // Получить числовой параметр number (где Формат - целое число) myNumber = (int)settings.GetValue("number"); ``` |

Добавление и редактирование параметров пользовательского отчета описано в статье [[Отчеты iikoFront]].

Вспомогательные функции для чеков и отчетов
-------------------------------------------

В чеках и отчетах часто используются одинаковые блоки кода: округление денежных единиц, форматирование дат, веса, получение всех элементов заказа, суммы НДС, суммы предоплат заказа и т.д. Для избежания ошибок и повторений блоки кода были вынесены в отдельные методы. Некоторые методы можно использовать только для чеков или отчетов, а некоторые — для того и другого.

| Сигнатура | Описание | Применение |
| --- | --- | --- |
| string FormatAmount(decimal amount) | Форматирование количества. Целое значение выводится без дробной части, дробное — с точностью до трёх знаков. | Чеки, отчеты |
| string FormatFoodValueItem(decimal foodValueItem) | Форматирование пищевой ценности. Целое значение выводится без дробной части, дробное — с точностью до одного знака. | Чеки |
| string FormatMoney(decimal money) | Форматирование цены с дробной частью. Без разделителей. Длина дробной части зависит от (указанной в BackOffice) валюты. | Чеки |
| string FormatPrice(decimal price) | Аналог FormatMoney. | Отчеты |
| string FormatAmountAndPrice(decimal amount, decimal price) | Форматирование кол-ва и цены в виде АхВ, где А - FormatAmount, В - FormatMoneyMin. | Отчеты |
| string FormatMoneyMin(decimal money) | Форматирование цены. Целое значение выводится без дробной части, дробное — в соответствии с длиной дробной части текущей (указанной в BackOffice) валюты. Без разделителей. | Чеки |
| string FormatMoneyInWords(decimal money) | Преобразует число и возвращает его в строковой(печатной) форме. Указывается также полное название денежных единиц в правильном склонении. | Чеки |
| string FormatPercent(decimal value) | Форматирование процентной величины. Целое значение выводится без дробной части, дробное — с точностью до двух знаков. В конце добавляется символ «%». | Чеки, отчеты |
| string FormatAveragePercent(decimal percent) | Форматирование процентной величины с точностью до одного знака. В конце добавляется символ «%». | Отчеты |
| string FormatAverage(decimal amount) | Форматирование числа. Целое значение выводится без дробной части, дробное — с точностью до двух знаков. | Отчеты |
| string FormatTime(DateTime time) | Форматирование времени. Выводятся часы и минуты в 24-х часовом формате (HH:mm). | Чеки, отчеты |
| string FormatLongTime(DateTime time) | Форматирование времени. Выводятся часы, минуты и секунды в 24-х часовом формате (HH:mm:ss). | Чеки |
| string FormatLongDateTime(DateTime dateTime) | Форматирование даты и времени. Выводится день, месяц, год, часы и минуты (dd.MM.yyyy HH:mm) | Чеки, отчеты |
| string FormatFullDateTime(DateTime dateTime) | Форматирование даты и времени. Выводятся день, месяц прописью, часы и минуты (d MMM HH:mm). | Чеки |
| string FormatDate(DateTime dateTime) | Форматирование даты. Выводятся день, месяц и год (dd.MM.yyyy). | Чеки, отчеты |
| string FormatDateTimeCustom(DateTime dateTime, string format) | Пользовательское форматирование даты/времени. Формат выполняется по маске, задаваемой вторым аргументом функции. | Чеки |
| string FormatTimeSpan(TimeSpan timeSpan, bool displaySeconds) | Форматирование величины временного интервала. В зависимости от значения второго параметра секунды отображаются (true) или нет (false) (HH:mm:ss/HH:mm). Если секунды не показываются, то они округляются до минуты в большую сторону, если >=30, иначе в меньшую сторону. | Чеки, отчеты |
| decimal CalculatePercent(decimal fullValue, decimal partValue) | Вычисляет долю partValue по отношению fullValue в процентах с точностью до двух знаков. Если fullValue равно нулю, то величина процента равна нулю. | Чеки |
| decimal CalculateDiscountPercent(decimal fullSum, decimal discountSum) | Аналог CalculatePercent | Отчеты |
| decimal RoundMoney(this decimal value) | Округление денежных сумм в соответствии с длиной дробной части текущей валюты. | Чеки, отчеты |
| decimal RoundWeight(this decimal value) | Округление веса до третьего знака после запятой. | Чеки, отчеты |
| decimal GetCost([NotNull] this IChequeTaskSale chequeTaskSale) | Получить сумму для позиции чека. Упрощенная формула: цена \* кол-во = сумма | Чеки |
| decimal GetCost([NotNull] this IOrderEntry orderEntry) | Получить сумму для позиции заказа. Упрощенная формула: цена \* кол-во = сумма | Чеки, отчеты |
| IEnumerable<IOrderEntry> GetAllEntries([NotNull] this IOrder order) | Получить список всех позиций заказа. | Отчеты |
| IEnumerable<IOrderEntry> ExpandAllEntries([NotNull] this IOrderItem orderItem) | Получить список всех дочерних позиций для элемента заказа. Сам элемент тоже включен в коллекцию. | Отчеты |
| IEnumerable<IOrderEntry> GetChildren([NotNull] this IOrderItem orderItem) | Получить список всех дочерних позиций для элемента заказа. Сам элемент не включен в коллекцию. | Отчеты |
| IEnumerable<IOrderEntry> GetIncludedEntries([NotNull] this IOrder order) | Получить список всех неудаленных позиций заказа. | Чеки, отчеты |
| IEnumerable<IOrderEntry> ExpandIncludedEntries([NotNull] this IOrderItem orderItem) | Получить список всех неудаленных дочерних позиций для элемента заказа. Сам элемент тоже включен в коллекцию. Если сам элемент удален, то возвращается пустая коллекция. | Чеки, отчеты |
| IEnumerable<IOrderEntry> GetNotDeletedChildren([NotNull] this IOrderItem orderItem) | Получить список всех неудаленных дочерних позиций для элемента заказа. Сам элемент не включен в коллекцию. Если сам элемент удален, то возвращается пустая коллекция. | Чеки, отчеты |
| decimal GetVatSumExcludedFromPriceForOrderEntry([NotNull] this IOrderEntry orderEntry, [NotNull] IEnumerable<IDiscountItem> discountItems) | Получить сумму НДС, не включенного в стоимость, для позиции заказа. Если НДС включен в стоимость, сумма = 0. Требуется передать в метод список скидок заказа. | Чеки, отчеты |
| decimal GetVatSumIncludedInPriceForOrderEntry([NotNull] this IOrderEntry orderEntry, [NotNull] IEnumerable<IDiscountItem> discountItems) | Получить сумму НДС, включенного в стоимость, для позиции заказа. Если НДС не включен в стоимость, сумма = 0. В метод требуется передать список скидок заказа. | Чеки |
| decimal GetDiscountSumFor([NotNull] this IDiscountItem discountItem, [NotNull] IOrderEntry orderEntry) | Получить сумму скидки для указанной скидки и позиции заказа. | Чеки |
| decimal GetDiscountSum([NotNull] this IDiscountItem discountItem) | Получить сумму скидки по всем неудаленным позициям заказа для указанной скидки. | Чеки, отчеты |
| bool IsDiscount([NotNull] this IDiscountItem discountItem) | Является указанная скидка скидкой (а не надбавкой). | Чеки, отчеты |
| decimal GetFullSum([NotNull] this IOrder order) | Получить полную сумму заказа без учета скидок/надбавок, НДС, не включенного в стоимость. | Чеки, отчеты |
| decimal GetResultSum([NotNull] this IOrder order) | Получить сумму заказа с учетом скидок/надбавок, НДС, не включенного в стоимость. | Отчеты |
| decimal GetResultSumWithoutExcludedVat([NotNull] this IOrder order) | Получить сумму заказа с учетом скидок/надбавок, без учета НДС, не включенного в стоимость. | Отчеты |
| decimal GetCategorizedDiscountsSum([NotNull] this IOrder order) | Получить сумму категориальных скидок для заказа. | Чеки |
| decimal GetNonCategorizedDiscountsSum([NotNull] this IOrder order) | Получить сумму некатегориальных скидок для заказа. | Чеки |
| decimal GetVatSumExcludedFromPrice([NotNull] this IOrder order) | Получить сумму НДС, не включенного в стоимость, для заказа. Если НДС включен в стоимость, сумма = 0. | Чеки, отчеты |
| decimal GetPrepaySum([NotNull] this IOrder order) | Получить сумму всех предоплат для заказа. | Чеки |
| decimal GetChangeSum([NotNull] this IOrder order, decimal resultSum) | Получить сумму сдачи для заказа. В метод требуется передать конечную сумму. | Чеки |
| string GetNameOrEmpty([CanBeNull] this IUser user) | Возвращает имя пользователя, если user не пустой, в противном случае возвращает пустую строку | Чеки |
| string StringView([NotNull] this IAddress address) | Возвращает строковое представление адреса. | Чеки |
| string GetKitchenOrDefaultName([NotNull] this IProduct product) | Возвращает кухонное название продукта, если оно не пустое, в противном случае возвращает обычное название. | Чеки |
| bool IsAmountIndependentOfParentAmount([NotNull] this IModifierEntry modifier) | Является ли количество указанного модификатора независимым от количества блюда. | Чеки |
| IEnumerable<HashSet<IProductItem>> GetNotDeletedProductItemsByMix([NotNull] this IGuest guest) | Возвращает список сгруппированных по миксу элементов заказа (блюд). В метод требуется передать гостя. | Чеки |
| DateTime GetPeriodBegin([NotNull] this ISettings settings, [NotNull] string name = "ReportInterval") | Возвращает "Начало периода" параметра типа "Период" для настроек отчета. Передаваемое значение name — это имя параметра в бэке. По умолчанию name = "ReportInterval". | Отчеты |
| DateTime GetPeriodEnd([NotNull] this ISettings settings, [NotNull] string name = "ReportInterval") | Возвращает "Конец периода" параметра типа "Период" для настроек отчета. Передаваемое значение name — это имя параметра в бэке. По умолчанию name = "ReportInterval". | Отчеты |
| bool GetBool([NotNull] this ISettings settings, [NotNull] string name) | Возвращает значение логической величины параметра типа "Логическая величина (да/нет)". Передаваемое значение name — это имя параметра в бэке. | Отчеты |
| string GetEnum([NotNull] this ISettings settings, [NotNull] string name) | Возвращает значение перечисления параметра "Перечисление". Передаваемое значение name — это имя параметра в бэке. | Отчеты |
| IEnumerable<IUser> GetCounteragents([NotNull] this ISettings settings, [NotNull] string name) | Возвращает список контрагентов параметра "Контрагенты". Передаваемое значение name — это имя параметра в бэке. | Отчеты, 4.2+ |

Отмена печати в шаблоне
-----------------------

Печать чека или отчета можно отменить в шаблоне, выбросив OperationCanceledException с текстом исключения. В print-templates.log запишется сообщение Template running was canceled. Message: {0}, где {0} — текст исключения, который можно задать в шаблоне.

|  |
| --- |
| [Copy Code](javascript:void(0))  ASP.NET |
| ``` @inherits TemplateBase<IBillCheque> @{     var order = Model.Order;     if (order.Number % 2 == 0)     {         throw new OperationCanceledException("Четные заказы пречекать не хотим");     } } ``` |

|  |
| --- |
| [Copy Code](javascript:void(0))  ASP.NET |
| ```  @inherits TemplateBase<IServiceChequeBase>   @helper ThrowException(string message) {     throw new OperationCanceledException(message); }   <doc bell="" formatter="split">     @if (Model is IServiceCheque)     {         if (Model.Order.Number % 2 == 0)         {              @ThrowException("Не печатаем сервисный для четного заказа")         }         @Service((IServiceCheque)Model)     }     else if (Model is IBanquetServiceCheque)     {         @Banquet((IBanquetServiceCheque)Model)     }     else if (Model is IDeleteProductsServiceCheque)     {         @DeleteProducts((IDeleteProductsServiceCheque)Model)     }     else if (Model is IDeleteModifiersServiceCheque)     {         @DeleteModifiers((IDeleteModifiersServiceCheque)Model)     }     else if (Model is IProductsServeCheque)     {         @ProductsServe((IProductsServeCheque)Model)     }     else if (Model is IWholeCourseServeCheque)     {         @WholeCourseServe((IWholeCourseServeCheque)Model)     }     else     {         throw new NotSupportedException(string.Format("Invalid model type '{0}'", Model.GetType()));     } </doc> ``` |

\

