**Отсутствует тип оплаты**

- Плагин не стартовал. Перезапустите iikoFront, если перезапуск не помог ищите причины почему плагин не запущен.  
    Еще может быть такое что были проблемы с интернетом/светом или типо того, помогает тоже ребут фронта, потому что ошибки в логах прайм хилл будто блокируют его.

**Плагин не стартует, но файл config.xml успешно создан**

- Убедитесь, что лицензия «iikoPaymentPlugin» активна
- Убедитесь, что лицензия «iikoAPI Payment» активна
- Убедитесь, что лицензия PRIME HILL «PH plugin – iiko» активна
- Убедитесь, что порт 8115 открыт и выполните команду в CMD:
- *netsh http add urlacl url="*<span class=" aw5Odc">[*http://+:8115/*](https://sites.google.com/view/helpiriska/%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8/%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8/primehill#BAD_URL)</span>*" user="Все"*
- Убедитесь, что все данные в config.xml были введены верно

<div class="CjVfdc" id="bkmrk-%D0%9F%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD-%D0%BD%D0%B5-%D1%81%D1%82%D0%B0%D1%80%D1%82%D1%83%D0%B5%D1%82-%D0%B8" jsaction="touchstart:UrsOsc; click:KjsqPd; focusout:QZoaZ; mouseover:y0pDld; mouseout:dq0hvd;fv1Rjc:jbFSOd;CrfLRd:SzACGe;" jscontroller="Ae65rd">**Плагин не стартует и не создается файл config.xml**</div>
- Отсутствует лицензия «iikoAPI Payment»

Так же:

**Проверка открыт ли порт**

- netsh http show urlacl | findstr ":<span class=" aw5Odc">[8115](https://sites.google.com/view/helpiriska/%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8/%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8/primehill#BAD_URL)</span>"

**Открыть порт**

- netsh http add urlacl url="<span class=" aw5Odc">[http://+:8115/](https://sites.google.com/view/helpiriska/%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8/%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8/primehill#BAD_URL)</span>" user="Все"   
    netsh http add urlacl url="http://+:<span class=" aw5Odc">[8115](https://sites.google.com/view/helpiriska/%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8/%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8/primehill#BAD_URL)</span>/ user=User
- netsh http add urlacl url=http://+:<span class=" aw5Odc">[8115](https://sites.google.com/view/helpiriska/%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8/%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8/primehill#BAD_URL)</span>/ user=everyone