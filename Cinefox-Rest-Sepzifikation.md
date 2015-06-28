## Cinefox Rest-Spezifikation (W.I.P.)

**Identifizieren der Ressourcen**

 Aus den ersten Überlegungen sind zwei Ressourcen hervorgegangen, welche von unserem Webservice zur Verfügung gestellt werden müssen. Zum einen eine Kollektion an Filmen, welche über eine Listenressource „filme“ modelliert wird und zum anderen eine Kollektion an Kinos, welche über eine Listenressource „kinos“ modelliert wird. 
Die Auflistung aller Ressourcen-Objekte einer Listenressource sind über get adressierbar.
Einzelne Ressourcen-Objekte sind anhand einer ID aus ihrer respektiven Listenressource unique identifizierbar und können mit dem entsprechenden Parameter direkt angesprochen werden. Hinzu kam dann Listenressource „Spielplaene“, welche die Möglichkeit gibt „Verbindungen“ zwischen Kinos und Filme zu schaffen und sie bestimmten Tagen und Tageszeitpunkten innerhalb einer Kalenderwoche zuzuordnen. Ein Spielplan-Objekt referenziert jeweils ein Filmobjekt und ein Kinoobjekt aus den angelegten Ressourcen.

**REST-Spezifikation**

|  Ressource  |  Methode  |  Semantik  |  content-type (req)  |  content-type (res)  |
|-------------|-----------|------------|----------------------|----------------------|
|  filme      |  POST  | Anlegen eines Filmes (in der Listenresource) |  application/json  |  text/plain  |
|  filme      |  GET  | Bereitstellung aller Filme (als Listenresource) |  text/plain  |  application/json  |
|  filme      |  PUT  | Nicht anwendbar | --- | --- |
|  filme      |  DELETE | Nicht anwendbar | --- | --- |
|  filme/{id}   |  POST  | Nicht anwendbar | --- | --- |
|  filme/{id}   |  GET  | Bereitstellung des referenzierten Filmes | text/plain | application/json |
|  filme/{id}   |  PUT  | Aktualisieren eines Filmes in der Filmliste | application/json | text/plain |
|  filme/{id}   |  DELETE  | Löschen eines Filmes aus der Filmliste | application/json | text/plain |
|  kinos      |  POST  | Anlegen eines Kinos (in der Listenresource) |  application/json  |  text/plain  |
|  kinos      |  GET  | Bereitstellung aller Kinos (als Listenresource) |  text/plain  |  application/json  |
|  kinos      |  PUT  | Nicht anwendbar | --- | --- |
|  kinos      |  DELETE  | Nicht anwendbar | --- | --- |
|  kinos/{id}  |  POST  | Nicht anwendbar | --- | --- |
|  kinos/{id}  |  GET  | Bereitstellung des referenzierten Kinos | text/plain | application/json |
|  kinos/{id}   |  PUT  | Aktualisieren eines Kinos in der Kinoliste | application/json | text/plain |
|  kinos/{id}   |  DELETE  | Löschen eines Kinos aus der Kinoliste | application/json | text/plain |
|  users      |  POST  | Anlegen eines Users (in der Listenresource) |  application/json  |  text/plain  |
|  users      |  GET  | Bereitstellung aller Users (als Listenresource) |  text/plain  |  application/json  |
|  users      |  PUT  | Nicht anwendbar | --- | --- |
|  users      |  DELETE  | Nicht anwendbar | --- | --- |
|  users/{id}  |  POST  | Nicht anwendbar | --- | --- |
|  users/{id}   |  GET  | Bereitstellung des referenzierten Users | text/plain | application/json |
|  users/{id}   |  PUT  | Aktualisieren eines Users in der Userliste | application/json | text/plain |
|  users/{id}   |  DELETE  | Löschen eines Users aus der Userliste | application/json | text/plain |
|  kinos/spielplaene      |  POST  | Anlegen eines Spielplans (in der Listenresource) |  application/json  |  text/plain  |
|  kinos/spielplaene      |  GET  | Bereitstellung aller Spielpläne (als Listenresource) |  text/plain  |  application/json  |
|  kinos/spielplaene      |  PUT  | Nicht anwendbar | --- | --- |
|  kinos/spielplaene      |  DELETE  | Nicht anwendbar | --- | --- |
|  kinos/spielplaene/{id}  |  POST  | Nicht anwendbar | --- | --- |
|  kinos/spielplaene/{id}   |  GET  | Bereitstellung des referenzierten Spielplans | text/plain | application/json |
|  kinos/spielplaene/{id}   |  PUT  | Aktualisieren eines Spielplans in der Spielplanliste | application/json | text/plain |
|  kinos/spielplaene/{id}   |  DELETE  | Löschen eines Spielplans aus der Spielplanliste | application/json | text/plain |

Queries auf die Listen-Ressourcen **users**, **kinos**, **filme** und **kinos/spielplaene** können auf jede Eigenschaft der enthaltenen JSON-Objekte der genannten Listen-Ressource versendet werden.


