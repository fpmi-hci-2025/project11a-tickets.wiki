## Train Booking API Documentation

Полная спецификация API создана и размещена в **SwaggerHub**.  
[Открыть Swagger документацию](https://app.swaggerhub.com/apis/IRINAMACIAKA_1/Train_Booking_API/1.0.0)

Mock Server (для тестирования запросов):  
`https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0`

---

####1. Регистрация пользователя
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/auth/register
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"email": "test@example.com
",
"password": "12345"
}'

Ответ (200)
{ "message": "Регистрация прошла успешно" }

Ошибка (300)
{ "error": "Redirect or validation required" }

Ошибка (400)
{ "error": "Такой пользователь уже существует или некорректные данные" }

Ошибка (500)
{ "error": "Internal server error" }

####2. Авторизация пользователя
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/auth/login
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"email": "test@example.com
",
"password": "12345"
}'

Ответ (200)
{ "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9" }

Ошибка (300)
{ "error": "Temporary redirect or incomplete login" }

Ошибка (400)
{ "error": "Некорректные данные для входа" }

Ошибка (401)
{ "error": "Неправильный логин или пароль" }

Ошибка (404)
{ "error": "Пользователь не найден" }

Ошибка (500)
{ "error": "Internal server error" }

####3. Поиск поездов
Запрос
curl -X GET "[https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/trains/search?from=Минск&to=Варшава](https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/trains/search?from=%D0%9C%D0%B8%D0%BD%D1%81%D0%BA&to=%D0%92%D0%B0%D1%80%D1%88%D0%B0%D0%B2%D0%B0)
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "from": "Минск", "to": "Варшава", "time": "08:30", "price": 45 },
{ "id": 2, "from": "Минск", "to": "Москва", "time": "10:00", "price": 60 }
]

Ошибка (400)
{ "error": "Invalid query parameters" }

Ошибка (500)
{ "error": "Internal server error" }

####4. Информация о поезде
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/trains/1
"
-H "accept: application/json"

Ответ (200)
{ "id": 1, "from": "Минск", "to": "Варшава", "time": "08:30", "price": 45 }

Ошибка (404)
{ "error": "Train not found" }

Ошибка (500)
{ "error": "Internal server error" }

####5. Забронировать билет
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/orders
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"trainId": 1,
"passenger": { "name": "Алекс Морозов", "age": 25 }
}'

Ответ (200)
{
"message": "Ticket booked",
"order": { "id": 1, "trainId": 1, "paid": false }
}

Ошибка (400)
{ "error": "trainId and passenger are required" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####6. История заказов пользователя
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/orders
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "trainId": 1, "paid": true },
{ "id": 2, "trainId": 2, "paid": false }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####7. Оплата билета
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/orders/1/pay
"
-H "accept: application/json"

Ответ (200)
{ "message": "Payment successful" }

Ошибка (404)
{ "error": "Order not found" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####8. Получить данные профиля
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/profile
"
-H "accept: application/json"

Ответ (200)
{ "name": "Алекс Морозов", "phone": "+375291234567", "city": "Минск" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####9. Обновить профиль
Запрос
curl -X PUT "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/profile
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"name": "Алекс Морозов",
"phone": "+375291234567",
"city": "Минск"
}'

Ответ (200)
{ "message": "Profile updated" }

Ошибка (400)
{ "error": "Invalid profile data" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####10. Получить список акций
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/promotions
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "title": "Скидка 10% на ночные рейсы", "description": "Действует с 22:00 до 6:00" },
{ "id": 2, "title": "2 билета по цене одного", "description": "Действует по выходным" }
]

Ошибка (500)
{ "error": "Internal server error" }

####11. Получить список пассажиров
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/passengers
"
-H "accept: application/json"

Ответ (200)
[
{ "name": "Алекс Морозов", "age": 25 },
{ "name": "Анна Петрова", "age": 30 }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####12. Добавить пассажира
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/passengers
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"name": "Ольга Иванова",
"age": 28
}'

Ответ (200)
{ "message": "Passenger added" }

Ошибка (400)
{ "error": "Invalid passenger data" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####13. Список обращений в поддержку
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/support/tickets
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "message": "Не работает оплата", "user": "test@example.com
" },
{ "id": 2, "message": "Ошибка при бронировании", "user": "test@example.com
" }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####14. Создать обращение в поддержку
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/support/tickets
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"message": "Не удаётся оплатить билет"
}'

Ответ (200)
{ "message": "Ticket created" }

Ошибка (400)
{ "error": "Invalid message text" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####15. Получить список всех поездов (Admin)
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/flights
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "from": "Минск", "to": "Варшава", "time": "08:30", "price": 45 },
{ "id": 2, "from": "Минск", "to": "Москва", "time": "10:00", "price": 60 }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####16. Добавить новый поезд (Admin)
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/flights
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{
"from": "Минск",
"to": "Вильнюс",
"time": "15:30",
"price": 70
}'

Ответ (200)
{ "message": "Train added" }

Ошибка (400)
{ "error": "Invalid train data" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####17. Обновить поезд (Admin)
Запрос
curl -X PUT "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/flights/1
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{"price": 50}'

Ответ (200)
{ "message": "Train updated" }

Ошибка (404)
{ "error": "Train not found" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####18. Удалить поезд (Admin)
Запрос
curl -X DELETE "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/flights/1
"
-H "accept: application/json"

Ответ (200)
{ "message": "Train deleted" }

Ошибка (404)
{ "error": "Train not found" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####19. Получить статистику обращений (Admin)
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/support/statistics
"
-H "accept: application/json"

Ответ (200)
{ "totalTickets": 25, "resolved": 20, "pending": 5 }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####20. Получить все акции (Admin)
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/promotions
"
-H "accept: application/json"

Ответ (200)
[
{ "id": 1, "title": "Скидка 10%", "description": "На ночные рейсы" }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####21. Добавить акцию (Admin)
Запрос
curl -X POST "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/promotions
"
-H "accept: application/json"
-H "Content-Type: application/json"
-d '{"title": "Скидка 15%", "description": "До конца месяца"}'

Ответ (200)
{ "message": "Promotion added" }

Ошибка (400)
{ "error": "Invalid promotion data" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####22. Обновить акцию (Admin)
Запрос
curl -X PUT "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/promotions/1
"
-H "accept: application/json"
-d '{"description": "Продлена до конца месяца"}'

Ответ (200)
{ "message": "Promotion updated" }

Ошибка (404)
{ "error": "Promotion not found" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####23. Удалить акцию (Admin)
Запрос
curl -X DELETE "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/promotions/1
"
-H "accept: application/json"

Ответ (200)
{ "message": "Promotion deleted" }

Ошибка (404)
{ "error": "Promotion not found" }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####24. Получить список пользователей (Admin)
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/users
"
-H "accept: application/json"

Ответ (200)
[
{ "email": "test@example.com
" },
{ "email": "user2@example.com
" }
]

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }

####25. Получить бизнес-статистику (Admin)
Запрос
curl -X GET "https://virtserver.swaggerhub.com/IRINAMACIAKA_1/Train_Booking_API/1.0.0/api/admin/statistics
"
-H "accept: application/json"

Ответ (200)
{ "totalSales": 15200, "totalUsers": 340 }

Ошибка (401)
{ "error": "Unauthorized" }

Ошибка (500)
{ "error": "Internal server error" }