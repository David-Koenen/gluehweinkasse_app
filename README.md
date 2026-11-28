# Glühweinkasse

Kassen-App für den Glühweinstand. Läuft im Browser auf Handy und Tablet, auch offline, und lässt sich zum Homescreen hinzufügen. Keine Anmeldung, keine Daten im Internet: alles bleibt auf dem Gerät.

- Große Kacheln für alle Getränke, „+ Schuss“-Aufpreis, „Pfand zurück“
- Rückgängig, Summenseite mit Rückgeld (Schnellbeträge oder „Anderer Betrag“)
- Historie der letzten Bestellungen (wird nach 48 Stunden automatisch gelöscht)

## Admin-Modus

Oben rechts auf ⚙︎ tippen und die PIN eingeben (Start-PIN **1111**). Die Kasse wechselt dann in den Bearbeiten-Modus, man sieht also direkt die Startseite:

- Kachel antippen: Symbol, Name, Preis, Art und Farbe ändern oder die Kachel löschen
- Am Griff ⠿ ziehen: Kachel verschieben
- ✕ auf der Kachel: löschen (zweimal tippen)
- „+ Kachel hinzufügen“: neues Getränk
- „Pfand zurück“ ist eine normale Kachel: antippen ändert den Pfand-Betrag, ziehen verschiebt sie, gelöscht kommt sie über „+ Kachel“ (Art „Pfand zurück“) zurück
- „App & PIN“: Name, Untertitel und Logo der App, PIN ändern, Export/Import, Zurücksetzen
- „Fertig“: zurück zur normalen Kasse

## Mehrere Stände

Für mehrere Stände mit eigenen Preisen: Im Bearbeiten-Modus in der Auswahl neben dem App-Namen „+ Neuer Stand …“ wählen. Der neue Stand übernimmt auf Wunsch die Kacheln des aktuellen Stands und hat danach eigene Kacheln, Preise und eigenen Pfand. Über „✎ … bearbeiten“ in derselben Auswahl lässt sich der Stand umbenennen, verschieben oder löschen.

Sobald es mehr als einen Stand gibt, erscheint neben dem App-Namen eine Auswahl (Dropdown) für den Stand. Jedes Gerät merkt sich seinen Stand. Die Historie zeigt bei jeder Bestellung den Stand und die Tagessumme für den aktuellen Stand und alle Stände.

## Hell / Dunkel

Der Knopf ☾ / ☀︎ oben schaltet zwischen hellem und dunklem Modus um. Ohne Auswahl folgt die App der Einstellung des Handys.

Die Einstellungen werden nur auf dem jeweiligen Gerät gespeichert (localStorage). PIN vergessen: Website-Daten der App im Browser löschen, dann gilt wieder 1111 und die Standard-Getränke.

Hinweis: Das Symbol auf dem Homescreen wird beim Hinzufügen festgelegt. Wer das Logo ändert, fügt die App danach neu zum Homescreen hinzu.

## Entwicklung

Nach einer Änderung an den Dateien in `sw.js` die Versionsnummer in `CACHE` erhöhen, damit Handys die neue Version laden.
