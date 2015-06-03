## Cinefox Rest-Spezifikation (W.I.P.)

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
|  spielplaene      |  POST  | Anlegen eines Spielplans (in der Listenresource) |  application/json  |  text/plain  |
|  spielplaene      |  GET  | Bereitstellung aller Spielpläne (als Listenresource) |  text/plain  |  application/json  |
|  spielplaene      |  PUT  | Nicht anwendbar | --- | --- |
|  spielplaene      |  DELETE  | Nicht anwendbar | --- | --- |
|  spielplaene/{id}  |  POST  | Nicht anwendbar | --- | --- |
|  spielplaene/{id}   |  GET  | Bereitstellung des referenzierten Spielplans | text/plain | application/json |
|  spielplaene/{id}   |  PUT  | Aktualisieren eines Spielplans in der Spielplanliste | application/json | text/plain |
|  spielplaene/{id}   |  DELETE  | Löschen eines Spielplans aus der Spielplanliste | application/json | text/plain |

