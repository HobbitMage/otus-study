```mermaid
C4Container
    title Container diagram API системы бронирования
    Person_Ext(agent,"Агент","")
	System_Ext(website,"Вебсайт")
	
	Container_Boundary(api, "API системы бронирования") {
		Container(web,"Web","nginx")
		Container(sgi,"ASGI","Daphne")
		Container(logic,"Логика","Django")
		ContainerDb(db,"БД","PostgreSQL")
	}
	
	Rel(agent,web,"HTTPS")
	Rel(website,web,"HTTPS")
	Rel(web,sgi,"HTTP")
	Rel(sgi,logic,"")
	Rel(logic,db,"SQL")

```
БД включена в контейнер API, т.к. полностью связана с API и выделять владельца с контрактом нецелесообразно на данном этапе жизненного цикла системы.