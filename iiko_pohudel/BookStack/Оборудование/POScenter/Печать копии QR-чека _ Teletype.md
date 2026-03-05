# Печать копии QR-чека — Teletype

Source: https://teletype.in/@poscenter/qrfns

Иногда требуется распечатать копию чека на ККТ средствами Драйвера ККТ.

По умолчанию в Драйвере ККТ вер. 5.18 включено [ведение базы данных чеков](/@shtrih-support/bd), где чек печатается приближенным к оригиналу. Необходимо помнить,что не все кассовые программы используют Драйвер ККТ.

Извлечь реквизиты для печати QR-чека можно по команде:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd_ZzL6uYB2PEDQYvtxsuFPIVWt05mQs8om9iuEI1FxXf-hREorFfBjnx6FF-B8hyZ9RJXIST8B_ekKo--JogHYDZYFbUGflUREOwg6H0g2q4EVKFcdDC7dqA2aqAljDfvZ8tGIYT1GG60d-3Q2SJEcTvuP?key=K-iw289RsEAOYJ3-nq-U3A)

![](_media/pos_25hxwt.jpg)

Требуются:

*   Дата и время чека
*   Сумма чека
*   Номер ФН
*   ФД чека
*   ФП чека
*   признак расчета

Пример:

t=20220319T0950&s=285.14&fn=9960440301305125&i=32713&fp=2977677528&n=1

Шаблон:

t=YYYYMMDDTHHMM&s=РУБ.КОП&fn=Номер ФН&i=ФД&fp=ФП&n=признак расчета

Где признак расчета:

1 - приход

2 - возврат прихода

3 - расход

4 - возврат расхода

Копируем значение в файл текстовый файл и сохраняем для экспорта (txt):

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcsXSS3w-dbyKJmSNvTOk4bftFdlN5_yZtAWYTKt7pT0E1de9Pmo2U5qy4ag7rQSllvAAgSgFK2IheyV9YhUmUFlSJO2z0vs31nydY6qOPejk2-7iqEKhqXH7XGjpgjPvy69l_T04PvNtY0OceNvTFaqdQ?key=K-iw289RsEAOYJ3-nq-U3A)

![](_media/pos_7ji4u2.jpg)

Импортируем данные из ранее сохраненного файла txt:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXf8X4Thg-eGWTGhALbATk9_BtWcuG9_g5SEQWjO-zg5IK9UbUBmVKHx5tv7rF92nZ-njzfq-Ez4KzNgbLYPuiuRY6zPbwe9mmcCTDCdDMvP7OqTebftGzfK8DY-fdO2HxWFWgecC-PJjjaPh-j_-d_BEEk?key=K-iw289RsEAOYJ3-nq-U3A)

![](_media/pos_g8b1ap.jpg)

Примеры для разработчиков
-------------------------

Печать QR-кода по номеру чека

Driver.DocumentNumber := 123; // номер ФД

Driver.FNReadFiscalBarcode;

Driver.BarcodeType := 3;

Driver.BarcodeParameter1 := 0;

Driver.BarcodeParameter2 := 0;

Driver.BarcodeParameter3 := 5;

Driver.BarcodeParameter4 := 0;

Driver.BarcodeParameter5 := 2;

Driver.BarcodeAlignment := baCenter;

Driver.LoadAndPrint2DBarcode;

Печать произвольного QR-кода

Driver.Barcode := '12345';

Driver.BarcodeType := 3;

Driver.BarcodeParameter1 := 0;

Driver.BarcodeParameter2 := 0;

Driver.BarcodeParameter3 := 5; // ширина точки

Driver.BarcodeParameter4 := 0;

Driver.BarcodeParameter5 := 2;

Driver.BarcodeAlignment := baCenter; // 0 - выравнивание по центру

Driver.LoadAndPrint2DBarcode;