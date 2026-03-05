---
title: Шаблон чеков Razor
source: https://ru.iiko.help/articles/#!knowledgebase/394
publication: Knowledgebase
---

# Шаблон чеков Razor

**Razor** - это движок от Microsoft, обзорная статья: <http://habrahabr.ru/post/98241/>.

Схема для старых XSLT шаблонов:\
*Data XML -> XSLT Transform -> View XML (разметка для печати) -> Принтер*\
Схема для преимущественно используемых в настоящее время Razor шаблонов:\
*Data -> Razor Template -> View XML (разметка для печати) -> Принтер*

В дистрибутиве публикуются шаблоны по умолчанию и модель данных, папка *\Resources\Cheques\RazorTemplates. Файлы \*.cshtml* - шаблоны, *TemplateModels.xml* - модель данных, там можно увидеть все доступные классы и поля данных.\
Наиболее простой для первичного ознакомления шаблон этикетки, файл PriceTicket.cshtml. В отличие от XSLT, в разметку встроен код на C#. Сразу идет тег doc, видна структура документа.

Внизу статьи во вложении архивы с примерами кастомных шаблонов чеков различных типов.

См. также статью [[Язык описания разметки в шаблонах чеков]] - язык описания разметки в шаблонах чеков.

> [!WARNING]
> Заявку в pyrus можно завести консультационного плана по шаблоном чеков. Сейчас мы уже не правим шаблоны чеков сами.

В дистрибутиве публикуются шаблоны по умолчанию и файлы с моделями данных и объектами, доступными для использования.

Папка *\Resources\Cheques\RazorTemplates*.

Файлы *\*.cshtml* – шаблоны чеков.

У каждого чека своя модель данных.

В файле TemplateModels.xml хранятся модели чеков, с доступными полями. Каждое поле модели может быть отдельным классом и содержать в себе другие поля. В этом файле описаны все классы, которые создаются на фронте (например, заказ, элемент заказа). Каждая модель чека состоит как из классов, создающихся на фронте, так и из серверных классов (например, продукт, пользователь, группа, отделение и т.д.). Серверные классы со своими полями представлены в файле *RmsEntityWrappers.xml.*

Пример 1

Клиента не устраивает формат вывода количества блюд и модификаторов в сервисном чеке. По умолчанию, если количество целое, оно выводится без дробной части. Если не целое, количество всегда выводится с точностью 3 знака после запятой. Клиент хочет чтобы форматирование зависело от того? количество какого блюда выводится: весовое или нет. Если блюдо весовое, то его количество всегда должно выводится с точностью 3 знака после запятой. Если блюдо не весовое, то его количество должно выводится только со значащими знаками (но не больше 3 знаков после запятой).

*Шаг 1:* добавляем в шаблон новую функцию, которая на вход получает позицию заказа и возвращает строку с отформатированным количеством. Формат определяется блюдом позиции заказа, весовое оно или нет (свойство «UseBalanceForSell»):

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` private static string GetFormattedAmount(IOrderEntry entry)  {  return entry.Amount.ToString(entry.Product.UseBalanceForSell ? "f3" : "0.###");  } ``` |

Функция добавляется в конец шаблона, в блок «@functions».

Шаг 2: заменяем в шаблоне вызов стандартной функции форматирования количества («FormatAmount») на новую функцию из шага 1:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` // Было:  // ...  @FormatAmount(product.Amount)  // ...  @FormatAmount(modifier.Amount)  // ...  // Стало:  // ...  @GetFormattedAmount(product)  // ...  @GetFormattedAmount(modifier)  // ... ``` |

\

Пример 2 (SPRT-5715)

Клиент хочет, чтобы в пречеке выводились суммы чаевых для стандартных процентов (10, 12 и 15), чтобы облегчить клиенту рассчёт.

