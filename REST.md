Ressource | Methode | Semantik
--- | --- | ---
/api/restaurants | GET | Listet alle Restaurants auf
/api/restaurants?name=losteria | GET | Alle Restaurants mit diesem Namen werden angezeigt
/api/restaurants?kitchen_styles.style=italienisch | GET | Alle Restaurants mit der Italienischen Küche werden ausgegeben
/api/restaurants?adress.city=hannover | GET | Alle Restaurants am Standort Hannover werden ausgegeben
/api/restaurants?adress.street=.. | GET | Alle Restaurants auf dieser Straße werden ausgegeben
/api/restaurants?adress.postal_code=30559 | GET | Alle Restaurants mit der PLZ werden ausgegeben
/api/restaurants?adress.street=&adress.city= .. | GET | Alle Restaurants mit der Straße und der PLZ werden ausgegeben

/api/restaurant/ID | GET | Filtert die gewünschten Restaurants nach ID
/api/restaurants | POST | Erstellen eines neuen Restaurants
/api/resutaurants/ID | PATCH | Restaurant updaten
/api/restaurants/ID | DELETE | Löscht Restaurant



## HTTP Verben
Code | Bedeutung
--- | ---
200 | OK
201 | CREATED
404 | NOT FOUND
500 | ERROR
