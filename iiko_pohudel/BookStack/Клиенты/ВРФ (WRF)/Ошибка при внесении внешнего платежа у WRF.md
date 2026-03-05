Ошибка возникает при добавлении платежа через кнопку дополнительно снизу на странице заказа.   
[![image.png](_media/s02Dx4PPEY6cOUUc-image.png)](_media/s02Dx4PPEY6cOUUc-image.png)  
Необходимо:  
1 - Свернуть фронт  
  
2 - Найти лог plugin-Resto.Front.Api.ExternalPayments.V8.log в папке Appdata  
  
3 - По времени ошибки на фронте найти записи логов в этом файле  
  
4- Вот пример ошибки - Resto.Front.Api.Exceptions.ConstraintViolationException: Reserve 1508 - has 2 guests, but corresponding order 110346 - has 1 guests."   
Перевод "Резерв 1508 — имеет 2 гостей, но соответствующий заказ 110346 — имеет 1 гостя."  
  
5 - Зайти и добавить еще одно гостя в заказ, чтобы количество гостей в брони и заказе совпадало.   
В данном случае в брони было 2 гостя, а в заказе был один, мы добавили еще одного гостя и успешно применили платеж.

[![image.png](_media/gunIL1PLggn11jyy-image.png)](_media/gunIL1PLggn11jyy-image.png)  
  
6 - Провести оплату и закрыть заказ.