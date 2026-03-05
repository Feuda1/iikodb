# WaiterServer Changelog - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/611680279/WaiterServer+Changelog

WaiterServer is installed on a Front automatically by Resto.Front.API.Updater.

*   WaiterServer 7.6\* (Front API V6) for Front 7.0.0 and newer
    
*   WaiterServer 7.7\* (Front API V7) for Front 7.9.6 and newer
    
*   WaiterServer 8.\* (Front API V8) for Front 8.7.6 and newer
    

### 7.7071.0, 8.71.0 - 2026-02-03

**NEW**

*   Cashier transferring for printing fiscal cheque
    

**FIXED**

*   Checkout split API bugs
    

### 7.7070.0, 8.70.0 - 2026-01-12

**NEW**

*   Payment types validation for Card loyalty
    

**FIXED**

*   Crash when order contains client that is not in database
    

### 7.7069.1, 8.69.1 - 2025-11-26

**FIXED**

*   External loyalty payment types are not available
    

### 7.7069.0, 8.69.0 - 2025-11-25

**NEW**

*   Checkout API
    

**FIXED**

*   Personal sales retrieve orders for too long interval
    

### 7.7068.0, 8.68.0 - 2025-11-24

**NEW**

*   Support for V9Preview7
    

**CHANGED**

*   Personal sales optimization
    

### 7.7067.3, 8.67.3 - 2025-11-10

**CHANGED**

*   Reject personal sales month interval
    

### 7.7067.2, 8.67.2 - 2025-10-27

**FIXED**

*   Missing front permissions
    

### 7.7067.1, 8.67.1 - 2025-10-27

**FIXED**

*   Loyalty payment items does not have max payment sum
    

### 7.7067.0, 8.67.0 - 2025-10-06

**FIXED**

*   Tab with multiple guests
    

**REMOVED**

*   Fast payment system sum validation
    

### 7.7066.0, 8.66.0 - 2025-09-29

**NEW**

*   Printing fiscal cheque API
    

**REMOVED**

*   Deprecated API for guest bill
    
*   Deprecated config parameter
    

### 7.7065.0, 8.65.0 - 2025-09-22

**CHANGED**

*   Reduce calls to Waiter2OMV
    

### 7.7064.0, 8.64.0 - 2025-08-12

**NEW**

*   New mix API endpoint
    

**CHANGED**

*   Extend external operation for searching order by client identifier (“Card on entry” mode) by waiter id
    

**FIXED**

*   Error when searching waiter’s recent orders
    
*   “Cashier not set” when print guest bill for order that does not require fiscal cheque
    

### 7.7063.0, 8.63.0 - 2025-08-04

**CHANGED**

*   Forbid cash payment if “Cash payment” setting disable
    

### 7.7062.0, 8.62.0 - 2025-07-28

**NEW**

*   Support for compound items in quick menu
    

**CHANGED**

*   Use cafe session from cash register
    

**FIXED**

*   Timeout when searching Waiter2Fiscal plugin
    

### 8.61.3 - 2025-07-09

**FIXED**

*   Waiter2Fiscal not invoked on remote terminal
    

### 7.7061.2, 8.61.2 - 2025-07-08

**FIXED**

*   Modifiers ready notification sends to order’s waiter instead of modifier’s waiter
    
*   Missing support for compound dishes for modifiers ready notification
    

### 7.7061.1, 8.61.1 - 2025-07-07

**FIXED**

*   Order not found when sending modifiers ready notification
    

### 7.7061.0, 8.61.0 - 2025-07-07

**NEW**

*   Send dishes ready notification when separated modifier is ready
    

**CHANGED**

*   Print fiscal cheque by cashier who opened cafe session
    

**FIXED**

*   Marking code format is not fixed when working via external marking provider
    

### 7.7060.0, 8.60.0 - 2025-06-23

**CHANGED**

*   WebAdmin settings for loyalty systems
    

**FIXED**

*   Send compound items to card5 in incorrect format
    

### 7.7059.0, 8.59.0 - 2025-06-16

**NEW**

*   Add checks for F\_CPB permission
    

**FIXED**

*   File “suggestions.json” not found
    
*   Estimated guests count does not change when move guest to another order
    

### 7.7058.0, 8.58.0 - 2025-06-02

**NEW**

*   Use V9Preview4 API for payment if available
    
*   Open price limits
    
*   Print fiscal cheque by concrete user
    

### 7.7057.0, 8.57.0 - 2025-05-19

**NEW**

*   Get recent orders API
    
*   Support for external order providers in “Card on entry” mode
    

### 7.7056.0, 8.56.0 - 2025-05-12

**NEW**

*   Print fiscal cheque remotely
    

**CHANGED**

*   Removed useless permissions checks
    

**FIXED**

*   Missing skip scanning marking codes when paying order
    

### 7.7055.0, 8.55.0 - 2025-04-14

**NEW**

*   Change price category from config
    

### 7.7054.0, 8.54.0 - 2025-04-07

**CHANGED**

*   Use front error details message when payment failed
    

