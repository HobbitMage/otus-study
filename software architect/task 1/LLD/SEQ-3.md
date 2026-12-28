[[UC-3]]
```mermaid
sequenceDiagram
actor client as Клиент
actor client1 as Клиент 2
participant website as Вебсайт
participant api as API
participant db@{ "type" : "database" } as ДБ

client->>website: Заполняет дату заселения и дату отъезда
website-->>website: validateDates()
opt Даты не соответствуют условиям проверок
	website-->>client: ошибки при указании дат <br />текст ошибок
end

website->>api: getRooms($startDate,$endDate)
api->>db: getRooms($startDate,$endDate)
db->>api: resultset (roomType, roomTypeCost)
api->>website: json([roomType,roomTypeCost])
alt Нет свободных номеров
	website-->>client: на указанные даты свободных номеров нет, выберите другие даты
else Есть свободные номера
	website->>client: список доступных категорий номеров и их цен
end

opt Параллельное бронирование
	client1->>website: Заполняет даты 
	website->>api: getRooms($startDate,$endDate)
	api->>db: getRooms($startDate,$endDate)
	db->>api: resultset (roomType, roomTypeCost)
	api->>website: json([roomType,roomTypeCost])
	website->>client1: список доступных категорий номеров и их цен
end

client->>website: кликает по одной из категорий

website->>client: в области описания отображаются данные по выбранной категории, макет uc-3-3

client->>website: забронировать
website->>api: bookRoom($startDate,$endDate,$roomType,$session_id)
api->>db: createBooking(type=temp,startDate,endDate,roomType,session_id) <br />используя SELECT ... FOR UPDATE;
db->>api: result($booking_id)
opt DB error
	api-->>website: json(result = no_room)
	website-->>client: ошибка сайта, попробуйте позже или обратитесь в ТП
end
alt Нет свободных номеров
	api-->>website: json(result = no_room)
	website-->>client: Ошибка бронирования, нет свободных номеров <br />Измените даты или попробуйте позже
else
	api->>website: json(result = sucess)
	website->>client: вместо кнопки Забронировать отображается форма ввода клиентских данных, макет uc-3-6
end

opt Параллельное бронирование
	client1->>website: кликает по одной из категорий
	website->>client1: в области описания отображаются данные по выбранной категории, макет uc-3-3
	client1->>website: забронировать
	website->>api: bookRoom($startDate,$endDate,$roomType,$session_id)
	api->>db: createBooking(type=temp,startDate,endDate,roomType,session_id) <br />используя SELECT ... FOR UPDATE;
	db->>api: result([])
	api-->>website: json(result = no_room)
	website-->>client1: Ошибка бронирования, нет свободных номеров <br />Измените даты или попробуйте позже
end

client->>website: вводит данные клиента
website-->>website: validateClient()
opt Ошибка вводимых данных
	website-->>client: Ошибки данных клиента: $error_text
end
website->>api: getClient($clientData,$session_id)
api->>db: getClient($clientData,$session_id)
db->>api: result($client_id)
api->>db: confirm($booking_id,$client_id,$duration)
alt
	db-->>api: result(ERR_NO_BOOKING)
	critical повторное бронирование
	api-->>db: createBooking(type=temp,startDate,endDate,roomType,session_id)
	option
		db-->>api: result(ERR_NO_BOOKING)
		api-->>website: json(result = no_room)
		website-->>client: Ошибка бронирования, нет свободных номеров <br />Измените даты или попробуйте позже
	option 
		db-->>api: result($booking_id)
		api-->>db: confirm($booking_id,$client_id,$duration)
	end
else
	db->>api: result(sucess)
	api->>website: json(result = sucess)
	website->>client: вместо формы ввода клиентских данных, отображается подтверждение, срок действия бронирования, ссылка на оплату, макет uc-3-9
end
```
