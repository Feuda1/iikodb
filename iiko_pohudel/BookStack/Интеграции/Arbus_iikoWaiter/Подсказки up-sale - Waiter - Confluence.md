# Подсказки up-sale - Waiter - Confluence

Source: https://arbus.atlassian.net/wiki/spaces/IIKOWAITER/pages/1570734084/up-sale

К некоторым блюдам уместны и хорошо продаются добавки, например, соусы к хинкали.

В качестве вариантов могут быть:

*   хлеб и выпечка
    
*   соусы, добавки и гарниры
    
*   рекомендуемые вина к горячим блюдам (гастропары)
    
*   дополнительные порции ингредиентов
    
*   выгодные спецпредложения
    
*   блюда из Go-листа
    

Чтобы официанты не забывали предлагать гостям допы и могли быстро добавить их в заказ, можно настроить и использовать **подсказки к блюдам**.

Функционал подсказок следит за тем, что официант добавляет в заказ, и тут же сигнализирует о наличии сопутствующих вариантов, отображая список блюд для допродаж.

Подсказки к блюдам
------------------

Чтобы официант не забывал предлагать гостям дополнительные позиции, настройте онлайн подсказки к блюду.

После добавления в заказ очередного блюда, под ним будет отображена строка подсказок с вариантами добавок. При нажатии на вариант из списка в заказ будет добавлено соответствующее блюдо. Если подсказка большее неактуальна, то ее можно убрать с экрана нажатием на символ X слева от строки. Также подсказки пропадут после закрытия сессии редактирования заказа.

Open image-20250527-095423.png

![image-20250527-095423.png](https://media-cdn.atlassian.com/file/0bd6bbd6-398d-44d0-ae48-f197cc137580/image/cdn?allowAnimated=true&client=b66cb75d-ade4-4fc8-939c-d0f95ec4ef0a&collection=contentId-1570734084&height=125&max-age=2592000&mode=full-fit&source=mediaCard&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJiNjZjYjc1ZC1hZGU0LTRmYzgtOTM5Yy1kMGY5NWVjNGVmMGEiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpjb2xsZWN0aW9uOmNvbnRlbnRJZC0xNTcwNzM0MDg0IjpbInJlYWQiXX0sImV4cCI6MTc3MDIxODk3OSwibmJmIjoxNzcwMjE2MDk5LCJodHRwczovL2lkLmF0bGFzc2lhbi5jb20vYXBwQWNjcmVkaXRlZCI6ZmFsc2V9.gIgBMa5Bmi4Jg8_bdZL7rxY73DwoOxlQvQlWvBVW1bQ&width=403)

Подсказки к блюду iOS

### Настройка

1.  На главной кассе в папке `AppData\Roaming\iiko\CashServer\EntitiesStorage\Plugins\WaiterServer`  
    создайте файл **suggestions.json**
    
2.  В файле укажите артикулы блюд по такому шаблону:
    
    `{ "00100": [ "00022", "00033" ], "00200": [ "00055" ] }`
    
    где 00100 и 00200 — артикулы блюд, которым будут добавятся подсказки блюда 00022, 00033 и 00055.