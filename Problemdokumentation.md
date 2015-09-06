##Problemdokumentation

Eine große Herausforderung stellte, schon zu Anfang, die Konzeptionierung des Datenmodells dar. Unsere Web-Applikation soll es dem Nutzer ermöglichen, so flexibel wie möglich an den Task der Vorschlag-Erstellung herangehen können. So soll es ihm/ihr gestattet sein, selbst die Reihenfolge der Parameter (Zeit, Ort, Film) wählen zu können. Die jeweils nachfolgenden werden dementsprechend gefiltert und so ergeben sich Abhängigkeiten und verschiedene Fallbeispiele, welche durch unsere Anwendunslogik abgedeckt werden müssen. Wir haben uns dafür entschieden für jeden der drei Parameter eine Listenressource zu implementieren. Es stand die Frage im Raum, ob es nicht besser sei die Spielpläne, welche die zeitliche Komponente in sich kapseln soll, in die Datenstruktur des Kinos einzubetten, um so eine hierachisierte Verschachtelung zu erreichen. Es wurde sich aber dagegen entschieden, da eine größtmögliche Unabhängigkeit der Daten in Bezug auf ihre jeweiligen Parameter realisiert werden sollte. Ziel war es die Abfragen zu minimieren und Overhead zu vermeiden und dabei die angesprochene Flexibilität bei der Bearbeitung der Vorschläge zu erhalten. Das war zumindest die theoretische Annahme und in der Umsetzung schwerer als gedacht.

Erst in der praktischen Umsetzungs Phase fiel auf, dass ein Priorisierungs-system unabdingbar für die Umsetzung der dynamischen Abhängigkeiten ist und das die Reihenfolge der Wahl der Parameter auch eine entscheidende Rolle spielt, wenn man dem Nutzer die richtigen Ergebnisse präsentieren möchte. Je nachdem, welche Auswahl zuerst getroffen wird, werden Prioritäten von 0-2 vergeben und entsprechend dieser Wahl von links nach rechts angeordnet und in farbigen Abstufungen makiert werden.

Diese Anordnung war das Ergebnis auf die Frage, wie man es dem Nutzer erkenntlich machen und verdeutlichen kann, dass die Reihenfolge seiner Auswahl, sich auf die Abhängigkeiten und darauf folgenden Auswahlmöglichkeiten auswirkt. So sind Anwendungslogik und Darstellung in diesem Fall stärker verknüpft.


Um eine flexiblere und akkuratere Abfrage der Ressourcen zu gestalten, wurde eine queryFilter-Funktion erstellt, welche bei jedem GET auf eine der vorhanden Ressourcen ausgelöst wird. Diese Funktion ermöglicht es gezielt nur die Anfrangen des queries herauszufiltern, welche auch mit Werten belegt sind. Sie ist universell einsetzbar und verhindert Overhead beim Datenaustausch zwischen Dienstnutzer und Dienstanbieter.


Zunächst war das Handling der Routen auf den Dienstanbieter von großer Bedeutung. Die angelegten Routen, funktionierten, mit dem Rest-Client angesprochen, reibungslos. Jedoch bereitete die Contenttype Negotiation zwischen Dienstnutzer und -anbieter Probleme. Diese konnten dann mit wachsenden Erfahrungsschatz, aber behoben werden.  

Bis zu einem bestimmten Zeitpunkt war es ausreichend mit statischem Html bzw. Ejs zu arbeiten. Aber als das dynamische Suchen und darstellen von Daten wichtig wurde, mussten wir jquery und ajax hinzuziehen um dies zu bewältigen. Es stand auch die Verwendung von AngularJS im Raum, welches wir aber Einarbeitungszeit benötigt und es musste zwischen vertrauten jQuery und unbekannten Framework abgewogen werden und so entschieden wir uns dafür weiterhin jQuery zu benutzen. 


-viele Dinge auf Simulation, keine Authentifizierung, kein Login
Das Layout ist nur rudimentär per eigenem CSS gestylt. Vielmehr übernimmt Bootstrap mit seinen Grundeinstellungen das Styling. 

Einige Elemente der Applikation sind nur provisorisch und zu Simulations-zwecke verbaut und umgesetzt. So fehlt ein richtiger Login für die Nutzer bzw. eine Authentifizierung des Webservices.