Для этого в конец функции «Summaries» добавляем код, который будет выводить по центру строку «ВАША БЛАГОДАРНОСТЬ МОЖЕТ СОСТАВЛЯТЬ:», а после неё — табличку с суммами чаевых для трёх значений процентов:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` @helper Summaries()  {  ...  <c colspan="0">  <table>  <columns>  <column align="right" />  <column align="right" autowidth="" />  <column />  </columns>  <cells>  <c colspan="0">  <table>  <columns>  <column align="center" />  </columns>  <cells>  <c>ВАША БЛАГОДАРНОСТЬ МОЖЕТ СОСТАВЛЯТЬ:</c>  </cells>  </table>  </c>  @foreach (var percent in new[] { 10m, 12m, 15m })  {  <ct>  @string.Format("Чаевые {0}%:", percent)  </ct>  <ct>  @string.Format("{0} {1}", Math.Round(total / 100 * percent, 0, MidpointRounding.AwayFromZero), Model.CommonInfo.CafeSetup.ShortCurrencyName)  </ct>  <c/>  }  </cells>  </table>  </c>  } ``` |

\

Пример 3 (SPRT-5724)

Клиент хочет, чтобы квитанция об оплате заказа печаталась в двух экземплярах.

Шаг 1: выносим код формирования разметки квитанции во вспомогательный метод (код расположен между тегами «doc»):

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` @helper Body(IChequeTask chequeTask, IOrder order, decimal sum)  {  if (!Model.ChequeInfo.IsForReport)  {  <left>  <split>  <whitespace-preserve>@Model.CommonInfo.CafeSetup.BillHeader</whitespace-preserve>  </split>  </left>  }  <whitespace-preserve>@Raw(string.Join(Environment.NewLine, Model.Extensions.BeforeCheque))</whitespace-preserve>  if (!Model.ChequeInfo.IsForReport)  {  <pair left="@string.Format(Resources.CashRegisterFormat, Model.ChequeInfo.Session.CashRegisterNumber)" right="@Model.CommonInfo.Group.Name" />  <pair left="@Resources.HeadCashRegisterShift" right="@Model.ChequeInfo.Session.Number" />  }  <center>  @(chequeTask.IsStorno ? Resources.StornoCheque : Resources.OrderPaymentReceipt)  </center>  <pair left="@Resources.CurrentDate" right="@FormatLongDateTime(Model.ChequeInfo.OperationTime)" />  <pair  left="@string.Format(Resources.BillHeaderCashierPattern, chequeTask.CashierName)"  right="@string.Format(Resources.BillHeaderOrderNumberPattern, order.Number)" />  <left>  @string.Format(Resources.BillHeaderWaiterPattern, order.Waiter.GetNameOrEmpty())  </left>  <left>  <split>  @string.Format(Resources.BillHeaderLocationAndGuestsPattern, order.Table.Section.Name, order.Table.Number, order.Guests.Count())  </split>  </left>  @Sales(chequeTask)  if (chequeTask.ResultSum != sum)  {  <pair left="@Resources.BillFooterTotalPlain" right="@FormatMoney(sum)" />  }  foreach (var discountItem in chequeTask.Discounts.Concat(chequeTask.Increases))  {  @DiscountIncrease(discountItem)  }  @Vats(chequeTask, order)  <pair left="@Resources.BillFooterTotal" right="@FormatMoney(chequeTask.ResultSum)" />  @Payments(chequeTask)  if (!Model.ChequeInfo.IsForReport)  {  <center>  @string.Format(Resources.AllSumsInFormat, Model.CommonInfo.CafeSetup.CurrencyName)  </center>  <np />  <center>  <split>  <whitespace-preserve>@Model.CommonInfo.CafeSetup.BillFooter</whitespace-preserve>  </split>  </center>  }  if (!chequeTask.IsStorno)  {  <np />  <line />  <center>  @Resources.Signature  </center>  }  <whitespace-preserve>@Raw(string.Join(Environment.NewLine, Model.Extensions.AfterCheque))</whitespace-preserve>  } ``` |

\

