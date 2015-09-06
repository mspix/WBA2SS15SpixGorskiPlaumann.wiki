# Anleitung zu Nutzung von Cinefox

## Übersicht

Cinefox ist eine Webapplikation zur Erstellung von Terminvorschlägen für Kinobesuche.
Eine Absprachemöglichkeit soll auf einfachem Wege schnell erstellt und zur Verfügung stehen können.
Im Folgenden finden Sie Hinweise zur Einrichtung der Applikation und eine Anleitung zur Nutzung dieser für Windows.

#### Hinweise zur Einrichtung

Nachdem das Projekt geklont oder via Zip-Datei gedownloadet wurde,
fehlen noch notwendige Ordner und Dateien. Diese müssen selbst nachgeladen bzw. eingefügt werden.

##### Fehlende Ordner/Dateien:

* node_modules -> "package.json" nutzen
* Modifizierte "connection_breaker.js" -> einfügen in "dienstnutzer\node_modules\redis"
* Modifizierte "index.js" -> einfügen in "dienstnutzer\node_modules\redis"

Die fehlenden Dateien erhalten Sie im Ordner "Cinefox\Einzufügende Dateien".

Die Datenbanken "dump.rdb" liegen in "Cinefox\Dienstanbieter" und in "Cinefox\Dienstnutzer" und enthalten bereits Testdaten.

#### Anleitung zur Nutzung
1. Starten Sie im Ordner "Cinefox\dienstanbieter\redis_dienstanbieter" mit einem Command-Tool/einer Shell den Redis-Server. Beachten Sie dabei, dass die config-Datei angegeben wird:
`redis-server.exe redis.windows.conf`

2. Wechseln Sie nun in den Ordner "Cinefox\dienstanbieter" und starten den Dienstanbieter mit dem Befehl:
`node dienstanbieter.js`

3. Starten Sie den Redis-Server für den Dienstnutzer mit dem gleichen Befehl wie in Punkt 1 im Ordner "Cinefox\redis_dienstnutzer"

4. Wechseln Sie nun in den Ordner "Cinefox\dienstnutzer" und starten den Dienstnutzer mit dem Befehl:
`node dienstanbieter.js`

5. Sie können nun in einem Browser die Startseite der Applikation aufrufen.
Geben Sie dazu `http://localhost:1338` in die Adressleiste ein.

6. Oberhalb der roten Anzeigefläche befindet sich das Menü. Beginnen Sie mit einem Menüpunkt Ihrer Wahl.








