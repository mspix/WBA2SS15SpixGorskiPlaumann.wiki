#### TO-DO: 
* Ressourcen erweitern um weitere Eigenschaften
* REST-Spezifikation überarbeiten, dabei mögliche Queries eintragen
* Erarbeiten: Welche Queries sind möglich?
* Suchfunktionen implementieren
* Use cases formulieren
* Implementierung einer Sortierfunktion



**Problemstellungen:**
- Ressourcen miteinander verlinken => Referenzen in den JSON-Objekten nutzen, um nach Abruf des Objekts aus der Datenbank, das Objekt anderen Objekten zuordnen zu können.
- Wie Queries behandeln bei Verschachtelungen innerhalb der Eigenschaften einer Ressource?
- Queries eher weniger gut für Autocompletion in der Suche geeignet (Workaround: Mehrere GETs für jede Zeicheneingabe?)
- Anzeigen freier Sitzplätze benötigt eigene Ressource?

**Fehlt noch:**
- Reservierungsmöglichkeit
- Anzahl der freien und gesamten Sitzplätze anzeigen
- Bei Reservierung => Anzahl der Sitzplätze aktualisieren


_Um Overhead zu vermeiden, werden nur abgefragte Daten/Suchergebnisse übersendet._


Wenn von einer Liste ausgewählt wird, alle aktuellen Filme der Datenbank anzeigen?
_=> Satzweise (50 Ergebnisse pro Seite)?_

Alphabetische Ordnung oder zeitliche Abfolge (neuesten zuerst) 
_=> Implementierung einer Sortierfunktion_

#### Anfängliche Notizen

Liste verfügbarer Filme (JSON-Datei) (Menge der Ressource als Ressource)
/filme/

Kinoeigenschaften:
- Name
- Adresse (Entfernung anzeigen?)				
- Anzahl, Größe und Ausstattung der Kinosäle
- Snack-Angebot						
- Filmangebot und deren Spielzeiten				
- Öffnungszeiten						
- Parkplätze							
- Bewertung							
- Reservierungshotline						

Filmeigenschaften:
- Titel
- Erscheinungsdatum
- Genre
- Regie
- Bewertung/IMDB-Link
- Trailer
- Thumbnail
- Filmbeschreibung
- Dauer
- Spielzeit
- Spielwoche

Post-it: 
- User
- Film 
- Datum/Zeit/Dauer (evtl Verweis auf Film Ressource) 
- Bewertung
- evtl. Kommentar	

Idee: 	“Post-it” zum Festhalten von möglich Kombination 
Favouriten Sternchen 
zusätzlich Kommentare möglich 

Nice to have: Umfragefunktion zu den Post-its


**Tutorial links:**

http://codeforgeek.com/2014/06/express-nodejs-tutorial/

https://netzleben.com/2013/12/node-js-eine-einfuehrung-fuer-anfaenger-teil1/

http://netzleben.com/2014/08/node-js-eine-einfuehrung-fuer-anfaenger-teil-2/

http://nodeguide.com/beginner.html

http://cwbuecheler.com/web/tutorials/2014/restful-web-app-node-express-mongodb/
