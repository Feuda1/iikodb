---
title: Описание settings.config
source: https://ru.iiko.help/articles/#!knowledgebase/opisanie-settings-config
publication: Knowledgebase
---

# Описание settings.config

### Описание

Файл `Settings.config` является главным файлом конфигурации ПО iikoKiosk (ранее 3S). В нем определяются все ключевые параметры работы. Настройка этого файла выполняется вручную путем редактирования XML-структуры.

Адрес расположения: **C:\3S\Settings.config**

| Параметр в settings.config | Тип | Описания параметра |
| --- | --- | --- |
| <template>Vert</template> | Тип String | Название шаблона, определяющего внешний вид интерфейса киоска. |
| <uppercase>false</uppercase> | Тип Boolean (True/False) | Текстовые элементы интерфейса отображаются заглавными буквами. |
| <payEnabled>true</payEnabled> | Тип Boolean (True/False) | Включение/отключение оплаты с  киоска |
| <allowFailRefund>true</allowFailRefund> | Тип Boolean (True/False) | * **Если параметр включен (`true`):** В случае успешной оплаты, но при возникновении ошибок завершения заказа, киоск автоматически инициирует возврат средств гостю. * **Если параметр отключен (`false`):** При возникновении ошибок киоск будет заблокирован. Однако заказ можно будет повторно отправить в iiko/Syrve через административную панель после устранения ошибки. |
| <aquiringEnabled xmlns="KKT">FULL\_PAYMENT</aquiringEnabled> <aquiringEnabled xmlns="KKT">PREPAY100</aquiringEnabled> | Тип String | FULL\_PAYMENT - полный расчет (заказ закроется) PREPAY100 - предоплата (заказ будет открыт в iiko/Syrve) |
| <aquiringName>TestPay</aquiringName> | Тип String | Название платежной системы, применяемой в качестве основного способа оплаты. Протоколы: **SBRF\_pilot** - СБЕР **Arcus** **Dual** **AlfaBank** — это UCS  **TestPay** - является заглушкой банковского терминала. Применяется для тестирования.   **Checkout**- режим предзаказа.  Заказ создается в iiko без оплаты. |
| <otherPayEnabled>false</otherPayEnabled> | Тип Boolean (True/False) | Включение второго (дополнительного типа) оплаты, например оплата по QR |
| <otherPayName /> | Тип String | Название второго дополнительного типа оплаты (включается по запросу, работает не для всех шаблонов) |
| Тип Boolean (True/False) <requestEmail>true</requestEmail> | Тип Boolean (True/False) | При переходе к оплате киоск спросит у гостя - печатать чек/не печатать/отправить на почту. За каждую опцию отвечает своя настройка. Если активна только одна, то она будет выбрана автоматически. Если ни одна не активна, то чек будет напечатан |
| <requestNotPrint>true</requestNotPrint> | Тип Boolean (True/False) | При переходе к оплате киоск спросит у гостя - печатать чек/не печатать/отправить на почту. За каждую опцию отвечает своя настройка. Если активна только одна, то она будет выбрана автоматически. Если ни одна не активна, то чек будет напечатан |
| <requestPrint>true</requestPrint> | Тип Boolean (True/False) | При переходе к оплате киоск спросит у гостя - печатать чек/не печатать/отправить на почту. За каждую опцию отвечает своя настройка. Если активна только одна, то она будет выбрана автоматически. Если ни одна не активна, то чек будет напечатан |
| <TimeoutOrderPrint>5</TimeoutOrderPrint> | Тип String | Время в секундах, в течение которого номер заказа отображается на экране после успешного оформления заказа, когда чек должен быть напечатан. |
| <TimeoutOrderNotPrint>30</TimeoutOrderNotPrint> | Тип String | Время в секундах, в течение которого номер заказа отображается на экране после успешного оформления, если чек не печатается. |
| <ScanerMaskWeight>20\_00000\_00000\_1</ScanerMaskWeight> | Тип String | Формат штрих-кода. |
| <lang>true</lang> | Тип Boolean (True/False) | Активация кнопки выбора языка. Размещается на стартовом экране Киоска. |
| <locale>en-EN</locale> | Тип String | Язык меню и интерфейса по умолчанию. Можно выбрать из списка или ввести вручную. Язык будет использован вне зависимости от того отображается переключатель языка или нет. |
| <DefaultCulture>en</DefaultCulture> | Тип String |  |
| <usingUSB>false</usingUSB> | Тип Boolean (True/False) | Включение/Отключение использования USB ключа для входа в административную панель. |
| <keyPath>D:\\key.txt</keyPath> | Тип String | Путь к файлу с кодом, который находиться на USB используемый для открытия панели администратора. |
| <key>WaZM8naBb5LH</key> | Тип String | Код активации панели администратора. |
| <minimizePin>12345</minimizePin> | Тип String | Пин-код для входа в панель администратора. |
| <cursor>true</cursor> | Тип Boolean (True/False) | Включение/отключение отображения курсора. |
| <scannerEnabled>true</scannerEnabled> | Тип Boolean (True/False) | Включение/отключение использования сканера штрих-кодов. |
| <shouldScanBarcodeOnStartPage>false</shouldScanBarcodeOnStartPage> | Тип Boolean (True/False) | Включение/отключение сообщения «Для добавления товара в корзину просканируйте штрих-код» в меню Киоска. |
| <Debug>false</Debug> | Тип Boolean (True/False) | Включение/отключение режима отладки. Режим тестирования при котором данные в ккт, эквайринг и в iiko не отправляются. По умолчанию выключен. |
| <topMost>false</topMost> | Тип Boolean (True/False) | Включение/отключение отображения ПО поверх всех окон.  Обязательно включается на боевой машине. |
| <Coins>true</Coins> | Тип Boolean (True/False) | Включение/отключение дробной части у цен. |
| <timeOpen>09:45:00</timeOpen> |  | Время открытия кассовой смены. Пример оформления: 09:45:00 |
| <timeClose>23:55:00</timeClose> |  | Время закрытия кассовой смены. Пример оформления: 23:55:00 |
| <LocatorType>None</LocatorType> <LocatorType>Product</LocatorType> <LocatorType>Tabel</LocatorType> <LocatorType>Tabs</LocatorType> |  | Выбор способа передачи информации о локаторе. Имеет 4 варианта:  None - локаторы выключены Product - используется информационное блюдо "в зале"/"с собой" с номером локатора в комментарии. Table - используется номер стола Tabs - используется "Таб" |
| <LocatorRequired>false</LocatorRequired> | Тип Boolean (True/False) | Включение/отключение указание номера локатора. |
| <Loyality>true</Loyality> | Тип Boolean (True/False) | Включение/Отключение системы лояльности. |
| <LoyalityType>Piggy</LoyalityType> | Тип String | Выбор системы лояльности. |
| <LoyalityScan>false</LoyalityScan> | Тип Boolean (True/False) | Включение/Отключение сканирования карт лояльности на экране авторизации. |
| <LoyalityDefault>true</LoyalityDefault> | Тип Boolean (True/False) | Включение/Отключение режима работы постоянной лояльности.  Используется для автоматических скидок, акций, блюд в подарок и т.д |
| <menuUpdateTime>07:50:00</menuUpdateTime> |  | Время начала автоматического обновления меню. В процессе обновления произойдет закрытие и открытие ПО 3S. |
| <stopListUpdateTime>00:20:00</stopListUpdateTime> |  | Интервал обновления стоп-листов. |
| <numberPrint>true</numberPrint> | Тип Boolean (True/False) | Включение/Отключение  печати номера заказа на чеке |
| <showNumberOrder>true</showNumberOrder> | Тип Boolean (True/False) | Включение/Отключение отображения номера заказа на экране киоска |
| <selectScreen>true</selectScreen> | Тип Boolean (True/False) | Включение/Отключение выбора локации в зале или с собой. |
| <takeAway>true</takeAway> | Тип Boolean (True/False) | Когда экран выноса выключается, система выбирает между двумя вариантами:  — Если режим «На вынос» активирован, он применяется автоматически.    — Если этот режим отключён, используется режим «В зале». |
| <Title>Популярные блюда</Title> | Тип String | Title - Название категории категории, которая открывается первой при переходе в меню. Как правило она называется “Популярные блюда”, если не указано, то название берется из локализации. Содержимое может быть перекрыто окном сканера баркодов (если включена такая настройка), однако заголовок остается виден даже в этом случае. Название не будет применено если не выбран язык по умолчанию, вместо этого названия будет взято из соответствующих языковых ресурсов. |
| <btnStart>false</btnStart> | Тип Boolean (True/False) | Включение/Отключение параметра, который позволяет дополнить начальный экран подсказкой – «Коснитесь экрана, чтобы начать работать» |
| <modImage>true</modImage> | Тип Boolean (True/False) | Включение/Отключение отображения изображений у модификаторов. |
| <allPopup>false</allPopup> | Тип Boolean (True/False) | Включение/Отключение всплывающего окна (popup) для всех позиций независимо от наличия модификаторов и размеров у блюда. |
| <Category>false</Category> | Тип Boolean (True/False) | Если экран популярных блюд, то вместо него в меню справа будут показаны категории. если выбрана категория и у нее есть подкатегории, то справа вместо блюд будут показаны подкатегории  **Работает не для всех шаблонов.** |
| <ProdImageStretch>Uniform</ProdImageStretch> | Тип String | Параметр отвечает за тип масштабирования изображения блюда в карточке меню  None - Оригинальный размер Fill - Заполнить без обрезания, не сохранять соотношения Uniform - Уместить с сохранением соотношения сторон UniformToFill - Заполнить с обрезанием, сохраняя соотношения сторон |
| <ShowAllergensPanel>false</ShowAllergensPanel> | Тип Boolean (True/False) | Включение/Отключение категории с выбором аллергенов. **Работает не для всех шаблонов.** |
| <StepByStepModifiers>false</StepByStepModifiers> | Тип Boolean (True/False) | Включение/Отключение отображения модификатором по шагам. |
| <SelectFirstCategoryOnStartup>true</SelectFirstCategoryOnStartup> | Тип Boolean (True/False) | Включение/Отключение отображения содержимого первой категории при стартовом переходе в меню. |
| <PopularCategoryCount>10</PopularCategoryCount> | Тип String | Количество блюд в категории Популярные. Работает, если выключен параметр **SelectFirstCategoryOnStartup** |
| <ShowCategoryImages>true</ShowCategoryImages> | Тип Boolean (True/False) | Включение/Отключение изображений в категориях |
| <ShowPRICEInCards>true</ShowPRICEInCards> | Тип Boolean (True/False) | Включение/Отключение текста "Цена" перед отображением стоимости товара. |
| **<KKT> -**Настройки ККТ | | |
| <directKKT>true</directKKT> | Тип Boolean (True/False) | Подключен ККТ или нет |
| <type>TestKktPrinter</type> | Тип String | Тип ККТ. варианты подключения:  Atol Kaznachei - работает на драйвере атола, не имеет печатающего механизма. TestKkt - используется, если фр подключен через iiko TestKktPrinter - отправляет чека на windows принтер, который установлен по умолчанию.  Webkassa - для Казахстана iikoKKT - используется, если ККТ подключен со стороны iikoFront и включена настройка "Печать фискального чека до оплаты" |
| <directKKTComPort>COM3</directKKTComPort> | Тип String | Ком-порт ККТ (в случае когда подключены АТОЛ или ТФА) в формате СОМ1 |
| <printerManageOption>false</printerManageOption> <printerManageOption>Rexod</printerManageOption> | Тип String | Включение проверки бумаги для принтера rexod. Блокирует киоск, если бумага заканчивается. |
| **<iiko>** | | |
| <sendToFront>true</sendToFront> | Тип Boolean (True/False) | Включение/Отключение передачи заказа в iiko. |
| <frontIp>127.0.0.1</frontIp> | Тип String | IP-адрес для подключения к плагину, установленному на iikoFront |
| <frontPort>9696</frontPort> | Тип String | Порт, соответствующий IP-адресу для подключения к плагину, установленному на iikoFront |
| <upsale>true</upsale> | Тип Boolean (True/False) | Включение/Отключение подсказок |
| <tagIiko>asg\_only</tagIiko> | Тип String | Используется для настройки мультиязыности или если в выгрузке находиться несколько папок для разных интеграций.  Тег с префиксом asg\_, определяющий корневую категорию меню. Когда в меню есть несколько киосков, то можно для каждого из них назначить свою корневую категорию, таким образом показывая только выбранные позиции. |
| <fixModifiers>false</fixModifiers> | Тип Boolean (True/False) | Корректирует модификаторы, загруженные из меню iiko, если значение по умолчанию не соответствует установленным лимитам. Корректировка автоматически выберет или отключит несколько первых модификаторов в тех группах, где лимиты не выполнены. |
| **<IikoClientSettings> - Настройки загрузки данных** | | |
| <ApiUrl>[https://api-eu.syrve.live](https://api-eu.syrve.live/)/api/1</ApiUrl> | Тип String | Адрес Syrve Cloud API для получения меню методом V1 |
| <SecondApiUrl>[https://api-eu.syrve.live](https://api-eu.syrve.live/)/api/2</SecondApiUrl> | Тип String | Адрес Syrve Cloud API для получения меню методом V2 |
| <ApiLogin>8803f9d37dd123</ApiLogin> | Тип String | Логин Syrve Cloud API |
| <IsExternalMenu>true</IsExternalMenu> | Тип Boolean (True/False) | Включение/Отключение получения внешнего меню |
| <MultiLang>ByLocal</MultiLang> |  | Способ загрузки мультиязычности |
| <ExternalMenuLanguages>ru,en,fr</ExternalMenuLanguages> | Тип String | Список языков для загрузки мультиязыного меню, перечисляются через запятую |
| <Organizations>1acf58a2-dd66-4679-9925-0bbe9ef450asd</Organizations> | Тип String | Guid организации в Syrve Cloud API |
| <ExternalMenuId>11414</ExternalMenuId> | Тип String | Идентификатор внешнего меню, указывается если у клиента привязаны несколько внешних меню к данному ключу |
| <Lang>en</Lang> | Тип String | Язык по умолчанию для меню |
| <ShouldLoadCombo xsi:nil="true" /> <ComboLoadType>BySpecialMethod</ComboLoadType> |  | Способ загрузки комбо. |
| <IdUpsaleProgram>03bf0000-6bec-ac1f-8dd1-08dcaaea4010</IdUpsaleProgram> | Тип String | Guid программы апсейлов. |
| <LoadImages>true</LoadImages> | Тип Boolean (True/False) | Включение/Отключение перезагрузки изображений при загрузки меню. |
| <IikoCardPos> | | |
| <host>https://loyalty.syrve.live</host> | Тип String | адрес сервера Syrve Loyalty |
| <port>443</port> | Тип String | порт сервера Syrve Loyalty |
| <organization>03650000-6bec-ac1f-27c4-08daf657f736</organization> | Тип String | GUID организации Syrve Loyalty |
| <userId /> | Тип String | логин для pos loyalty server |
| <password /> | Тип String | пароль pos loyalty server |
| <program>03650000-6bec-ac1f-3c9d-08daf65a6d29</program> | Тип String | GUID акции бонусной программы |
| <hostPos>localhost</hostPos> | Тип String | адрес расположения pos-сервера |
| <portPos>7001</portPos> | Тип String | порт pos-сервера |

\