### 7.7053.2, 8.53.2 - 2025-03-31

**CHANGED**

*   Extend info on web admin
    

### 7.7053.1, 8.53.1 - 2025-03-24

**FIXED**

*   Unable to update out-of-stock list
    

### 7.7053.0, 8.53.0 - 2025-03-24

**REMOVED**

*   Deprecated API for reserves and out-of-stock list
    

### 7.7052.0, 8.52.0 - 2025-03-17

**NEW**

*   Add “Print fiscal cheque before payment” setting into API
    

### 7.7051.0, 8.51.0 - 2025-03-10

**NEW**

*   API endpoint for getting suggestions
    
*   Skip scanning order item marking code without additional plugin
    

**FIXED**

*   Bug with different estimated guests count in reserve and order (on API V8)
    

### 7.7050.3, 8.50.3 - 2025-03-03

### 7.7050.2, 8.50.2 - 2025-03-03

### 7.7050.1, 8.50.1 - 2025-03-03

**FIXED**

*   Missing V9Preview4 package
    

### 7.7050.0, 8.50.0 - 2025-03-03

**NEW**

*   Support for fiscal cheque printing before payment
    

### 7.7049.1, 8.49.1 - 2025-02-26

### 7.7049.0, 8.49.0 - 2025-02-24

**NEW**

*   Feature flags
    

### 7.7048.0, 8.48.0 - 2025-02-17

**NEW**

*   API for receiving FPS provider logo
    
*   API for updating menu
    
*   API for order comment
    

**REMOVED**

*   Deprecated API for saving order
    

### 7.7047.0, 8.47.0 - 2025-02-03

**CHANGED**

*   Hide delivery orders
    

### 7.7046.0, 8.46.0 - 2025-01-27

**CHANGED**

*   Generate same guests count as in parent order in additional order
    

**FIXED**

*   Crash with corrupted config
    
*   Created order does not appear in orders cache
    

### 7.7045.0, 8.45.0 - 2025-01-20

**NEW**

*   Support any value as FPS payment url
    

**FIXED**

*   Try fix Card5 hints hanging
    

### 7.7044.1, 8.44.1 - 2025-01-17

Temporary disable Card5 hints due to plugin hanging

### 7.7044.0, 8.44.0 - 2025-01-13

**CHANGED**

*   Online hints update mechanism
    
*   Some optimizations
    

### 7.7043.1, 8.43.1, 7.7043.2, 8.43.2, 7.7043.3, 8.43.3 - 2024-12-19

**CHANGED**

Temporary disable integration with DxBx

### 7.6043.0, 7.7043.0, 8.43.0 - 2024-12-16

**NEW**

*   Support for Card5 hints
    
*   Support for Kaspi FPS
    

### 7.6042.2, 7.7042.2, 8.42.2 - 2024-12-09

**FIXED**

*   Can not add mark
    

### 7.6042.1, 7.7042.1, 8.42.1 - 2024-12-09

**FIXED**

*   Card5 response deserialization error
    

### 7.6042.0, 7.7042.0, 8.42.0 - 2024-12-09

**NEW**

*   Card5 hints cache
    
*   Support for compound items for card5 loyalty
    
*   Online verification marking code support (only on V7 and higher versions)
    

### 7.7041.0, 8.41.0 - 2024-11-13

**NEW**

*   Skip scanning order items marking code on guest bill printing (required additional plugin)
    

### 7.6040.0, 7.7040.0, 8.40.0 - 2024-11-11

**NEW**

*   Validate marking code with product barcodes
    

### 7.6039.2, 7.7039.2, 8.39.2 - 2024-11-05

**CHANGED**

*   Remove useless details in API responses
    

**FIXED**

*   Automatic Card5 discount does not appear on payment screen
    

### 7.6039.1, 7.7039.1, 8.39.1 - 2024-10-30

**FIXED**

*   Unable to create tab with custom name
    

### 7.6039.0, 7.7039.0, 8.39.0 - 2024-10-28

**CHANGED**

*   Api responses become more detailed
    

**FIXED**

*   Invalid coperto configuration
    
*   Plugin does not use changed url to pos server
    

### 7.6038.0, 7.7038, 8.38.0 - 2024-09-25

**CHANGED**

*   Sberbank FPS support
    

**FIXED**

*   Lack of product template size
    

### 7.6037.0, 7.7037.0, 8.37.0 - 2024-09-16

**NEW**

*   Marking code validation
    

**REMOVED**

*   Old banquet API (v1)
    

**FIXED**

*   Banquet starting
    

### 7.6036.0, 7.7036.0, 8.36.0 - 2024-09-05

**NEW**

*   Add “ExternalOrdersFilterEnabled“ parameter in config
    

**REMOVED**

*   Old coperto api
    

### 7.6035.2, 7.7035.2, 8.35.2 - 2024-08-19

**FIXED**

*   Coperto deleted status
    
*   Local push notifications users tracking
    
*   Combo API
    

**REMOVED**

*   “Order payment enabled” option from Web Admin
    

