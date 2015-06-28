Fokus Dienstnutzer-Perspektive 

**Use-case** Finden eines Kinos
         **actor** Dienstnutzer(primary), Dienstanbieter
               **precondition** 
                   Dem Dienstnutzer muss der Port des Dienstanbieters bekannt sein 

	       **mainflow **
                   Die Dienstnutzer nimmt die Suchparameter des Clients                    
                   entgegen und stellt daraufhin das Query zum Filtern der Suchergebnisse zusammen, welches dem                                                                                                                                                                                                                                                                                                                                                   Dienstanbieter übergeben werden soll. Dazu führt der Dienstnutzer eine get-Anfrage auf die Listenressource                     “/kinos” des Dienstanbieters aus und übergibt das Query via Request. Das Ergenis der Filterung wird dem                Dienstnutzer als JSON übergeben und in ein Array gewandelt. Der Dienstnutzer gibt es über ein ejs-Template aus, welches eine Seite dynamisch generiert und dem Client zur Ansicht liefert.

                **postcondition -**

                **exceptional flow**
	            Werden dem Dienstanbieter keine Parameter bei der 
                    Suchanfrage übergeben, wird eine Fehlermeldung generiert 
                    welche dem Client darauf hinweist seine Suchanfrage zu 
                    spezifizieren und dies im ejs-Template ausgegeben
		
		**postcondition -**

**end** Finden eines Kinos



Fokus User-Perspektive

| USE CASE # 1 ||	Finden eines Kinos   |
|-------------------|----|------------------------|
| **Goal in Context** || Finden eines Kinos über die Suchleiste und Filteroptionen |
| **Scope & Level** || Dienstnutzer, Primary Task |
| **Preconditions** || Der User ist möglicherweise nicht eingeloggt, kennt keinen Kinonamen, hat keine Anhaltspunkte bis auf evtl. den Ort und die Zeit (Öffnungszeiten beachten) |
| **Success End Condition** || erhalten eines oder mehrerer zutreffender Suchergebnisse |
| **Failed End Condition** || es wird kein zutreffendes Kino gefunden und die Suche wird abgebrochen |
| **Primary, Secondary Actors** || Benutzer des Dienstnutzers |
| **Trigger** || Der Benutzer hat die Absicht möglicherweise einen Film mit Freunden/Bekannten im Kino sehen zu wollen und weiß noch nicht, welches Kino am geeignetesten waere. |
| **DESCRIPTION** | **Step** | **Action** |
|| 1 | 	Benutzer wählt die Suchleiste aus |
|| 2 | 	Benutzer spezifiziert Stichworte für die Suche und benennt optional Geltungsbereiche für die Stichworte (/Filterparameter) sowie optional weitere Bedingungen |
|| 3 | 	Benutzer aktiviert Suchanfrage |
|| 4 |	Benutzer begutachtet die sich dynamisch	aufbauende Menge von Suchergebnissen |
|| 5 |	Benutzer wählt sequentiell in Frage kommende Ergebnisse zur Inspektion aus |
|| 6 |	Benutzer beendet die Suche |
| **SUBVARIATIONS** || **Branching Action** |
|| 2a |	Benutzer gibt eine Bedingung an, bspw. dass Karten reservierbar sein sollen |
|| 6a |	Benutzer loggt sich gegebenenfalls ein, wählt Kino/s zur Absprache aus und beendet im Anschluss die Suche |



