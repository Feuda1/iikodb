---
title: More the one item for given key 4.3 и выше
source: https://ru.iiko.help/articles/#!knowledgebase/443
publication: Knowledgebase
---

# More the one item for given key 4.3 и выше

В результате разных причин в разное время (нештатные выключения серверов , проблемы репликаций и.т.д.) в таблицах базы, которые имеют временные периоды могут возникнуть дубли записей (полное соответствие) и пересечения записей (когда например одна Тк не заканчивается к началу другой ТК одного блюда).

Это приводит к ошибкам списания ингредиентов, начисления зарплат, некорректным себестоимостям и.т.д.\

Также один из признаков проблемы: В версии iiko 4.3 и выше не показывается себестоимость.

В 4.3 решили ввести жесткую валидацию на такое поведение по всем таблицам, которые содержат перессечения

Выбрано такое решение:

Добавляем новую опцию, включающую строгую валидацию:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` db-strict-validation-of-timetables=true ``` |

По умолчанию включено. Если при работе натыкаемся на пересечения в открытом периоде — бросаем исключение:

|  |
| --- |
| [Copy Code](javascript:void(0))  Code |
| ``` java.lang.IllegalStateException: More than one item for given key '%s' present on date %tF %<tT and db-strict-validation-of-timetables=%s:%n%s ``` |

Скачать все SQL- скрипты архивом [отсюда](_media/443.zip)

При появлении такой ошибки при обновлении есть два пути:

1. Быстро запустить сервер и только потом разбираться с проблемами. (чтобы точка не простаивала, фронты обновились итд итп). В этом случае нужно отключить опцию (*db-strict-validation-of-timetables=false*) и запускать сервер а уже потом разбираться с проблемами.
2. Разобраться с проблемами и потом запускать сервер, если есть время. Для этого предоставить нам доступ по статье [[Порядок заведения заявок в Pyrus]]

> [!WARNING]
> Если не уверены в своих силах - попросите эту проблему решить поддержку.

\

> [!NOTE]
> Действовать аккуратно, осознавая, что данные могут измениться в базе!

Порядок действия решения проблем в базе:

1. Томкет остановить
2. Снять бекап базы
3. Поискать пересечения разных элементов: [RMS37706.FindTimeTableIntersections.sql](/resources/Storage/knowledgebase/RMS-37706.FindTimeTableIntersections.sql), [RMS-37706.PriceTableAllIncomeItem.TableIntersections.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.PriceTableAllIncomeItem.TableIntersections.sql)
4. Если запрос вернул непустой результат, сделать бекап, исправить пересечения:  [SQLQuery.RMS-37706.FixTimeTableIntersections.sql,](/resources/Storage/knowledgebase/RMS-37706.FixTimeTableIntersections.sql)[RMS-37706.PriceTableAllIncomeItem.TableIntersections.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.PriceTableAllIncomeItem.TableIntersections.sql)  и перезапустить томкат.
5. Поискать и удалить полные дубликаты строк:   [SQLQuery.RMS-37706.PreparedAssemblyChart.delete.duplicates.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.AssemblyChart.delete.duplicates.sql),  [SQLQuery.RMS-37706.PriceListItem.delete.duplicates.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.PriceListItem.delete.duplicates.sql),  [SQLQuery.RMS-37706.PriceTableItem.delete.duplicates.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.PriceTableItem.delete.duplicates.sql),  ![](data:;base64,LS0gU1FMUXVlcnkuUk1TLTM3NzA2LlByaWNlVGFibGVJbmNvbWVJdGVtLmRlbGV0ZS5kdXBsaWNhdGVzLnNxbA0KLS0gaHR0cHM6Ly9qaXJhLmlpa28ucnUvYnJvd3NlL1JNUy0zNzcwNiDC8OXs5e3t2+Ug8uDh6+j2+yAo8ODx7+jx4O3o/ykg8e7k5fDm4PIg7+Xw5fHl9+Xt6P8g6CDk8+Hr6CD96+Xs5e3y7uINCg0KLS0g0erw6O/yIO/w5eTt4Oft4Pfl7SDk6/8g8+Tg6+Xt6P8g5PPh6+jq4PLu4iDiIPLg4evo9uUg8eXh5fHy7ujs7vHy5ekg7+4g7/Do9e7k4OwgIlByaWNlVGFibGVJbmNvbWVJdGVtIi4NCi0tIM/u8evlIOXj7iDv8Ojs5e3l7ej/IPHr5eTz5fIg5+Dv8/Hy6PL8IHJlY29tcHV0ZVN0b3JlLmpzcC4NCi0tIMXx6+gg7+7v4OTg6+jx/CDk8+Hr6CDxIF/w4Oft++zoXyDx8+zs4OzoIHZhbHVlX3N1bSDt4CDu5O3zIOgg8vMg5uUg5ODy8yvv8O7k8+ryK/Hq6+DkLA0KLS0gcmVjb21wdXRlU3RvcmUuanNwIO7h/+fg8uXr5e0uDQoNCi0tINjg4yAxLiDR7eD34OvgIObl6+Dy5ev87e4g4+vg5+Ds6CDv7vHs7vLw5fL8LCDs7e7j7iDr6CDk8+Hr5eksIOXx8vwg6+gg7eUg7+7r7e7x8vz+IOjk5e3y6Pft++Ug5+Dv6PHoOg0KV0lUSCBlIEFTICgNCiAgIFNFTEVDVCBpZCwgcmV2aXNpb24sIGRlbGV0ZWQsIGxhc3RNb2RpZnlOb2RlLCB0eXBlDQogICAgICAgICwgQ09BTEVTQ0UoDQogICAgICAgICAgICAgIENBU1QgKFt4bWxdIGFzIFhNTCkudmFsdWUoJygvci9uYW1lL2N1c3RvbVZhbHVlKVsxXScsICd2YXJjaGFyKG1heCknKSwNCiAgICAgICAgICAgICAgQ0FTVCAoW3htbF0gYXMgWE1MKS52YWx1ZSgnKC9yL25hbWUpWzFdJywgJ3ZhcmNoYXIobWF4KScpDQogICAgICAgICAgKSBuYW1lDQogICAgICAgICwgQ0FTVCAoW3htbF0gYXMgWE1MKS52YWx1ZSgnKC9yL21vZGlmaWVkKVsxXScsICd2YXJjaGFyKG1heCknKSBtb2RpZmllZA0KICAgICAgICAsIENBU1QgKFt4bWxdIGFzIFhNTCkgeG1sDQogICAgIEZST00gZW50aXR5DQopDQpTRUxFQ1QgKg0KICBGUk9NIFByaWNlVGFibGVJbmNvbWVJdGVtIHB0aQ0KICBKT0lOICgNCiAgU0VMRUNUIHN0b3JlLCBwcm9kdWN0LCBkYXRlRnJvbSwgTUFYKENBU1QoaWQgQVMgdmFyY2hhcihtYXgpKSkgbWF4SWQsIENPVU5UKCopIGMNCiAgICBGUk9NIFByaWNlVGFibGVJbmNvbWVJdGVtDQpHUk9VUCBCWSBzdG9yZSwgcHJvZHVjdCwgZGF0ZUZyb20NCiAgSEFWSU5HIENPVU5UKCopID4gMQ0KICApIGQgT04gKHB0aS5zdG9yZSA9IGQuc3RvcmUgQU5EIHB0aS5wcm9kdWN0ID0gZC5wcm9kdWN0IEFORCBwdGkuZGF0ZUZyb20gPSBkLmRhdGVGcm9tKQ0KICBKT0lOIGUgcHJvZHVjdCBPTiAocHRpLnByb2R1Y3QgPSBwcm9kdWN0LmlkKQ0KIE9SREVSIEJZIHB0aS5kYXRlRnJvbSwgcHRpLnN0b3JlLCBwdGkucHJvZHVjdCwgcHRpLmlkDQo7DQoNCi0tINjg4yAyLiDP7vLu7CDj8O717fPy/CDv8O7o5+Lu6/zt8/4g5+Dv6PH8IOjnIOTz4evo8PP++ej18f8uDQotLSDC8fLw5ffg6+jx/CDh4Of7LCDx7uTl8Obg+ejlIOHu6+XlIOTi8/Ug5+Dv6PHl6SDt4CDu5O3zIOTg8vMsIPLg6iD38u4g5+Dv8O7xIPHr5eTz5fIg7+7i8u7w6PL8IO3l8eru6/zq7iDw4Oc6DQpERUxFVEUgRlJPTSBQcmljZVRhYmxlSW5jb21lSXRlbQ0KV0hFUkUgaWQgSU4gKA0KICBTRUxFQ1QgTUFYKENBU1QoaWQgQVMgdmFyY2hhcihtYXgpKSkgbWF4SWQNCiAgICBGUk9NIFByaWNlVGFibGVJbmNvbWVJdGVtDQpHUk9VUCBCWSBzdG9yZSwgcHJvZHVjdCwgZGF0ZUZyb20NCiAgSEFWSU5HIENPVU5UKCopID4gMQ0KKTsNCi0tICjx8vDu6iDu4fDg4e7y4O3uOiAxMjUwMCkNCi0tICjx8vDu6iDu4fDg4e7y4O3uOiA4ODcpDQotLSAo8fLw7uog7uHw4OHu8uDt7jogMTgwKQ0KLS0gKPHy8O7qIO7h8ODh7vLg7e46IDApDQoNCi0tINjg4yAzLiDC8fLw5ffg6+jx/CDt5eru8PDl6vLt++Ug5+Dv6PHoLCDk5enx8uLz/vno5SDy7uv86u4g7eAg6u7t5fft8/4g5ODy8yAyNTAwLTAxLTAxLiDT5ODr/+XsIOj1IPLu5uUuDQpTRUxFQ1QgKiBGUk9NIFByaWNlVGFibGVJbmNvbWVJdGVtDQogV0hFUkUgZGF0ZUZyb20gPSAnMjUwMDAxMDEnIEFORCBkYXRlVG8gPSAnMjUwMDAxMDEnDQogICBBTkQgZGF0ZUZyb20gPSBkYXRlVG8NCjsNCg0KREVMRVRFIEZST00gUHJpY2VUYWJsZUluY29tZUl0ZW0NCiBXSEVSRSBkYXRlRnJvbSA9ICcyNTAwMDEwMScgQU5EIGRhdGVUbyA9ICcyNTAwMDEwMScNCiAgIEFORCBkYXRlRnJvbSA9IGRhdGVUbw0KOw0KDQotLSDY4OMgNC4gx+Dv8/Hy6PL8IPLu7Org8iDoIOL77+7r7ejy/CByZWNvbXB1dGVTdG9yZS5qc3AuDQo=)[SQLQuery.RMS-37706.PriceTableIncomeItem.delete.duplicates.sql](/resources/Storage/knowledgebase/SQLQuery.RMS-37706.PriceTableIncomeItem.delete.duplicates.sql)
6. Выполнить сервисный JSP, соответствующие скриптам, которые нашли ошибки.

\