Шаг 2: между тегами «doc» два раза вызываем метод из шага 1, между вызовами вставляем разрез страницы:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` <doc>  @Body(chequeTask, order, sum)  <pagecut />  @Body(chequeTask, order, sum)  </doc> ``` |

Пример 4 (SPRT-5999)

Клиент хочет группировку по курсам, но чтобы название курса печаталось перед каждым блюдом.

Находим в шаблоне сервисного чека метод CourseGroups и переносим печать названия курса внутрь цикла по блюдам:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` foreach (var courseGroup in courseGroups)  {  <f1>  <np />  </f1>  // if (nonStandardCourseUsed) // -  // { // -  // @CourseName(courseGroup.Key) // -  // } // -  foreach (var mixGroup in courseGroup)  {  if (nonStandardCourseUsed) // +  { // +  @CourseName(courseGroup.Key) // +  } // +  if (mixGroup.ProductItems.Any())  {  @MixedProducts(mixGroup.ProductItems, printBarcode)  }  foreach (var modifierEntryGroup in mixGroup.ModifierEntriesByParent)  {  foreach (var modifierEntry in modifierEntryGroup)  {  @ModifierProductTable(modifierEntry, modifierEntryGroup.Key)  @:@string.Format(Resources.ParentProductForModifierPattern, modifierEntryGroup.Key.Product.FastCode + " " + modifierEntryGroup.Key.Product.GetKitchenOrDefaultName())  }  }  } ``` |

\

Пример 5 (SPRT-6344)

Нужно, чтобы накладная доставки (нефискальный режим) печаталась вместе с сервисным чеком в момент отправления блюда на приготовление в случае, если заказ является доставочным.

Алгоритм формирования комбинированного чека:

1. В исходном тексте накладной доставки переименовываем методы Header/Body/Footer в DeliveryHeader/DeliveryBody/DeliveryFooter, остальные методы не пересекаются по названиям, их не трогаем.

2. Там же, делаем замену Model.Delivery на Model.Order.Delivery, так как разные модели данных для чеков. В сервисных чеках к доставке доступ через заказ.

3. Вставляем полученную накладную в конец шаблона сервисного чека (пропустив "шапку", начиная с метода DeliveryHeader).

4. Теперь надо найти место, куда вставить, вот оно, метод печати обычного сервисного чека, плюс условие, что доставка присутствует:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` @* Cheques begin *@  @helper Service(IServiceCheque cheque)  {  @Header(true)  @CourseGroups(cheque.Entries, true)  @Footer(cheque.IsRepeatPrint)  if (Model.Order.Delivery != null)  {  <pagecut/>  @DeliveryHeader()  @DeliveryBody()  @DeliveryFooter()  }  } ``` |

|  |
| --- |
| В Версии 4.1.1 нужно делать так: Нужно добавить в шапку:  *@using Resto.Front.PrintTemplates.RmsEntityWrappers*  Во вложении архивы с примерами кастомных шаблонов чеков различных типов.  [ServiceChequeTimeToServerDishes](/resources/Storage/knowledgebase/ServiceChequeTimeToServeDishes.cshtml)  [Внесение-изъятие](_media/Внесение-изъятие.zip)  [Квитанции об оплате](_media/Квитанции об оплате.zip)  [Накладные доставки](_media/Накладные доставки.zip)  [Пречеки (примеры)](/resources/Storage/knowledgebase/%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B%D0%A7%D0%B5%D0%BA%D0%BE%D0%B2%D0%9F%D1%80%D0%B5%D1%87%D0%B5%D0%BA%D0%B8/%D0%9F%D1%80%D0%B5%D1%87%D0%B5%D0%BA%D0%B8%D0%9D%D0%BE%D0%B2%D1%8B%D0%B5.zip)  [Прочее](_media/Прочее.zip)  [Сервисные чеки](_media/Сервисные чеки (для кухни).zip)  [Товарные чеки](_media/Товарные чеки.zip)  [Этикетки доставки](_media/Этикетки доставки.zip)  [Этикетки](_media/Этикетки.zip) |