### 7.6035.1, 7.7035.1, 8.35.1 - 2024-08-08

**FIXED**

*   Coperto statuses
    

### 7.6035.0, 7.7035, 8.35.0 - 2024-07-30

**NEW**

*   Support for local push notifications
    

### 7.6034.0, 7.7034.0, 8.34.0 - 2024-07-23

**NEW**

*   Check F\_CASH and F\_APIO permissions
    

**FIXED**

*   Coperto amount
    

### 7.6033.0, 7.7033.0, 8.33.0 - 2024-07-10

**NEW**

*   Internal API. New request for bookings
    
*   New phone saving format for electronic receipt
    

**FIXED**

*   Parsing Chestny znak DataMatrix
    
*   Handling missing coperto config
    

### 7.6032.0, 7.7032.0, 8.32.0 - 2024-06-26

**NEW**

*   Internal API. New GET Out-of-stock list.
    
*   Internal API. Add order coperto.
    

### 7.6031.1, 7.7031.1, 8.31.1 - 2024-06-21

**FIXED**

*   Default Coperto doesn’t work.
    

### 7.6031.0, 7.7031.0, 8.31.0 - 2024-06-20

**NEW**

*   Support for `F_CPBA` permission.
    
*   Internal API. New GET Coperto API.
    

### 7.6030.0, 7.7030.0, 8.30.0 - 2024-06-17

**NEW**

*   Stop all services in the order when printing a guest bill or paying.
    
*   Add Sberbank FPS (static links for different tables) support.
    

### 7.6029.4, 7.7029.4, 8.29.4 - 2024-05-29

**FIXED**

*   An open price issue “Amount must be in the range between 0,001 and 999.”.
    

### 7.6029.3, 7.7029.3, 8.29.3 - 2024-05-27

**NEW**

*   Search for a product by barcode without leading zeros.
    

### 7.6029.2, 7.7029.2, 8.29.2 - 2024-05-21

**FIXED**

*   Missing OrderProduct.MarkingCode value (8.29.2).
    

### 7.6029.1, 7.7029.1, 8.29.1 - 2024-05-20

**FIXED**

*   The order item product has already been assigned to the specified guest.
    
*   Guest with id \[GUID\] already exists.
    

### 7.6029.0, 7.7029.0, 8.29.0 - 2024-05-15

Bug fixes and performance improvements.

### 7.6028.2, 7.7028.2, 8.28.2 - 2024-05-14

**FIXED**

*   The issue “Following 1 plugins cannot be loaded, because they require unsupported api versions: WaiterServer (V8)” (7.6028.2)
    
*   Missing .css files (7.7028.2, 8.28.2)
    

### 7.6028.0, 7.7028.0, 8.28.0 - 2024-05-13

**FIXED**

*   Internal API. GET All users is slow.
    
*   Plugin crashes due to the gRPC library.
    

**REMOVED**

*   Clara.
    

### 7.6027.0, 7.7027.0, 8.27.0 - 2024-05-07

**NEW**

*   Stop list changes notifications.
    

### 7.6026.0, 7.7026.0, 8.26.3 - 2024-04-26

**NEW**

*   Internal API. Move order items within order.
    

### 7.6025.2.1, 7.7025.2.1, 8.26.2.1 - 2024-04-26

**FIXED**

*   Internal API. GET order misses a typeDiscriminator if the order is a fast food order.
    

### 7.6025.1, 7.7025.1, 8.26.1 - 2024-04-25

**FIXED**

*   Internal API. GET order misses a typeDiscriminator if the order is a fast food order.
    

### 7.6025.0, 7.7025.0, 8.26.0 - 2024-04-17

Bug fixes and performance improvements.

### 7.6024.0, 7.7024.0, 8.25.0 - 2024-04-16

**NEW**

*   Set the marking code when adding a new order item (8.25.0).
    

**FIXED**

*   Internal MIX API returns 404 NOT FOUND.
    

### 7.6023.0, 7.7023.0, 8.24.0 - 2024-04-12

**NEW**

*   Internal API. Set order item marking code (8.25.0).
    

### 7.6022.0, 7.7022.0, 8.23.0 - 2024-04-10

**NEW**

*   Internal API. Get order checkout.
    

### 7.6021.2, 7.7021.2, 8.22.2 - 2024-03-28

Bug fixes and performance improvements.

### 7.6021.1, 7.7021.1, 8.22.1 - 2024-03-18

**NEW**

*   Internal API. Orders V2.
    

### 7.6020.0, 7.7020.0, 8.21.0 - 2024-03-14

**NEW**

*   Support Card’s combo + External loyalty at the same time.
    

**FIXED**

*   An issue “Current Front terminal is not main. Run WaiterServer plugin on the main terminal only.”
    

### 7.6019.1, 7.7019.1, 8.20.1 - 2024-03-13

**FIXED**

*   Unable to add a combo to order: Id of order combo cannot be Guid.Empty.
    

### 7.6019.0, 7.7019.0, 8.20.0 - 2024-03-12

