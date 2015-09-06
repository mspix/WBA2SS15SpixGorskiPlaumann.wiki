#Dienstnutzer


###Anwendungslogik:

Die Anwendungslogik des Dienstnutzers steuert das Erstellen eines Vorschlages und die Datenhaltung speichert diese, sowie Informationen zu den Usern.
Bei der Erstellung eines Vorschlages wählt der Nutzer selbst den Einstiegspunkt anhand einer der drei Komponenten. Die Parameter die er in die Felder einträgt filtern die Liste der gesamten Einträge der respektiven Listenressourcen. Währenddessen sind die zwei anderen Felder ausgegraut. Hat sich der Nutzer für eine Auswahlmöglichkeiten entschieden, so werden diese wieder anwählbar. Die interne Logik hat nun bereits eine Priorität vergeben und die Reihenfolge gespeichert. Die gewählte Komponente wandert ganz nach links und erhält einen dunklen Rot-Ton. Je nachdem was als erstes gewählt worden ist, bekommt der Nutzer in den zwei verbliebenen Feldern Optionen angezeigt, welche schon gefiltert sind, entsprechend der ersten Auswahl. So kann der Nutzer nach der Wahl eines Kinos nur die Filme sehen, welche auch tatsächlich in dem Kino gezeigt werden. So kann nach belieben bis zur Auswahl der dritten Komponente gewählt werden, je nach Abhängigkeit, des zuvor ausgewählten Elements. Mit jeder Auswahl (Feld in der Komponente wird blau hinterlegt) grenzt er die Auswahlmöglichkeiten der andern Komponenten ein und kann sich somit ein Vorschlag erstellen. Der Vorschlag ist die Aggregation der aus Selektion der Komponenten entnommenen Informationen. Er wird vom Nutzer gespeichert und kann, anderen Nutzern die mit Ihm/Ihr befreundet sind, zugänglich gemacht werden. Dies wird über Faye realisiert. Dieser Vorschlage wird in der Datenband auf dem Dienstnutzer. (siehe Anleitung)  


###Präsentationslogik:

Die Präsentationslogik ist eng mit der Anwendungslogik verküpft, was auch architekturellen Aspekten eher kritisch zu sehen ist. Jedoch veranschaulicht die Präsentationslogik, das Priorisierungs-system, was intern die Abhängigkeiten verwaltet und zeigt dem Nutzer seine momentanen Optionen an, bzw. lässt ihn erahnen, welche weiteren Schritte er unternehmen kann und was seine Auswahl bewirkt. Z.B. zeigt das Abnehmen der Intensität der roten Farbe an, dass seine Möglichkeiten eine Auswahl zu treffen ausgedünnt wird, je weiter er im Auswahlprozess vorranschreitet.


###Asynchronität:

Es werden zwar viele Ajax Calls vom Dienstanbieter aus auf den Dienstnutzer ausgeführt, doch diese sind größtenteils synchron. Es kam zu Problemen mit zu spät nachladenden Daten, welche sich nicht mit .when().then()-Verkettung lösen ließen. (Siehe Problemdokumentation)



###Funtionalitäten, die aus zeitlichen Gründen nicht umgesetzt werden konnten:

Die User-Implementiertung ist noch ausbaufähig und eine Authentifizierung wäre wünschenswert.