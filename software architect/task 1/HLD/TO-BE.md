```mermaid
C4Context
	title Контекстная диаграмма Отель Калифорния. Управление бронированием
	
	Person_Ext(customer,"Клиент","")
	Person_Ext(agent,"Агент","")
	Person_Ext(customer_local,"Постоялец","Приехал заселяться")
	
	Enterprise_Boundary(hotel,"Отель Калифорния") {
		Person(admin,"Администратор","Заселение постояльцев")
		
		System_Boundary(booking,"Система бронирования") {
			System(website,"Веб-сайт","")

			System(api,"API","")
		}
	}
	System_Ext(payment,"Платёжный провайдер","Контрагент")

	Rel(customer,website,"Заходит на сайт","Бронирование номера")
	Rel(customer_local,admin,"Приехал в отель","Заселение")
	Rel(agent,api,"Интеграция API","Управление бронированиями")
	Rel(admin,website,"Использует","Административный раздел сайта")
	Rel(website,api,"Интеграция API","Управление бронированиями")
	Rel(api,payment,"Управление оплатами","HTTPS/RestAPI")
```
```mermaid
C4Context
	title Легенда Отель Калифорния. Управление бронированием
	
	Person(person,"Внутренняя персона","Работники")
	
	Person_Ext(person_ext,"Внешняя персона","Клиенты, работники контрагентов, акционеры")
	
	System(system,"ИС","ИС бронирования номеров")
	
	System_Ext(system_ext,"Внешняя система")

```
