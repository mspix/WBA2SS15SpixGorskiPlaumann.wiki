#Service

###Ressourcen und Vorüberlegungen

Die Ressourcen des zur Verfügung stehenden Services sind der Ressourcen-Listings zu entnehmen.

Grundlage für das Anlegen der Ressourcen ist die Domäne Freizeitgestaltung, im speziellen, der Verabredung zugemeinsamen Kinogängen. Dabei sind drei Komponenten herauszukristalisieren, welche im Webservice abstrahiert werden. Zum einen der örtliche Faktor (Stadt, bzw. Kino), der zeitliche Faktor (welcher Tag? welche Zeit?) und zum anderen welchen Film möchte der Nutzer sehen. Aus diesen Komponenten, mit ihren verschiedenen Parametern, kann der Nutzer einen Vorschlag (bzw. Proposal) erstellen und ihn mit anderen teilen.


###Alternativen:

Es kam zur Überlegung nur zwei Hauptkomponenten zu führen und die zeitliche Komponente in den Kinos zu verkapseln, bzw. hierachisch einzubetten. Kinos und Filme sollten aber weitestgehend voneinander getrennt und die Spielpläne als Bindeglied zur Verfügung stehen


###Anwendungslogik:

Es wurde ein queryFilter implementiert, welcher die http-Get Anfragen optimiert und universell auf alle Ressourcen anwendbar ist.



###Datenhaltung;

Jede Ressource ist eine Listenressource, welche in der Redis-Datenbank festgehalten wird. Darin befinden sich alle Objekte im Json-Format und können durch ansprechen der definierter Keys referenziert werden. Durch Redis vorgegeben, ist die Datenbank nicht-relational. 


###Dinge die aus Zeitmangel nicht umgesetzt werden konnten:

Die geplante Anwendungslogik konnte aus Zeit-Gründen nicht mehr umgesetzt werden: 
Es soll dem Cinemaoperator möglich sein, sich Filme nach Beliebtheit und Bewertung sortieren zu können. Welche Filme werden häufig in Vorschlägen festgehalten. Auch sollte es eine Möglichkeit geben evtl. Reservierungen zu verarbeiten.