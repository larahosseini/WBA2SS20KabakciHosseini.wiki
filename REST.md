Ressource | Methode | Semantik
--- | --- | ---
/user | POST | Anlegen eines Benutzers
/restaurant | GET | Listet alle Restaurants auf
/restaurant/filter | GET | Filtert die gewünschten Restaurants nach Kategorie
/location | GET
/user/{userID} | GET | Zurückgeben von Informationen über Benutzer
/user/{userID} | PUT | Aktualisiere Benutzer
/restaurant/{rating} | GET | Listet alle Restaurants nach Bewertung
/restaurant/{location} | GET | Listet alle Restaurants nach Standort
/restaurant/{priceperformance} | GET | Listet alle Restaurants nach Preisleistung
/restaurant/{kitchen} | GET | Listet alle Restaurants nach Küche
/user/restaurant/{restaurantID} | GET | Bestimmte Restaurantkette aufrufen
/user/{userID}/favorite | POST | Vorlieben Angabe
/user/{userID} | DELETE | Löschen eines Benutzer