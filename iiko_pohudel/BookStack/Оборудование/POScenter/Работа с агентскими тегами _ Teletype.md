# Работа с агентскими тегами — Teletype

Source: https://teletype.in/@poscenter/agent

*   [ФФД 1.05](/@poscenter/agent#pPTt)
*   [ФФД 1.2](/@poscenter/agent#KYJL)
*   [Примеры для разработчиков](/@poscenter/agent#N812)

ФФД 1.05
--------

Для ФФД 1.05 есть три правила:

Правило 1. Обязательное юридически и необязательное технически:

Если пользователь является агентом, то необходимо, чтобы в последнем отчете о перерегистрации был указан признак агента.

Для этого выполните отчет о перерегистрации без замены ФН, указав признак агента:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdQW8dB7t0M-OqfpRdJJhg0HFXInyxs6Am8iNKFMsg7ZIGHEKW_vbiS2xG788P5tE5fVdcg_kZPE3sBAMXozbP5b6KMd_gVWisU9jcToQ1sP6JK6qWTNrTmzlVxz0n3pistvjMiY5ddLgA9YBcJ1CJ_uvUN?key=VhOOjVMsBIMCo29WI1J8SQ)

![](_media/pos_yrvrq.jpg)

Если этого не сделать, то это не заблокирует возможность передавать признак агента кассовой программой.

Правило 2:

Если все позиции в чеке агентские, то при формировании чека необходимо послать команду на привязку агентских тегов ко всему чеку.

Правило 3:

Если хотя бы одна позиция в чеке не агентская, то при формировании агентских позиций необходимо послать команду на привязку агентских тегов к агентской позиции. К не агентской позиции привязывать агентские теги запрещено.

Но эти правила плохо соблюдались, так как существование по сути одного и того же тега на позицию и весь документ всех путало. Сложен был процесс написания кассовых программ для работы по этим правилам, правила постоянно нарушали, привязывая теги к позициям вместо всего чека и наоборот а иногда так и так. Можно было не понять, просматривая чек, агентский он или нет, высматривая теги в позиции вместо всего чека и наоборот. Поэтому на ФФД 1.2 всё упростили.

ФФД 1.2
-------

На ФФД 1.2 только одно простое правило:

Если позиция в чеке агентская, то при формировании позиции необходимо послать команду на привязку агентских тегов к позиции.

Был убран совсем тег агента на весь документ в том числе и в отчетах о перерегистрации.

Примеры для разработчиков
-------------------------

Set\_TaxValueEnabled: False  
Set\_Summ1Enabled: False  
Set\_CheckType: 1  
Set\_TaxValue: 0  
Set\_Tax1: 4  
Set\_Summ1: 0  
Set\_PaymentTypeSign: 4  
Set\_PaymentItemSign: 4  
Set\_Department: 1  
Set\_Price: 10000  
Set\_Quantity: 1  
Set\_StringForPrinting: Путёвка  
Set\_MeasureUnit: 0  
Set\_DivisionalQuantity: False  
Set\_Numerator: 1  
Set\_Denominator: 2  
FNOperation: 0  
Set\_TagNumber: 1222  
Set\_TagType: 0  
Set\_TagValueInt: 64  
FNSendTagOperation: 0  
Set\_TagNumber: 1223  
FNBeginSTLVTag: 0  
Set\_TagNumber: 1075  
Set\_TagType: 7  
Set\_TagValueStr: +71234567890  
FNAddTag: 0  
Set\_TagNumber: 1044  
Set\_TagType: 7  
Set\_TagValueStr: ООО "Ромашка"  
FNAddTag: 0  
Set\_TagNumber: 1073  
Set\_TagType: 7  
Set\_TagValueStr: +71234567891  
FNAddTag: 0  
Set\_TagNumber: 1074  
Set\_TagType: 7  
Set\_TagValueStr: +71234567892  
FNAddTag: 0  
Set\_TagNumber: 1026  
Set\_TagType: 7  
Set\_TagValueStr: ООО "Одуванчик"  
FNAddTag: 0  
Set\_TagNumber: 1005  
Set\_TagType: 7  
Set\_TagValueStr: Пример  
FNAddTag: 0  
Set\_TagNumber: 1016  
Set\_TagType: 7  
Set\_TagValueStr: 3207228342  
FNAddTag: 0  
FNSendSTLVTagOperation: 0  
Set\_TagNumber: 1226  
Set\_TagType: 7  
Set\_TagValueStr: 3207228342  
FNSendTagOperation: 0  
Set\_TagNumber: 1224  
FNBeginSTLVTag: 0  
Set\_TagNumber: 1171  
Set\_TagType: 7  
Set\_TagValueStr: +71234567893  
FNAddTag: 0  
Set\_TagNumber: 1225  
Set\_TagType: 7  
Set\_TagValueStr: ООО "Колокольчик"  
FNAddTag: 0  
FNSendSTLVTagOperation: 0  
Get\_ResultCode: 0  
Get\_ResultCodeDescription: Ошибок нет  
Set\_Summ1: 10000  
Set\_Summ2: 0  
Set\_Summ3: 0  
Set\_Summ4: 0  
Set\_Summ5: 0  
Set\_Summ6: 0  
Set\_Summ7: 0  
Set\_Summ8: 0  
Set\_Summ9: 0  
Set\_Summ10: 0  
Set\_Summ11: 0  
Set\_Summ12: 0  
Set\_Summ13: 0  
Set\_Summ14: 0  
Set\_Summ15: 0  
Set\_Summ16: 0  
Set\_TaxValue1: 0  
Set\_TaxValue2: 0  
Set\_TaxValue3: 0  
Set\_TaxValue4: 0  
Set\_TaxValue5: 0  
Set\_TaxValue6: 0  
Set\_RoundingSumm: 0  
Set\_TaxType: 2  
Set\_StringForPrinting:  
FNCloseCheckEx: 0