---
title: Застряла очередь продаж (Employee list is empty)
source: https://ru.iiko.help/articles/#!knowledgebase/438
publication: Knowledgebase
---

# Застряла очередь продаж (Employee list is empty)

Остановилась очередь продаж с фронта, с логе ошибка вида:

[2015-12-03 00:00:10,155] ERROR [ 8] [SendUpdatesToServer ] - Exception raised on updates processing.\
Resto.Framework.Common.RestoServerException: Employee list is empty\
at resto.incentive.calculator.CalculatorTemplate.checkGeneralRules(CalculatorTemplate.java:124)\
at resto.incentive.calculator.CalculatorTemplate.verify(CalculatorTemplate.java:39)\
at resto.incentive.calculator.CalculatorTemplate.create(CalculatorTemplate.java:30)\
at resto.incentive.calculator.Calculators.create(Calculators.java:356)\
at resto.back.employees.IncentiveCalculation.prepareData(IncentiveCalculation.java:293)\
at resto.frontnet.cache.FrontUpdateService.recalculateIncentive(FrontUpdateService.java:345)\
at resto.frontnet.cache.FrontUpdateService.importFrontData(FrontUpdateService.java:275)

Ошибка Employee list is empty говорит о том, что в какой-то мотивационной программе выбрана должность, но не выбран ни один из сотрудников данной должности.\
Проверяйте мотивационные программы.\
Нужно либо снять выделение с ненужных должностей, либюо добавить сотрудников этих должностей.

Скорее всего причина в том, что кто-то в беке менял должности сотрудникам и получилось так, что одна из должностей, выбранных в мотивационной программе не назначена ни одному сотруднику.

Исправлено в версии 5.0 в задаче RMS-39727
