## Cinefox Rest-Spezifikation (W.I.P.)

|  Ressource  |  Methode  |  Semantik  |  content-type (req)  |  content-type (res)  |
|-------------|-----------|------------|----------------------|----------------------|
|  filme      |  POST  | Anlegen eines Filmes (in der Listenresource) |  application/json  |  text/plain  |
|  filme      |  GET  | Bereitstellung aller Filme (als Listenresource) |  text/plain  |  application/json  |
|  filme/{id}   |  GET  | Bereitstellung des referenzierten Filmes | text/plain | application/json |
|  filme/{id}   |  PUT  | Aktualisieren eines Filmes in der Filmliste | application/json | text/plain |
|  filme/{id}   |  DELETE  | Löschen eines Filmes aus der Filmliste | application/json | text/plain |
|  kinos      |  POST  | Anlegen eines Kinos (in der Listenresource) |  application/json  |  text/plain  |
|  kinos      |  GET  | Bereitstellung aller Kinos (als Listenresource) |  text/plain  |  application/json  |
|  kinos/{id}  |  GET  | Bereitstellung des referenzierten Kinos | text/plain | application/json |
|  kinos/{id}   |  PUT  | Aktualisieren eines Kinos in der Kinoliste | application/json | text/plain |
|  kinos/{id}   |  DELETE  | Löschen eines Kinos aus der Kinoliste | application/json | text/plain |
|  users      |  POST  | Anlegen eines Users (in der Listenresource) |  application/json  |  text/plain  |
|  users      |  GET  | Bereitstellung aller Users (als Listenresource) |  text/plain  |  application/json  |
|  users/{id}   |  GET  | Bereitstellung des referenzierten Users | text/plain | application/json |
|  users/{id}   |  PUT  | Aktualisieren eines Users in der Userliste | application/json | text/plain |
|  users/{id}   |  DELETE  | Löschen eines Users aus der Userliste | application/json | text/plain |

