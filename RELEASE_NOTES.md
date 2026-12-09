# Release Notes

## Unreleased

---

## v2.6.1 - 2026-12-09

### CRM-Fehler werden angezeigt
- Können die Institute aus dem Zoho CRM nicht geladen werden, zeigt die App unter „Institutsname“ jetzt den Grund an, z. B. ungültige Zugangsdaten oder keine Verbindung. Mit „Erneut laden“ lässt sich die Liste neu holen.
- Solange die Institute nicht geladen sind, erscheint beim Institutsnamen kein irreführendes „Neu“ mehr.
- Ist kein CRM-Zugang eingetragen, weist die App darauf hin.


## v2.6.0 - 2026-10-23

### Schüler zu bestehenden Klassen hinzufügen
- In den Modi „Aktualisieren“ und „Aktualisieren & Neu anlegen“ gibt es jetzt auch bei Klassen mit Schülern den Stift neben der Platzzahl: Dort trägst du ein, wie viele **neue** Schüler in diese Klasse kommen (z. B. 2)
- Die neuen Schüler werden fortlaufend nummeriert (z. B. …-student-034 und -035) und in dieselbe Klasse eingeschrieben – keine zusätzliche Klasse mehr nötig
- Bestehende Konten und Passwörter bleiben unverändert; die Matrix zeigt z. B. „33 + 2 Pl.“
- In Excel und PDF stehen die neuen Schüler im Blatt ihrer Klasse; bestehende Klassen tragen dort jetzt ihren Moodle-Namen statt „Klasse-01“ usw.


## v2.5.0 - 2026-10-20

### Schülerzahl im CRM
- Beim Einschreiben schreibt die App jetzt die Zahl der Schüler in den Abschluss im Zoho CRM: **Schüler neu** (in diesem Lauf neu angelegte Konten) und **Schüler gesamt** (alle Schüler dieses Laufs, auch bestehende Konten)
- Trainer werden dabei nicht mitgezählt
- Damit zeigt das CRM-Dashboard, wie viele Schüler pro Monat und pro Schule dazukommen
- Die Zahl steht zusätzlich in der Beschreibung des Abschlusses


## v2.4.0 - 2026-10-17

### Passwort per E-Mail von Moodle (Bestellliste)
- Neuer Schalter unter „Bestellliste (Marktplatz)“: **Passwort von Moodle per E-Mail**
- Ist er an, erzeugt Moodle für jedes neue Konto selbst ein Passwort und schickt es an die E-Mail-Adresse aus der Bestellung
- In Excel und PDF steht dann statt des Passworts „per E-Mail von Moodle“
- Bereits bestehende Konten behalten ihr Passwort und bekommen keine Mail
- Nur bei der Bestellliste verfügbar – bei anonymen Klassenlisten gibt es keine echten E-Mail-Adressen


## v2.3.2 - 2026-10-15

### Einschreibedauer
- Neue Standard-Einschreibedauer: **320 Tage**. Mit dem Update wird sie einmalig für alle auf 320 gesetzt; wer danach unter Settings → Klassen → „Standard-Einschreibedauer“ einen anderen Wert einträgt, behält ihn
- Für einzelne Einschreibungen lässt sich die Dauer wie bisher direkt im Feld „Dauer (Tage)“ ändern


## v2.3.1 - 2026-10-06

### Passwörter
- Die App enthält keine voreingestellten Passwörter mehr. Wer bisher feste Passwörter für Schüler und Trainer verwendet, behält sie – sie werden aus den eigenen Einstellungen übernommen
- Bei einer Neuinstallation sind automatische Passwörter (eines pro Konto) voreingestellt; feste Passwörter lassen sich in den Einstellungen weiterhin eintragen
- Ist „Automatisch“ aus und kein Passwort eingetragen, weist die App beim Erzeugen der Liste darauf hin


## v2.3.0 - 2026-10-02

### Diagnose-Protokoll bleibt erhalten
- Das Protokoll wird jetzt gespeichert und übersteht das Schließen der App — es enthält die letzten 14 Tage (höchstens 3000 Einträge)
- Jeder App-Start ist als Trennzeile mit Version markiert, jeder Eintrag hat Datum und Uhrzeit
- Neuer Knopf „Leeren“ (Settings → Backend → Diagnose-Protokoll)
- Passwörter, Tokens und E-Mail-Adressen werden wie bisher vor dem Speichern unkenntlich gemacht

### Kleinigkeiten
- Hilfetext zum Modus „Aktualisieren“ korrigiert: Passwörter bleiben dabei unverändert


## v2.2.3 - 2026-10-01

### Einschreibedauer
- Standard-Einschreibedauer ist jetzt **340 Tage** (Schulen). Wer noch den alten Standard von 180 Tagen eingestellt hatte, wird einmalig automatisch umgestellt; selbst gewählte andere Werte bleiben erhalten


## v2.2.2 - 2026-09-29

