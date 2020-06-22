Ressource | Methode | Semantik
--- | --- | ---
/api/restaurants | GET | Listet alle Restaurants auf
/api/restaurants?name=losteria | GET | Alle Restaurants mit diesem Namen werden angezeigt
/api/restaurants?kitchen_styles.style=italienisch | GET | Alle Restaurants mit der Italienischen Küche werden ausgegeben
/api/restaurants?adress.city=hannover | GET | Alle Restaurants am Standort Hannover werden ausgegeben
/api/restaurants?adress.street=.. | GET | Alle Restaurants auf dieser Straße werden ausgegeben
/api/restaurants?adress.zipcode=30559 | GET | Alle Restaurants mit der PLZ werden ausgegeben
/api/restaurants?adress.street=&adress.city= .. | GET | Alle Restaurants mit der Straße und der PLZ werden ausgegeben
/api/restaurants?name=&city= .. | GET | Alle Restaurants mit dem Namen in der Stadt werden ausgegeben
/api/restaurants?kitchen_styles=&city=.. | GET | Alle Restaurants in der Stadt mit dem Küchenstil werden ausgegeben
/api/restaurants?kitchen_styles=&name= .. | GET | Alle Restaurants mit dem Küchenstil und den Namen werden ausgegeben
/api/restaurants?adress.postal_code=&kitchen_styles=.. | GET | Alle Restaurants in dieser PLZ mit dem Küchenstil werden ausgegeben
/api/restaurant/ID | GET | Filtert die gewünschten Restaurants nach ID
/api/restaurants | POST | Erstellen eines neuen Restaurants
/api/restaurants/ID/name | PUT | Restaurant Namen updaten
/api/restaurants/ID/kitchen | PUT | Küche eines Restaurants updaten
/api/restaurants/ID/address | PUT | Adresse eines Restaurants updaten
/api/restaurants/ID/events | POST | Ein neues Event für ein Restaurant wird erstellt
/api/restaurants/ID/events | GET | Liste aller Events von diesem Restaurant werden angezeigt 
/api/restaurants/ID | DELETE | Löscht Restaurant
/api/users | GET | Liste aller User 
/api/users/ID | GET | Filtert die Users nach ID
/api/users?username=... | GET | Suche User nach Namen
/api/users/ID/locations?lat=..&lon=... | GET | liefert zwei Listen zurück, eine Liste mit Restaurants die in der Nähe sind (Koordinaten) & eine die in der Nähe sind und nach den Favoriten des Benutzers gefiltert werden
/api/users/userID/recommendations?lat=..&lon=... | GET | Gebookmarkete Liste wird zufällig aus der Nähe des Benutzers wiedergegeben
/api/users | POST | Erstellen eines neuen Users, Benutzername darf nicht zweimal existieren
/api/users/ID | DELETE | Lösche User nach ID
/api/users/ID/username | PUT |Benutzernamen updaten
/api/users/userID/visitations/restaurantID | POST | Restaurant als besucht markieren
/api/users/userID/bookmarks/restaurantID| POST | Restaurant als gebookmarked markieren
/api/users/userID/bookmarks/restaurantID| DELETE | Restaurant löschen aus dem bookmarks
/api/users/userID/statistics | GET | Statistik des Benutzers auflisten
/api/events?name=.. | GET | Listet alle Events mit dem Namen auf
/api/events/ID | GET | Gibt ein spezielles Event mit der ID zurück




## HTTP Verben
Code | Bedeutung
--- | ---
200 | OK
201 | CREATED
404 | NOT FOUND
500 | ERROR
