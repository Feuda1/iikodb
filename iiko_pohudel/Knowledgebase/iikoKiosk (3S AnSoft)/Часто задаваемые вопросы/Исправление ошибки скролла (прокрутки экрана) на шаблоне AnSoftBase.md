---
title: Исправление ошибки скролла (прокрутки экрана) на шаблоне AnSoftBase
source: https://ru.iiko.help/articles/#!knowledgebase/ispravlenie-oshibki-skrolla-prokrutki-ekrana-na-shablone-ansoftbase
publication: Knowledgebase
---

# Исправление ошибки скролла (прокрутки экрана) на шаблоне AnSoftBase

Если клиент обращается с проблемой отсутствия прокрутки блюд на экране в шаблоне AnSoftBase, то нужно сделать следующие действия:

1) Подключиться к киоску с помощью программы удаленного доступа

2) Перейти в обмен файлами

3) Перейти в папку C:\3S\Skin

4) Скачать файл MenuPageAnsoftBase\_Main.xaml

5) Открыть файл с помощью NotePad++ или Блокнота

6) Найти блок параметров ProductsStyle

![](_media/image-2025-4-26_14-29-23.png)

7) Вставить первой строкой в блок текст: <Setter Property="Height" Value="1400" />

![](_media/image-2025-4-26_14-30-18.png)

8) Сохранить файл

9) С помощью программы удаленного доступа вернуть файл в папку C:\3S\Skin с заменой старого

10) Перезагрузить 3S

11) Убедиться, что скролл работает