### Zugangsdaten-Excel
- Kursnamen sind wieder als Link zum Kurs hinterlegt (in 2.2.0 irrtümlich entfernt — die Gast-Ansicht kam vom aktivierten Gastzugang im Kurs, nicht vom Link)


## v2.2.1 - 2026-09-29

### Zugangsdaten-Excel
- Alle Zeilen 20 hoch — auch Leerzeilen der Übersicht und Zeilen, die Lehrkräfte selbst ergänzen (Standard-Zeilenhöhe der Blätter = 20)


## v2.2.0 - 2026-09-28

### Zugangsdaten-Excel nach neuer Vorlage
- Dateiname `Zugangsdaten-{Institut}_{Jahr}.xlsx`
- Spalten `Zugang` (Link) · `Anmeldename` · `Passwort` · `Name Schüler:in` · `Kurs 01…`; Kursnummern passen blattübergreifend zur Übersicht
- **Kurszellen ohne Link** — die Kurslinks führten ohne Anmeldung als Gast zum Produkt
- Formatierung: Rahmen, Zeilenhöhe 20, zentriert, jede zweite Zeile grau; Übersicht mit Kursliste und Erläuterungen
- Excel-Export über `exceljs` statt `xlsx` (SheetJS CE schreibt keine Zellformate)

### Bestellliste vom Marktplatz importieren
- Neuer Knopf „Bestellliste importieren (.csv)“: Klassen aus `grades`, Trainer aus `LehrerIn`, Klarnamen statt anonymer Konten
- Anmeldename und E-Mail = E-Mail aus der Bestellung; bPK wird nicht übernommen
- Prüf-Dialog vor der Übernahme: mehrfach vorkommende oder ungültige E-Mails werden nicht angelegt, sondern aufgelistet
- Bestehende Konten werden wiederverwendet und behalten ihr Passwort — Excel/PDF zeigen dann „bestehendes Konto – bisheriges Passwort“ statt eines ungültigen neuen Passworts (betrifft auch den Aktualisieren-Modus)

### Diagnose-Protokoll
- Neuer Bereich „Diagnose-Protokoll“: Warnungen und Fehler (inkl. Moodles Originalmeldung) kopieren oder speichern und an den Support schicken; Passwörter, Tokens und E-Mails werden vorher entfernt
- Fehlgeschlagene Einschreibungen zeigen jetzt Moodles Begründung statt „Bitte Moodle-Berechtigungen und Kurs-IDs prüfen“

### Sicherheit
- **Content-Security-Policy aktiviert** — bisher lief der Webview ohne CSP; jetzt sind Inline-Skripte und `eval` blockiert
- **`http_post_json` auf Power-Automate-Hosts begrenzt** — der Command nahm bisher jede beliebige URL entgegen
- **Passwörter aus `crypto.getRandomValues`** statt `Math.random()`, Mischen per Fisher-Yates — Initialkennwörter sind nicht mehr vorhersagbar
- Zoho-Token und Moodle-Antworten werden nicht mehr in die Konsole geloggt
- `npm ci` statt `npm install` im Release-Workflow — Builds nutzen exakt die Versionen aus dem Lockfile
- jsPDF auf 4.2.1 und DOMPurify auf 3.4.13 aktualisiert (bekannte Schwachstellen)
- Ungenutzten `greet`-Command aus dem Tauri-Backend entfernt


## v2.0.0 - 2026-03-19

### Aktualisieren-Modus
- **Klassen aus Moodle laden** — bestehende Klassen eines Instituts werden direkt aus Moodle geladen (Gruppen + Mitglieder)
- **Kombiniert-Modus „Aktualisieren & Neu anlegen"** — bestehende Klassen aktualisieren und neue Klassen anlegen in einem einzigen Durchlauf
- Drei-Button-Toggle für den Einschreibe-Modus: prominenter Haupt-Button + zwei kleinere Buttons mit Tooltips
- Trainer werden von der Mitgliederanzahl subtrahiert (korrekte Schüler-Zählung im Klassenpool)
- Standardmäßig keine Klassen vorausgewählt — bewusste Auswahl durch Nutzer

### Klassenübersicht-Popup
- Neues „Klassenübersicht"-Modal zeigt pro Klasse: Name, Mitgliederzahl, Auswahlstatus
- Abschnitt „Bereits eingeschrieben": zeigt bestehende Kurs-Einschreibungen (blau = im Pool, grau = nicht im Pool)
- Abschnitt „Neu zugewiesen": zusätzliche Matrix-Zuweisungen in grün

### Matrix-Verbesserungen
- **Auto-Spalten**: Wenn eine Klasse ausgewählt wird, erscheinen ihre bestehenden Kurs-Einschreibungen automatisch als Spalten in der Matrix (RefreshCw-Icon)
- **Auto-Pool-Befüllung**: Beim Laden der Klassen werden fehlende Kurs-Einschreibungen automatisch in freie Pool-Slots eingetragen; `courseSlotCount` wird bei Bedarf erhöht
- Nur ausgewählte Klassen erscheinen in der Matrix (kein Dimmen — vollständiges Ausblenden)
- Klassen-/Kurs-Zähler oben rechts zeigt nur aktive/sichtbare Einträge
- Trennzeile zwischen bestehenden und neuen Klassen im Kombiniert-Modus