**NEW**

*   Internal API. Order loyalty.
    

### 7.6018.0, 7.7018.0, 8.19.0 - 2024-03-03

**NEW**

*   Internal API. Set guest name.
    
*   Internal API. Set open price.
    
*   Support for AlfaBank SBP.
    

### 7.6017.0, 7.7017.0, 8.18.0 - 2024-02-29

**NEW**

*   Internal API. Remove order combo.
    

**FIXED**

*   Reserve \*\*\* has \* guests, but corresponding order \*\*\* has \* guests.
    

### 7.6016.0, 7.7016.0, 8.17.0 - 2024-02-28

**NEW**

*   Internal API. Edit order combo amount.
    

**FIXED**

*   Automatically applied discounts are not added to the Order.
    

### 7.6015.0, 7.7015.0, 8.16.0 - 2024-02-28

**NEW**

*   Extend Bookings internal API.
    
*   Extend Order internal API.
    
*   Add `IsSingleInstance` parameter to manifest.xml
    

### 7.6013.0, 7.7013.0, 8.14.0 - 2024-02-26

**NEW**

*   Internal API. Add Order.Subtotal.
    

### 7.6012.0, 7.7012.0, 8.13.0 - 2024-02-26

**NEW**

*   Internal API. Add Product.IsMarked (8.13.0).
    
*   Clean up WaiterServer from NUGET\_PACKAGES environment variable.
    

### 7.6011.1, 7.7011.1, 8.12.1 - 2024-02-22

**FIXED**

*   Surcharges are with negative sign, whereas discounts are with positive.
    

### 7.6011.0, 7.7011.0, 8.12.0 - 2024-02-22

**CHANGED**

*   Internal API for add/delete an order discount.
    

Bug fixes.

### 7.6010.0, 7.7010.0, 8.11.0 - 2024-02-19

Bug fixes.

### 7.6009.0, 7.7009.0, 8.10.0 - 2024-02-15

**NEW**

*   Set up loyalty system’s payment types from the WebAdmin.
    

**CHANGED**

*   Parameter `Culture` is renamed to `Region` in WaiterServerConfig.
    

### 7.6008.0, 7.7008.0, 8.9.0 - 2024-02-14

**NEW**

*   Set up Company Region from the WebAdmin.
    

### 7.6007.1, 7.7007.1, 8.8.1 - 2024-02-13

**FIXED**

*   Searching for the default dish Id in Front menu is slow.
    

### 7.6007.0, 7.7007.0, 8.8.0 - 2024-02-12

**NEW**

*   Internal API. Add/remove order discounts.
    

### 7.6006.1, 7.7006.1, 8.7.1 - 2024-02-08

**FIXED**

*   Under the hood bugs.
    

### 7.6006.0, 7.7006.0, 8.7.0 - 2024-02-08

**NEW**

*   Internal API. Add order combo.
    

Internal changes and improvements.

### 7.6005.0, 7.7005.0, 8.6.0 - 2024-02-06

**NEW**

*   Internal API. Edit order item size.
    

Internal changes and improvements.

### 7.6004.1, 7.7004.1, 8.5.1 - 2024-02-02

**FIXED**

*   Under the hood bugs.
    

### 7.6004.0, 7.7004.0, 8.5.0 - 2024-02-02

**NEW**

*   Internal API. Edit order item course.
    
*   Internal API. Edit order item modifiers.
    

Internal changes and improvements.

### 7.6003.1, 7.7003.1, 8.4.1 - 2024-02-01

Internal changes and improvements.

### 7.6003.0, 7.7003.0, 8.4.0 - 2024-02-01

Internal changes and improvements.

### 7.6002.0, 7.7002.0, 8.3.0 - 2024-01-31

**NEW**

*   Internal API. Edit order item amount.
    

Internal changes and improvements.

### 7.6001.0, 7.7001.0, 8.2.0 - 2024-01-30

**NEW**

*   Internal API. Create order item.
    
*   Internal API. Edit/delete order item comment.
    

Internal changes and improvements.

### 8.1.1 - 2024-01-29

**FIXED**

*   Missing values for IsTabMode, DepartmentCode, CustomCourseNames.
    

### 7.6000.0, 7.7000.0, 8.1.0 - 2024-01-29

**NEW**

*   Internal API. Create additional order (8.1.0).
    

Internal changes and improvements.

### 8.0.0 - 2024-01-26

First release for Front.API.V8.

### 7.686.0, 7.777.0 - 2024-01-24

**NEW**

*   Internal API. Delete unprinted item.
    

Internal changes and improvements.

### 7.685.4, 7.776.4 - 2024-01-23

**FIXED**

*   Bug fixes and performance improvements.
    

### 7.685.3, 7.776.3 - 2024-01-22

**FIXED**

*   Internal API. Invalid value for Section.OrderItemCommentsEnabled.
    
*   Internal API. Cannot print guest bill for the guest when order type requirement is set.
    
*   “KeyNotFoundException: The given key was not present in the dictionary.” issue in OrderChangedNotification handler.
    