| USE CASE # 2 ||	Finden eines Kinos in Kombination mit einem Zeitpunkt und einem Film   |
|-------------------|----|------------------------|
| **Goal in Context** || Finden eines Kinos in Kombination mit einem Zeitpunkt und einem Film über die  Suchleiste und Filteroptionen |
| **Scope & Level** || Dienstnutzer, Primary Task |
| **Preconditions** || Der User ist möglicherweise nicht eingeloggt, weiß noch nicht in welches Kino und in welchen Film, hat keine Anhaltspunkte bis auf evtl. den Ort und die Zeit (Öffnungszeiten beachten) |
| **Success End Condition** || erhalten eines oder mehrerer zutreffender Suchergebnisse |
| **Failed End Condition** || es wird kein zutreffendes Kino und zutreffender Film zu einem evtl. gegebenen Zeitpunkt gefunden und die Suche wird abgebrochen |
| **Primary, Secondary Actors** || Benutzer des Dienstnutzers |
| **Trigger** || Der Benutzer hat die Absicht möglicherweise einen Film mit Freunden/Bekannten im Kino sehen zu wollen und weiß noch nicht, welches Kino und welcher Film am geeignetesten wäre. Der Zeitpunkt kann auch noch unbestimmt sein. |
| **DESCRIPTION** | **Step** | **Action** |
|| 1 | 	Benutzer wählt die Suchleiste aus |
|| 2 | 	Benutzer spezifiziert Stichworte für die Suche und benennt optional Geltungsbereiche für die Stichworte (/Filterparameter) sowie optional weitere Bedingungen |
|| 3 | 	Benutzer aktiviert Suchanfrage |
|| 4 |	Benutzer begutachtet die sich dynamisch	aufbauende Menge von Suchergebnissen |
|| 5 |	Benutzer wählt sequentiell in Frage kommende Ergebnisse zur Inspektion aus |
|| 6 |	Benutzer beendet die Suche |
| **SUBVARIATIONS** || **Branching Action** |
|| 2a |	Benutzer gibt eine Bedingung an, bspw. dass Karten reservierbar sein sollen |
|| 6a |	Benutzer loggt sich gegebenenfalls ein, wählt Kino/s zur Absprache aus und beendet im Anschluss die Suche |



| USE CASE # 3 || Bereitstellen einer Auswahl an Möglichkeiten von Kinos in Kombination mit Film und Zeitpunkt zur Absprache   |
|-------------------|----|------------------------|
| **Goal in Context** || Bereitstellen und Aufbereitung einer Auswahl an Möglichkeiten von Kinos in Kombination mit Film und Zeitpunkt zur Absprache mit Freunden/Familie/Bekannten |
| **Scope & Level** || Dienstnutzer, Primary Task |
| **Preconditions** || Der User ist eingeloggt, hat eines oder mehrere Ergebnisse einer vorherigen Suche zur Absprache ausgewählt |
| **Success End Condition** || Eine Ressource zur Absprache über Kino, Film und Zeitpunkt ist angelegt und freigegeben zum Austausch/ zur Absprache |
| **Failed End Condition** || die Absprache Ressource wurde nicht freigegeben und/oder gespeichert |
| **Primary, Secondary Actors** || Benutzer des Dienstnutzers |
| **Trigger** || Der Benutzer möchte aus den Suchergebnissen einer vorherigen Suche, einige oder alle Suchergebnisse zur Absprache bereitstellen |
| **DESCRIPTION** | **Step** | **Action** |
|| 1 | 	Benutzer wählt, während die Suchergebnisse markiert sind, die Funktion „Zur Absprache hinzufügen“ aus |
|| 2 | 	Benutzer begutachtet in einer Übersicht die zur Absprache stehenden Entitäten und fügt eine Frist und evtl. Notizen hinzu |
|| 3 | 	Benutzer gibt an, ob Absprache im Nachhinein von anderen Benutzern editiert werden darf und welche Rechte sie diesbezüglich haben |
|| 4 |	Benutzer gibt an, ob die Freigabe über eine URL und/oder angeben einer E-mail-Adresse und/oder angeben eines oder mehrerer Usernamen erfolgt |
|| 5 |	Benutzer bestätigt seine Angaben |
|| 6 |	Benutzer hat die Absprache-Ressource gespeichert und freigegeben |
| **SUBVARIATIONS** || **Branching Action** |
|| 2a |	Benutzer begutachtet in einer Übersicht die zur Absprache stehenden Entitäten und kehrt zu Step 1 zurück, um weitere Suchergebnisse auszuwählen (vornehmen einer Korrektur) |
|| 5a |	Benutzer gibt zusätzlich an, die Absprache-Ressource (optional nur) als Entwurf zu speichern und bestätigt seine Angaben |
|| 6a |	Benutzer hat die Absprache-Ressource als Entwurf gespeichert und nicht freigegeben |