### Kurspool & Einstellungen
- **Neuer Tab „Kurse"** in den Einstellungen: Toggle zwischen Excel-Liste (Power Automate) und Moodle direkt
- Excel-Modus: Vorschau aller gecachten Kurse mit Tag, Name, Shorthand
- Moodle-Modus: Katalog-Browser zum gezielten Auswählen welche Kurse in der Matrix erscheinen
- **CORS-Fix**: Kursabruf via Power Automate nutzt jetzt einen Rust-Command (umgeht CORS komplett, funktioniert mit beliebigen URLs)
- Fix: Leere `courseApiUrl` verursachte 404-Fehler auf localhost — Guard eingebaut

### Sicherheit & Persistenz
- Hardcodierte API-Tokens aus Standardkonfiguration entfernt (bestehende Installationen behalten ihre gespeicherten Werte)
- `courseApiUrl` und `sharepointUrl` werden jetzt korrekt gespeichert und beim Neustart wiederhergestellt

### UI-Bereinigung
- Institutübersicht in der Seitenleiste wiederhergestellt (nur wenn Zoho konfiguriert)
- Kursübersicht und Institutübersicht aus der Hauptansicht entfernt (nur noch in Einstellungen)

### Bugfixes
- Fix: Klassen-Offset (`cNum` → `cLabel`) für korrekte Gruppenermittlung in Moodle
- Fix: `classRows`-Initialisierungsreihenfolge in `activeMatrixCourses` behoben
- Fix: Externe API-IDs (Power Automate) vs. numerische Moodle-IDs korrekt unterschieden (RefreshCw-Icon war nie sichtbar)
- Umlaute im Institutsnamen werden automatisch ausgeschrieben (ä→ae, ö→oe, ü→ue, ß→ss)

---

## v1.5.0 - 2026-03-16

- feat: **Neu-anlegen-Modus** — vor der Generierung werden bestehende Moodle-Accounts abgefragt; neue Schüler/Trainer/Klassen werden fortlaufend ab der höchsten existierenden Nummer angelegt (kein Überschreiben)
- feat: **Bleistift-Button** in der Kurs-Matrix zum individuellen Anpassen der Schülerzahl pro Klasse; rotes X zum Zurücksetzen des Custom-Wertes
- feat: **Kurspool** aus dem Backend-Tab in den Anpassungen-Tab verschoben, Beta-Tag entfernt
- fix: Kurs-Anzahl (courseSlotCount) in der Organisation-Sektion wiederhergestellt
- fix: Neue Trainer im Neu-anlegen-Modus werden nur in Gruppen des eigenen Instituts eingeschrieben
- fix: Klassen-Offset wird aus allen aktiven Kursen ermittelt (nicht nur dem ersten)
- fix: Custom-Klassengrößen werden nicht mehr dauerhaft gespeichert (nur Session-gültig)
- chore: Anpassungen-Tab vor Backend-Tab; Reihenfolge im Tab: Kurspool → Tag-Farben → Akzentfarben

## v1.2.0 - 2026-03-16

- feat: Moodle Kursübersicht
- feat: Moodle Kurskatalog-Browser in Einstellungen (Beta)
- fix: Ordner-Name

## v1.0.0 - 2026-03-10

- feat: Zoho CRM Einbindung (Account-Suche, automatische Anlage mit "Institut"-Tag, Abschluss/Deal nach Einschreibung)
- feat: Kurs-Tags mit farbiger Anzeige im Dropdown und Kursübersicht
- feat: Anpassbare Akzentfarben und manuelle Tag-Farb-Zuweisung
- feat: Moodle-Einschreibung mit Fortschrittsbalken und Ergebnis-Popup
- feat: Chronologischer Upload-Ablauf (Moodle → SharePoint → Zoho) mit Abbruch bei Fehler
- feat: Standard-Einschreibedauer in den Einstellungen konfigurierbar
- feat: Bestätigung bei ungewöhnlichen Eingabewerten
- fix: Robustheit und Fehlerbehandlung verbessert

---

## v0.9.0 - 2026-03-09
- feat: Direkter Moodle-Upload

## v0.7.0 - 2026-03-09
- feat: Excel-Export

## v0.6.0 - 2026-03-09
- feat: SharePoint-Export; Power-Automate-Link konfigurierbar; PDF-Verbesserungen

## v0.3.0 - 2026-02-22
- feat: QR-Code für Schüler; automatische Passwortgenerierung; Offline-Cache; Window-State

## v0.2.0 - 2025-12-01
- feat: Auto-Updater; UI-Verbesserungen

## v0.1.6 - 2025-11-01
- Erstes stabiles Release