### 7.685.2, 7.776.2 - 2024-01-19

**FIXED**

*   Bug fixes and performance improvements.
    

### 7.685.1, 7.776.1 - 2024-01-18

**FIXED**

*   Bug fixes and performance improvements.
    

### 7.685.0, 7.776.0 - 2024-01-18

**NEW**

*   Clean up NuGet cache of the WaiterServer directory to free up space.
    

### 7.684.0, 7.775.0 - 2024-01-17

**NEW**

*   Internal API. Get the item by a barcode (7.775.0).
    

### 7.683.1, 7.774.1 - 2024-01-17

**FIXED**

*   Bug fixes and performance improvements.
    

### 7.683.0, 7.774.0 - 2024-01-11

Internal changes and improvements.

### 7.682.0, 7.773.0 - 2024-01-11

Internal changes and improvements.

### 7.681.0, 7.772.0 - 2024-01-10

Internal changes and improvements.

### 7.680.0, 7.771.0 - 2024-01-10

**NEW**

*   Internal API. Change order waiter.
    

*   1 [7.7071.0, 8.71.0 - 2026-02-03](#7.7071.0%2C-8.71.0---2026-02-03)
*   2 [7.7070.0, 8.70.0 - 2026-01-12](#7.7070.0%2C-8.70.0---2026-01-12)
*   3 [7.7069.1, 8.69.1 - 2025-11-26](#7.7069.1%2C-8.69.1---2025-11-26)
*   4 [7.7069.0, 8.69.0 - 2025-11-25](#7.7069.0%2C-8.69.0---2025-11-25)
*   5 [7.7068.0, 8.68.0 - 2025-11-24](#7.7068.0%2C-8.68.0---2025-11-24)
*   6 [7.7067.3, 8.67.3 - 2025-11-10](#7.7067.3%2C-8.67.3---2025-11-10)
*   7 [7.7067.2, 8.67.2 - 2025-10-27](#7.7067.2%2C-8.67.2---2025-10-27)
*   8 [7.7067.1, 8.67.1 - 2025-10-27](#7.7067.1%2C-8.67.1---2025-10-27)
*   9 [7.7067.0, 8.67.0 - 2025-10-06](#7.7067.0%2C-8.67.0---2025-10-06)
*   10 [7.7066.0, 8.66.0 - 2025-09-29](#7.7066.0%2C-8.66.0---2025-09-29)
*   11 [7.7065.0, 8.65.0 - 2025-09-22](#7.7065.0%2C-8.65.0---2025-09-22)
*   12 [7.7064.0, 8.64.0 - 2025-08-12](#7.7064.0%2C-8.64.0---2025-08-12)
*   13 [7.7063.0, 8.63.0 - 2025-08-04](#7.7063.0%2C-8.63.0---2025-08-04)
*   14 [7.7062.0, 8.62.0 - 2025-07-28](#7.7062.0%2C-8.62.0---2025-07-28)
*   15 [8.61.3 - 2025-07-09](#8.61.3---2025-07-09)
*   16 [7.7061.2, 8.61.2 - 2025-07-08](#7.7061.2%2C-8.61.2---2025-07-08)
*   17 [7.7061.1, 8.61.1 - 2025-07-07](#7.7061.1%2C-8.61.1---2025-07-07)
*   18 [7.7061.0, 8.61.0 - 2025-07-07](#7.7061.0%2C-8.61.0---2025-07-07)
*   19 [7.7060.0, 8.60.0 - 2025-06-23](#7.7060.0%2C-8.60.0---2025-06-23)
*   20 [7.7059.0, 8.59.0 - 2025-06-16](#7.7059.0%2C-8.59.0---2025-06-16)
*   21 [7.7058.0, 8.58.0 - 2025-06-02](#7.7058.0%2C-8.58.0---2025-06-02)
*   22 [7.7057.0, 8.57.0 - 2025-05-19](#7.7057.0%2C-8.57.0---2025-05-19)
*   23 [7.7056.0, 8.56.0 - 2025-05-12](#7.7056.0%2C-8.56.0---2025-05-12)
*   24 [7.7055.0, 8.55.0 - 2025-04-14](#7.7055.0%2C-8.55.0---2025-04-14)
*   25 [7.7054.0, 8.54.0 - 2025-04-07](#7.7054.0%2C-8.54.0---2025-04-07)
*   26 [7.7053.2, 8.53.2 - 2025-03-31](#7.7053.2%2C-8.53.2---2025-03-31)
*   27 [7.7053.1, 8.53.1 - 2025-03-24](#7.7053.1%2C-8.53.1---2025-03-24)
*   28 [7.7053.0, 8.53.0 - 2025-03-24](#7.7053.0%2C-8.53.0---2025-03-24)
*   29 [7.7052.0, 8.52.0 - 2025-03-17](#7.7052.0%2C-8.52.0---2025-03-17)
*   30 [7.7051.0, 8.51.0 - 2025-03-10](#7.7051.0%2C-8.51.0---2025-03-10)
*   31 [7.7050.3, 8.50.3 - 2025-03-03](#7.7050.3%2C-8.50.3---2025-03-03)
*   32 [7.7050.2, 8.50.2 - 2025-03-03](#7.7050.2%2C-8.50.2---2025-03-03)
*   33 [7.7050.1, 8.50.1 - 2025-03-03](#7.7050.1%2C-8.50.1---2025-03-03)
*   34 [7.7050.0, 8.50.0 - 2025-03-03](#7.7050.0%2C-8.50.0---2025-03-03)
*   35 [7.7049.1, 8.49.1 - 2025-02-26](#7.7049.1%2C-8.49.1---2025-02-26)
*   36 [7.7049.0, 8.49.0 - 2025-02-24](#7.7049.0%2C-8.49.0---2025-02-24)
*   37 [7.7048.0, 8.48.0 - 2025-02-17](#7.7048.0%2C-8.48.0---2025-02-17)
*   38 [7.7047.0, 8.47.0 - 2025-02-03](#7.7047.0%2C-8.47.0---2025-02-03)
*   39 [7.7046.0, 8.46.0 - 2025-01-27](#7.7046.0%2C-8.46.0---2025-01-27)
*   40 [7.7045.0, 8.45.0 - 2025-01-20](#7.7045.0%2C-8.45.0---2025-01-20)
*   41 [7.7044.1, 8.44.1 - 2025-01-17](#7.7044.1%2C-8.44.1---2025-01-17)
*   42 [7.7044.0, 8.44.0 - 2025-01-13](#7.7044.0%2C-8.44.0---2025-01-13)
*   43 [7.7043.1, 8.43.1, 7.7043.2, 8.43.2, 7.7043.3, 8.43.3 - 2024-12-19](#7.7043.1%2C-8.43.1%2C-7.7043.2%2C-8.43.2%2C-7.7043.3%2C-8.43.3---2024-12-19)
*   44 [7.6043.0, 7.7043.0, 8.43.0 - 2024-12-16](#7.6043.0%2C-7.7043.0%2C-8.43.0---2024-12-16)
*   45 [7.6042.2, 7.7042.2, 8.42.2 - 2024-12-09](#7.6042.2%2C-7.7042.2%2C-8.42.2---2024-12-09)
*   46 [7.6042.1, 7.7042.1, 8.42.1 - 2024-12-09](#7.6042.1%2C-7.7042.1%2C-8.42.1---2024-12-09)
*   47 [7.6042.0, 7.7042.0, 8.42.0 - 2024-12-09](#7.6042.0%2C-7.7042.0%2C-8.42.0---2024-12-09)
*   48 [7.7041.0, 8.41.0 - 2024-11-13](#7.7041.0%2C-8.41.0---2024-11-13)
*   49 [7.6040.0, 7.7040.0, 8.40.0 - 2024-11-11](#7.6040.0%2C-7.7040.0%2C-8.40.0---2024-11-11)
*   50 [7.6039.2, 7.7039.2, 8.39.2 - 2024-11-05](#7.6039.2%2C-7.7039.2%2C-8.39.2---2024-11-05)
*   51 [7.6039.1, 7.7039.1, 8.39.1 - 2024-10-30](#7.6039.1%2C-7.7039.1%2C-8.39.1---2024-10-30)
*   52 [7.6039.0, 7.7039.0, 8.39.0 - 2024-10-28](#7.6039.0%2C-7.7039.0%2C-8.39.0---2024-10-28)
*   53 [7.6038.0, 7.7038, 8.38.0 - 2024-09-25](#7.6038.0%2C-7.7038%2C-8.38.0---2024-09-25)
*   54 [7.6037.0, 7.7037.0, 8.37.0 - 2024-09-16](#7.6037.0%2C-7.7037.0%2C-8.37.0---2024-09-16)
*   55 [7.6036.0, 7.7036.0, 8.36.0 - 2024-09-05](#7.6036.0%2C-7.7036.0%2C-8.36.0---2024-09-05)
*   56 [7.6035.2, 7.7035.2, 8.35.2 - 2024-08-19](#7.6035.2%2C-7.7035.2%2C-8.35.2---2024-08-19)
*   57 [7.6035.1, 7.7035.1, 8.35.1 - 2024-08-08](#7.6035.1%2C-7.7035.1%2C-8.35.1---2024-08-08)
*   58 [7.6035.0, 7.7035, 8.35.0 - 2024-07-30](#7.6035.0%2C-7.7035%2C-8.35.0---2024-07-30)
*   59 [7.6034.0, 7.7034.0, 8.34.0 - 2024-07-23](#7.6034.0%2C-7.7034.0%2C-8.34.0---2024-07-23)
*   60 [7.6033.0, 7.7033.0, 8.33.0 - 2024-07-10](#7.6033.0%2C-7.7033.0%2C-8.33.0---2024-07-10)
*   61 [7.6032.0, 7.7032.0, 8.32.0 - 2024-06-26](#7.6032.0%2C-7.7032.0%2C-8.32.0---2024-06-26)
*   62 [7.6031.1, 7.7031.1, 8.31.1 - 2024-06-21](#7.6031.1%2C-7.7031.1%2C-8.31.1---2024-06-21)
*   63 [7.6031.0, 7.7031.0, 8.31.0 - 2024-06-20](#7.6031.0%2C-7.7031.0%2C-8.31.0---2024-06-20)
*   64 [7.6030.0, 7.7030.0, 8.30.0 - 2024-06-17](#7.6030.0%2C-7.7030.0%2C-8.30.0---2024-06-17)
*   65 [7.6029.4, 7.7029.4, 8.29.4 - 2024-05-29](#7.6029.4%2C-7.7029.4%2C-8.29.4---2024-05-29)
*   66 [7.6029.3, 7.7029.3, 8.29.3 - 2024-05-27](#7.6029.3%2C-7.7029.3%2C-8.29.3---2024-05-27)
*   67 [7.6029.2, 7.7029.2, 8.29.2 - 2024-05-21](#7.6029.2%2C-7.7029.2%2C-8.29.2---2024-05-21)
*   68 [7.6029.1, 7.7029.1, 8.29.1 - 2024-05-20](#7.6029.1%2C-7.7029.1%2C-8.29.1---2024-05-20)
*   69 [7.6029.0, 7.7029.0, 8.29.0 - 2024-05-15](#7.6029.0%2C-7.7029.0%2C-8.29.0---2024-05-15)
*   70 [7.6028.2, 7.7028.2, 8.28.2 - 2024-05-14](#7.6028.2%2C-7.7028.2%2C-8.28.2---2024-05-14)
*   71 [7.6028.0, 7.7028.0, 8.28.0 - 2024-05-13](#7.6028.0%2C-7.7028.0%2C-8.28.0---2024-05-13)
*   72 [7.6027.0, 7.7027.0, 8.27.0 - 2024-05-07](#7.6027.0%2C-7.7027.0%2C-8.27.0---2024-05-07)
*   73 [7.6026.0, 7.7026.0, 8.26.3 - 2024-04-26](#7.6026.0%2C-7.7026.0%2C-8.26.3---2024-04-26)
*   74 [7.6025.2.1, 7.7025.2.1, 8.26.2.1 - 2024-04-26](#7.6025.2.1%2C-7.7025.2.1%2C-8.26.2.1---2024-04-26)
*   75 [7.6025.1, 7.7025.1, 8.26.1 - 2024-04-25](#7.6025.1%2C-7.7025.1%2C-8.26.1---2024-04-25)
*   76 [7.6025.0, 7.7025.0, 8.26.0 - 2024-04-17](#7.6025.0%2C-7.7025.0%2C-8.26.0---2024-04-17)
*   77 [7.6024.0, 7.7024.0, 8.25.0 - 2024-04-16](#7.6024.0%2C-7.7024.0%2C-8.25.0---2024-04-16)
*   78 [7.6023.0, 7.7023.0, 8.24.0 - 2024-04-12](#7.6023.0%2C-7.7023.0%2C-8.24.0---2024-04-12)
*   79 [7.6022.0, 7.7022.0, 8.23.0 - 2024-04-10](#7.6022.0%2C-7.7022.0%2C-8.23.0---2024-04-10)
*   80 [7.6021.2, 7.7021.2, 8.22.2 - 2024-03-28](#7.6021.2%2C-7.7021.2%2C-8.22.2---2024-03-28)
*   81 [7.6021.1, 7.7021.1, 8.22.1 - 2024-03-18](#7.6021.1%2C-7.7021.1%2C-8.22.1---2024-03-18)
*   82 [7.6020.0, 7.7020.0, 8.21.0 - 2024-03-14](#7.6020.0%2C-7.7020.0%2C-8.21.0---2024-03-14)
*   83 [7.6019.1, 7.7019.1, 8.20.1 - 2024-03-13](#7.6019.1%2C-7.7019.1%2C-8.20.1---2024-03-13)
*   84 [7.6019.0, 7.7019.0, 8.20.0 - 2024-03-12](#7.6019.0%2C-7.7019.0%2C-8.20.0---2024-03-12)
*   85 [7.6018.0, 7.7018.0, 8.19.0 - 2024-03-03](#7.6018.0%2C-7.7018.0%2C-8.19.0---2024-03-03)
*   86 [7.6017.0, 7.7017.0, 8.18.0 - 2024-02-29](#7.6017.0%2C-7.7017.0%2C-8.18.0---2024-02-29)
*   87 [7.6016.0, 7.7016.0, 8.17.0 - 2024-02-28](#7.6016.0%2C-7.7016.0%2C-8.17.0---2024-02-28)
*   88 [7.6015.0, 7.7015.0, 8.16.0 - 2024-02-28](#7.6015.0%2C-7.7015.0%2C-8.16.0---2024-02-28)
*   89 [7.6013.0, 7.7013.0, 8.14.0 - 2024-02-26](#7.6013.0%2C-7.7013.0%2C-8.14.0---2024-02-26)
*   90 [7.6012.0, 7.7012.0, 8.13.0 - 2024-02-26](#7.6012.0%2C-7.7012.0%2C-8.13.0---2024-02-26)
*   91 [7.6011.1, 7.7011.1, 8.12.1 - 2024-02-22](#7.6011.1%2C-7.7011.1%2C-8.12.1---2024-02-22)
*   92 [7.6011.0, 7.7011.0, 8.12.0 - 2024-02-22](#7.6011.0%2C-7.7011.0%2C-8.12.0---2024-02-22)
*   93 [7.6010.0, 7.7010.0, 8.11.0 - 2024-02-19](#7.6010.0%2C-7.7010.0%2C-8.11.0---2024-02-19)
*   94 [7.6009.0, 7.7009.0, 8.10.0 - 2024-02-15](#7.6009.0%2C-7.7009.0%2C-8.10.0---2024-02-15)
*   95 [7.6008.0, 7.7008.0, 8.9.0 - 2024-02-14](#7.6008.0%2C-7.7008.0%2C-8.9.0---2024-02-14)
*   96 [7.6007.1, 7.7007.1, 8.8.1 - 2024-02-13](#7.6007.1%2C-7.7007.1%2C-8.8.1---2024-02-13)
*   97 [7.6007.0, 7.7007.0, 8.8.0 - 2024-02-12](#7.6007.0%2C-7.7007.0%2C-8.8.0---2024-02-12)
*   98 [7.6006.1, 7.7006.1, 8.7.1 - 2024-02-08](#7.6006.1%2C-7.7006.1%2C-8.7.1---2024-02-08)
*   99 [7.6006.0, 7.7006.0, 8.7.0 - 2024-02-08](#7.6006.0%2C-7.7006.0%2C-8.7.0---2024-02-08)
*   100 [7.6005.0, 7.7005.0, 8.6.0 - 2024-02-06](#7.6005.0%2C-7.7005.0%2C-8.6.0---2024-02-06)
*   101 [7.6004.1, 7.7004.1, 8.5.1 - 2024-02-02](#7.6004.1%2C-7.7004.1%2C-8.5.1---2024-02-02)
*   102 [7.6004.0, 7.7004.0, 8.5.0 - 2024-02-02](#7.6004.0%2C-7.7004.0%2C-8.5.0---2024-02-02)
*   103 [7.6003.1, 7.7003.1, 8.4.1 - 2024-02-01](#7.6003.1%2C-7.7003.1%2C-8.4.1---2024-02-01)
*   104 [7.6003.0, 7.7003.0, 8.4.0 - 2024-02-01](#7.6003.0%2C-7.7003.0%2C-8.4.0---2024-02-01)
*   105 [7.6002.0, 7.7002.0, 8.3.0 - 2024-01-31](#7.6002.0%2C-7.7002.0%2C-8.3.0---2024-01-31)
*   106 [7.6001.0, 7.7001.0, 8.2.0 - 2024-01-30](#7.6001.0%2C-7.7001.0%2C-8.2.0---2024-01-30)
*   107 [8.1.1 - 2024-01-29](#8.1.1---2024-01-29)
*   108 [7.6000.0, 7.7000.0, 8.1.0 - 2024-01-29](#7.6000.0%2C-7.7000.0%2C-8.1.0---2024-01-29)
*   109 [8.0.0 - 2024-01-26](#8.0.0---2024-01-26)
*   110 [7.686.0, 7.777.0 - 2024-01-24](#7.686.0%2C-7.777.0---2024-01-24)
*   111 [7.685.4, 7.776.4 - 2024-01-23](#7.685.4%2C-7.776.4---2024-01-23)
*   112 [7.685.3, 7.776.3 - 2024-01-22](#7.685.3%2C-7.776.3---2024-01-22)
*   113 [7.685.2, 7.776.2 - 2024-01-19](#7.685.2%2C-7.776.2---2024-01-19)
*   114 [7.685.1, 7.776.1 - 2024-01-18](#7.685.1%2C-7.776.1---2024-01-18)
*   115 [7.685.0, 7.776.0 - 2024-01-18](#7.685.0%2C-7.776.0---2024-01-18)
*   116 [7.684.0, 7.775.0 - 2024-01-17](#7.684.0%2C-7.775.0---2024-01-17)
*   117 [7.683.1, 7.774.1 - 2024-01-17](#7.683.1%2C-7.774.1---2024-01-17)
*   118 [7.683.0, 7.774.0 - 2024-01-11](#7.683.0%2C-7.774.0---2024-01-11)
*   119 [7.682.0, 7.773.0 - 2024-01-11](#7.682.0%2C-7.773.0---2024-01-11)
*   120 [7.681.0, 7.772.0 - 2024-01-10](#7.681.0%2C-7.772.0---2024-01-10)
*   121 [7.680.0, 7.771.0 - 2024-01-10](#7.680.0%2C-7.771.0---2024-01-10)