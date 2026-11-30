# Glühweinkasse

Kassen-App für den Glühweinstand. Läuft im Browser auf Handy und Tablet, auch offline, und lässt sich zum Homescreen hinzufügen. Keine Anmeldung, keine Daten im Internet: alles bleibt auf dem Gerät.

- Große Kacheln für alle Getränke, „+ Schuss“-Aufpreis, „Pfand zurück“
- „Alles löschen“ ohne Rückfrage (mit ↶ zurückholen), Rückgängig, Summenseite mit Rückgeld (Schnellbeträge oder „Anderer Betrag“)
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

## Lizenz, Demo und Mitarbeiter-Link

Eine Adresse für viele Kunden: Ohne Lizenzcode läuft die App als **Demo** (normale Kasse mit Beispiel-Getränken, Bearbeiten gesperrt). Mit Lizenzcode wird der Admin-Modus freigeschaltet.

- **Freischalten:** Kunde öffnet seinen Freischalt-Link (`…/#lizenz=CODE`) oder tippt auf ⚙︎ und fügt den Code ein. Danach ⚙︎ und Start-PIN 1111.
- **Mitarbeiter-Link:** Im Bearbeiten-Modus „📲 An Mitarbeiter“ (oder unter „App & PIN“). Die App packt Name, Logo, Kacheln, Preise und Pfand des aktuellen Stands in einen Link `…/#stand=…` und zeigt ihn als QR-Code. Wer ihn öffnet, hat sofort diese Kasse, ohne PIN und ohne Bearbeiten. Der Link wird beim Öffnen auf dem Gerät gespeichert (eigener Speicher `gwk.staff.v1`, die eigenen Einstellungen bleiben unberührt). Nach Preisänderungen einen neuen Link schicken. Bei langen Links mit Logo enthält der QR-Code die Kasse ohne Logo.
- **Auf eigenes Gerät übertragen** (Handy + Laptop): Unter „App & PIN“ → „💻 Auf anderes Gerät übertragen“. Link/QR `…/#geraet=…` enthält Lizenz, alle Stände, Einstellungen und Logo sowie eine Prüfsumme der PIN. Auf dem anderen Gerät öffnen, PIN eingeben, fertig: Lizenz, PIN und Einstellungen sind dort gleich, die Historie bleibt. Keine automatische Synchronisierung: nach Änderungen erneut übertragen. Der Link gibt Admin-Rechte und ist nur für den Kunden selbst.
- **Schutz gegen Datenverlust:** Die App bittet den Browser, die Daten dauerhaft zu behalten (`navigator.storage.persist`). Im Admin-Modus erscheint „Zum Home-Bildschirm hinzufügen“, solange die App im Browser läuft (iPhone: Anleitung über Teilen; Android/Chrome: Installieren-Knopf). Auf dem iPhone steht im Admin-Modus der Übertragungs-Link in der Adresse, damit das Home-Bildschirm-Symbol die Einstellungen mitnimmt (einmal PIN eingeben). Nach Änderungen erinnert ein Hinweis „Änderungen sichern“ daran, den Übertragungs-Link an sich selbst zu schicken: über das Teilen-Menü des Geräts (Mail, WhatsApp, Notizen …), wo es das nicht gibt über „Link kopieren“ oder „Per Mail an mich“. Der Link ist zugleich die Sicherung.
- **Stände je Lizenz:** Im Generator wird festgelegt, wie viele Stände der Kunde anlegen darf (1, 2, … oder beliebig viele). Ältere Codes ohne Angabe gelten für 1 Stand. Weitere Stände (z. B. aus einem Import) bleiben gespeichert, sind aber erst mit einer passenden Lizenz erreichbar. Beim ersten Freischalten auf einem Gerät startet die Kasse frisch mit nur „Stand 1“.
- **Codes erzeugen:** mit der Datei `lizenz-generator.html`. Sie enthält den geheimen Schlüssel und liegt deshalb **nicht** in diesem Repository. In der App steckt nur der öffentliche Schlüssel (`LIC_PUB` in `index.html`). Wer den Generator verliert, muss ein neues Schlüsselpaar erzeugen; dann werden alle alten Codes ungültig.
- **Wie sicher?** Codes sind digital signiert (ECDSA P-256) und lassen sich ohne den geheimen Schlüssel nicht fälschen. Die Prüfung läuft aber im Browser: Wer sich mit Webentwicklung auskennt, kann sie umgehen oder Inhalte eines Mitarbeiter-Links ändern. Für ehrliche Kunden reicht das, ein echter Kopierschutz geht ohne Server nicht.
- Codes können ein Ablaufdatum haben. Danach ist Bearbeiten gesperrt und Mitarbeiter-Links mit diesem Code öffnen nur noch die Demo.

Hinweis iPhone: Zum Homescreen hinzugefügte Web-Apps haben einen eigenen Speicher. Deshalb bleibt `#stand=…` bzw. `#lizenz=…` in der Adresse stehen, damit das Homescreen-Symbol die Kasse bzw. Lizenz mitnimmt. Einstellungen am besten erst in der Homescreen-App vornehmen.

## Hell / Dunkel

Der Knopf ☾ / ☀︎ oben schaltet zwischen hellem und dunklem Modus um. Ohne Auswahl folgt die App der Einstellung des Handys.

Die Einstellungen werden nur auf dem jeweiligen Gerät gespeichert (localStorage). PIN vergessen: Website-Daten der App im Browser löschen, dann gilt wieder 1111 und die Standard-Getränke.

Hinweis: Das Symbol auf dem Homescreen wird beim Hinzufügen festgelegt. Wer das Logo ändert, fügt die App danach neu zum Homescreen hinzu.

## Entwicklung

Nach einer Änderung an den Dateien in `sw.js` die Versionsnummer in `CACHE` erhöhen, damit Handys die neue Version laden.
