---
title: Не запускается фронт (PointofSales)
source: https://ru.iiko.help/articles/#!knowledgebase/261
publication: Knowledgebase
---

# Не запускается фронт (PointofSales)

> [!NOTE]
> Статья, актуальная для версии iiko 3.8, поэтому отправлена в архив. В некоторых случаях может быть актуальной для версий iiko до 6.2

Фронт при запуске падает с ошибкой "Отправить разработчикам"

Если нажать на кнопку F3 или посмотреть логи, можно увидеть ошибку вида:\

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` [2012-04-27 17:50:57,687] ERROR [ 1] [MainController:UnhandledException:292] - UnhandledException  System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> Resto.Framework.Common.UiDispatcher+DispatcherTaskException: Exception in UI AppDispatcher task ---> System.ArgumentException: An item with the same key has already been added.  at System.ThrowHelper.ThrowArgumentException(ExceptionResource resource)  at System.Collections.Generic.Dictionary`2.Insert(TKey key, TValue value, Boolean add)  at System.Linq.Enumerable.ToDictionary[TSource,TKey,TElement](IEnumerable`1 source, Func`2 keySelector, Func`2 elementSelector, IEqualityComparer`1 comparer)  at System.Linq.Enumerable.ToDictionary[TSource,TKey,TElement](IEnumerable`1 source, Func`2 keySelector, Func`2 elementSelector)  at Resto.CashServer.Agent.Print.PrintManager.PointOfSalesPrintQueues..ctor(IEnumerable`1 pointOfSales) in C:\Work\2.4.SP_Install\dev\iikoFront.Net\Resto.CashServer\Agent\Print\PrintManager.PointOfSalesPrintQueues.cs:line 20  at Resto.CashServer.Agent.Print.PrintManager.ReparsePrinterSettings ``` |

> [!WARNING]
> Решение для фатала фронта оффицианта для версий iiko до 6.2:

Скопировать на проблемный официантский терминал *\CashServer\EntitiesStorage\Entities\entities.sdf*и                 *\CashServer\EntitiesStorage\Search\search.db* с непроблемного при закрытой КС на всех остальных терминалах. Так проще, чем руками согласовывать.

> [!WARNING]
> Решение для фронта оффицианта для версий iiko до 3.8

Данная ошибка говорит о неправильной настройке программы:                            Один и тот же ФР задали нескольким точкам продаж.                                                  Одной точке продаж должен соответствовать один ФР.                                            Соответственно для решения проблемы нужно убрать дублирование ФР и точек продаж и удалить лишние точки продаж.

\
