# Glühweinkasse

Kassen-App für den Glühweinstand. Läuft im Browser auf Handy und Tablet, auch offline, und lässt sich zum Homescreen hinzufügen. Keine Anmeldung, keine Daten im Internet: alles bleibt auf dem Gerät.

- Große Kacheln für alle Getränke, „+ Schuss“-Aufpreis, „Pfand zurück“
- Rückgängig, Summenseite mit Rückgeld (Schnellbeträge oder „Anderer Betrag“)
- Historie der letzten Bestellungen (wird nach 48 Stunden automatisch gelöscht)

## Admin-Modus

Oben rechts auf ⚙︎ tippen und die PIN eingeben (Start-PIN **1111**). Dort lässt sich alles einstellen:

- Name, Untertitel und Logo der App (Bild wird quadratisch zugeschnitten)
- Getränke hinzufügen, löschen, umbenennen, sortieren; Symbol, Preis, Art und Farbe je Kachel
- Pfand-Betrag und die Kachel „Pfand zurück“ (an/aus, Farbe)
- PIN ändern
- Einstellungen als Datei exportieren und auf einem anderen Gerät importieren

Die Einstellungen werden nur auf dem jeweiligen Gerät gespeichert (localStorage). PIN vergessen: Website-Daten der App im Browser löschen, dann gilt wieder 1111 und die Standard-Getränke.

Hinweis: Das Symbol auf dem Homescreen wird beim Hinzufügen festgelegt. Wer das Logo ändert, fügt die App danach neu zum Homescreen hinzu.

## Entwicklung

Nach einer Änderung an den Dateien in `sw.js` die Versionsnummer in `CACHE` erhöhen, damit Handys die neue Version laden.
