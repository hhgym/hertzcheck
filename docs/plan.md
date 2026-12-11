# Bauplan hertzcheck

Dieser Plan zerlegt die Stufen aus dem [Konzept](konzept.md) in kleine Arbeitspakete (AP).
Jedes Paket ist so geschnitten, dass es in einer Sitzung fertig wird, einzeln getestet werden
kann und danach etwas Sichtbares oder Prüfbares übrig bleibt.

## So wird der Plan benutzt

- Ein Arbeitspaket = ein Branch = ein Pull Request.
- Jedes Paket hat ein Ziel und eine Zeile **Fertig, wenn**. Das ist der Test bzw. die Prüfung,
  die bestanden sein muss, bevor der PR gemergt wird.
- Stufen haben keine Termine. Eine Stufe beginnt erst, wenn die vorige erprobt ist (siehe Konzept).
- Vor Stufe 1 müssen die Fragen in [offene-fragen.md](offene-fragen.md) entschieden sein.
- Erledigte Pakete werden hier abgehakt: `- [x]`.
- Ändert sich der Plan, wird diese Datei im selben PR angepasst.

Abkürzungen: **TN** = Teilnehmende, **LK** = Lehrkraft, **TL** = Testleitung, **SL** = Schulleitung.

---

## Stufe 0: Grundgerüst

Ziel: Ein leeres, aber sauber aufgesetztes Laravel-Projekt, das lokal läuft und automatisch getestet wird.
Noch keine Fachlogik.

- [ ] **0.1 Laravel-Projekt anlegen**
  Laravel installieren (ohne Docker, ohne Sail), Pest als Testframework, `.env.example` gepflegt.
  *Fertig, wenn:* `php artisan test` läuft grün mit dem Beispieltest; `README.md` beschreibt die lokale Installation in wenigen Schritten.
- [ ] **0.2 Datenbank festlegen**
  Gewählte Datenbank (siehe offene Fragen) für Entwicklung, für Tests SQLite im Speicher oder dieselbe DB.
  *Fertig, wenn:* `php artisan migrate:fresh` läuft durch; Tests laufen gegen die Test-DB.
- [ ] **0.3 Code-Stil und statische Prüfung**
  Laravel Pint (Code-Stil) und Larastan (statische Analyse, niedrige Stufe zum Start).
  *Fertig, wenn:* `./vendor/bin/pint --test` und `./vendor/bin/phpstan analyse` laufen ohne Fehler.
- [ ] **0.4 Automatische Prüfung bei GitHub (CI)**
  GitHub Actions: Tests, Pint, Larastan bei jedem Push und PR.
  *Fertig, wenn:* Ein PR zeigt grüne Häkchen; ein absichtlich kaputter Test macht ihn rot.
- [ ] **0.5 Sprache und Zeitzone**
  `APP_LOCALE=de`, Zeitzone `Europe/Berlin`, deutsche Validierungsmeldungen.
  *Fertig, wenn:* Ein Test prüft, dass eine Validierungsmeldung auf Deutsch kommt.
- [ ] **0.6 Testdaten-Generator (Fake-Daten)**
  Factories und Seeder, die nur erfundene Namen erzeugen (Faker `de_DE`).
  *Fertig, wenn:* `php artisan db:seed` erzeugt Beispielkonten, Beispielaufgaben folgen in Stufe 1.

## Stufe 1: Prototyp

Ziel laut Konzept: Aufgabenpool und Testdurchführung mit wenigen Aufgabentypen, von Kindern auf
PC, Tablet und Handy erprobt. Nur Testdaten, keine echten Schülerdaten.

### 1A Konten, Rollen, Anmeldung

- [ ] **1.1 Filament-Verwaltung einrichten**
  Filament-Panel unter `/verwaltung`, Anmeldung nur für Schulpersonal.
  *Fertig, wenn:* Test: Gast wird auf Login umgeleitet; angemeldete LK sieht das Dashboard.
- [ ] **1.2 Rollen und Rechte**
  Paket `spatie/laravel-permission`; Rollen Administration, Testleitung, Lehrkraft, Schulleitung.
  Rechte als Policies.
  *Fertig, wenn:* Je Rolle ein Test, was sie darf und was nicht (z. B. LK sieht keine Rangliste).
- [ ] **1.3 Zweiter Faktor**
  Zwei-Faktor-Anmeldung (TOTP) für alle Schulkonten, Pflicht ab dem zweiten Login.
  *Fertig, wenn:* Test: Ohne bestätigten zweiten Faktor ist kein Zugriff auf die Verwaltung möglich.
- [ ] **1.4 Benutzerverwaltung**
  Administration legt Konten an, vergibt Rollen, sperrt Konten.
  *Fertig, wenn:* Test: Nur Administration kann Konten anlegen; gesperrtes Konto kann sich nicht anmelden.

### 1B Aufgabenpool

- [ ] **1.5 Stammdaten**
  Tabellen für Fach, Klassenstufe, Themengebiet, Kompetenz; in Filament pflegbar.
  *Fertig, wenn:* Tests für Anlegen/Bearbeiten; Seeder legt Mathe, Physik, Chemie, Biologie an.
- [ ] **1.6 Aufgabe als Datensatz**
  Modell `Aufgabe` mit allen Angaben aus dem Konzept: Fach, Klassenstufe, Themengebiet, Kompetenz,
  Schwierigkeit, Punkte, Richtzeit, Lösung, Bewertungsregel, Auswertungsart, Version.
  Aufgabentyp-spezifische Daten als JSON-Feld.
  *Fertig, wenn:* Migration + Factory + Tests für Pflichtfelder.
- [ ] **1.7 Versionierung**
  Eine Aufgabe, die schon in einem freigegebenen Test steckt, wird nicht überschrieben, sondern als
  neue Version gespeichert.
  *Fertig, wenn:* Test: Änderung an benutzter Aufgabe erzeugt Version 2, Test behält Version 1.
- [ ] **1.8 Formeln anzeigen (KaTeX)**
  LaTeX in Aufgabentexten wird mit KaTeX dargestellt, in der Vorschau in Filament und im Test.
  *Fertig, wenn:* Browsertest oder Snapshot: `$\frac{1}{2}$` erscheint als Bruch.
- [ ] **1.9 Aufgabentyp-Baustein: Schnittstelle**
  Gemeinsame Schnittstelle für Aufgabentypen: Formular in Filament, Anzeige im Test, Eingabe,
  Bewertungsregel. Registrierung neuer Typen ohne Änderung bestehender Typen.
  *Fertig, wenn:* Ein Dummy-Typ lässt sich registrieren; Test prüft die Schnittstelle.
- [ ] **1.10 Typ Multiple Choice** (einfach und mehrfach)
  *Fertig, wenn:* Bewertungstests: richtig, falsch, teilweise richtig (falls Teilpunkte), leer.
- [ ] **1.11 Typ Zahl mit Toleranz**
  Dezimalkomma und -punkt, absolute oder relative Toleranz.
  *Fertig, wenn:* Bewertungstests: `0,5` = `0.5`; ob `1/2` erlaubt ist, legt die Regel fest; Grenzen der Toleranz, ungültige Eingabe.
- [ ] **1.12 Typ Zuordnung**
  *Fertig, wenn:* Bewertungstests: alle richtig, eine falsch, Teilpunkte nach Regel.
- [ ] **1.13 Aufgaben in Filament anlegen und Vorschau**
  LK legt Aufgabe an, sieht Vorschau wie im Test.
  *Fertig, wenn:* Test: LK kann eigene Aufgabe anlegen; Vorschau-Seite lädt.
- [ ] **1.14 Import/Export von Aufgaben**
  Export/Import als JSON-Datei, damit Aufgaben gesichert und geteilt werden können.
  *Fertig, wenn:* Test: Export → Import ergibt dieselbe Aufgabe.

### 1C Tests und Durchgänge

- [ ] **1.15 Test zusammenstellen**
  TL stellt Aufgaben (feste Reihenfolge) zu einem Test zusammen, je Klassenstufe und Fach.
  *Fertig, wenn:* Test: Gesamtpunkte und Richtzeit werden richtig summiert.
- [ ] **1.16 Vier-Augen-Prüfung und Freigabe**
  Ein Test braucht die Prüfung durch eine zweite LK, bevor er freigegeben wird; danach unveränderlich.
  *Fertig, wenn:* Test: Ersteller kann eigenen Test nicht selbst prüfen; freigegebener Test ist gesperrt.
- [ ] **1.17 Durchgang planen**
  Durchgang = Test + Zeitraum + Ort (Schule/zu Hause) + Dauer.
  *Fertig, wenn:* Test: Durchgang nur mit freigegebenem Test möglich.
- [ ] **1.18 Einmalcodes erzeugen**
  Codes pro Durchgang, gut lesbar (keine verwechselbaren Zeichen), als druckbare Liste.
  Die Zuordnung Code → Name liegt getrennt (siehe 1.19).
  *Fertig, wenn:* Tests: Codes eindeutig, ausreichend lang, ohne `0/O/1/l/I`; Code nur einmal nutzbar.
- [ ] **1.19 Namen getrennt speichern**
  Eigene Tabelle (bzw. eigene Datenbank, siehe offene Fragen) für Name ↔ Code. Antworten kennen nur den Code.
  Zugriff nur für berechtigte Rollen.
  *Fertig, wenn:* Test: Antworttabelle enthält keine Namensspalte; LK ohne Recht sieht keine Namen.
- [ ] **1.20 Nachteilsausgleich je Code**
  Zeitverlängerung (Prozent), größere Schrift, hoher Kontrast.
  *Fertig, wenn:* Test: Code mit +25 % bekommt 25 % mehr Zeit.

### 1D Testdurchführung (Oberfläche für Kinder)

- [ ] **1.21 Einstieg mit Code**
  Startseite: Code eingeben, Hinweise lesen, Test starten. Fehlversuche begrenzt.
  *Fertig, wenn:* Tests: gültiger Code startet, ungültiger nicht, nach X Fehlversuchen Sperre.
- [ ] **1.22 Testablauf**
  Eine Aufgabe pro Seite, vor/zurück, Übersicht, Restzeit, Abgabe mit Rückfrage.
  *Fertig, wenn:* Feature-Test: Test durchlaufen und abgeben; nach Zeitablauf automatische Abgabe.
- [ ] **1.23 Zwischenspeichern**
  Jede Antwort wird sofort gespeichert; nach Neuladen oder Gerätewechsel geht es an derselben Stelle weiter.
  *Fertig, wenn:* Test: Antwort speichern, Sitzung neu, Antwort ist noch da.
- [ ] **1.24 Formeleingabe (MathLive)**
  Eingabefeld für Zahlen/Terme mit Bildschirmtastatur auf Tablet und Handy.
  *Fertig, wenn:* Manuelle Prüfung auf PC, Tablet, Handy (Checkliste im PR).
- [ ] **1.25 Barrierefreiheit**
  Tastaturbedienung, große Schrift, hoher Kontrast, sinnvolle Beschriftungen.
  *Fertig, wenn:* Automatischer Check (z. B. axe) ohne schwere Fehler; Test komplett per Tastatur bedienbar.
- [ ] **1.26 Handy und Tablet**
  Darstellung auf kleinen Bildschirmen.
  *Fertig, wenn:* Browsertests mit Handy- und Tablet-Größe; manuelle Prüfung auf echten Geräten.

### 1E Auswertung (Grundstufe)

- [ ] **1.27 Automatische Auswertung**
  Nach Abgabe wertet jede Aufgabe ihre Antwort nach ihrer Bewertungsregel aus.
  *Fertig, wenn:* Test: Beispieltest mit bekannten Antworten ergibt bekannte Punktzahl.
- [ ] **1.28 Bewertungsprotokoll**
  Zu jeder Bewertung wird gespeichert: Punkte, welcher Baustein vorgeschlagen hat, wer bestätigt hat, wann.
  Jede Änderung wird protokolliert, nichts wird überschrieben.
  *Fertig, wenn:* Test: Punktänderung erzeugt Protokolleintrag mit alter und neuer Punktzahl.
- [ ] **1.29 Ergebnisübersicht für Testleitung**
  Punkte je Code und je Aufgabe, als Tabelle in Filament und als CSV-Export.
  *Fertig, wenn:* Test: LK ohne Recht sieht die Übersicht nicht.

### 1F Erprobung

- [ ] **1.30 Beispieltest mit 10–15 Aufgaben** (erfundene Inhalte oder eigene Aufgaben von Marcel)
- [ ] **1.31 Probelauf mit Kindern** auf PC, Tablet, Handy, mit Fake-Codes ohne Namen. Beobachtungen in `docs/erprobung/stufe-1.md`.
- [ ] **1.32 Lasttest** mit z. B. 150 gleichzeitigen Testläufen (Werkzeug: k6 oder ähnliches).
  *Fertig, wenn:* Antwortzeiten unter 1 s, keine verlorenen Antworten.

## Stufe 2: Pilot ohne Folgen

Ziel: Einsatz in eigenen Klassen, zur Beratung oder Kurszuordnung, nur regelbasierte Auswertung.
Ab hier eventuell echte Daten, deshalb zuerst Sicherheit und Datenschutz.

### 2A Betrieb und Sicherheit

- [ ] **2.1 Server einrichten** (ohne Docker): PHP-FPM, Webserver, Datenbank, HTTPS, Firewall.
  Schritt-für-Schritt-Anleitung in `docs/betrieb.md`.
  *Fertig, wenn:* Anleitung von einer zweiten Person nachvollzogen.
- [ ] **2.2 Deployment** per Skript (z. B. `git pull` + `composer install --no-dev` + `migrate`), mit Wartungsmodus.
  *Fertig, wenn:* Neue Version lässt sich mit einem Befehl einspielen und zurückrollen.
- [ ] **2.3 Sicherungen** verschlüsselt, täglich, Rücksicherung geübt.
  *Fertig, wenn:* Rücksicherung auf Testserver erfolgreich und dokumentiert.
- [ ] **2.4 Löschfristen**
  Daten eines Durchgangs werden nach Frist automatisch gelöscht (geplanter Befehl).
  *Fertig, wenn:* Test: Durchgang nach Frist → Namen und Antworten weg, anonyme Aufgabenstatistik bleibt.
- [ ] **2.5 Sicherheitsprüfung durch zweite Person** (Anmeldung, Rechte, Datenschutz), Ergebnis in `docs/pruefungen/`.
- [ ] **2.6 Zweite Person mit Administrationszugang** eingerichtet und eingewiesen.

### 2B Korrektur offener Antworten

- [ ] **2.7 Typ Freitext (Begründung)** mit Bewertungsraster.
  *Fertig, wenn:* Antwort landet in der Korrekturliste, nicht in der automatischen Wertung.
- [ ] **2.8 Korrekturansicht** ohne Namen, nach Aufgabe sortiert, mit Raster und Textbausteinen.
  *Fertig, wenn:* Test: Korrekturansicht enthält keine Namen; LK sieht nur zugewiesene Aufgaben.
- [ ] **2.9 Zweitkorrektur** bei Grenzfällen anfordern und durchführen.
  *Fertig, wenn:* Test: Zweitkorrektur durch dieselbe LK ist nicht möglich.
- [ ] **2.10 Automatische Bewertung überstimmen**: LK kann jede automatische Bewertung mit Begründung ändern (protokolliert).

### 2C Terme und Einheiten

- [ ] **2.11 Termprüfung durch Einsetzen (PHP)**
  Eigener, sicherer Parser für Schulterme (kein `eval`). Vergleich durch Einsetzen vieler Zufallswerte.
  *Fertig, wenn:* Bewertungstests mit Liste typischer Schülerterme (äquivalent, nicht äquivalent, Grenzfälle wie Division durch 0).
- [ ] **2.12 Geforderte Form prüfen** (z. B. vollständig gekürzt, ausmultipliziert) als getrennte Regel.
  *Fertig, wenn:* Bewertungstests: `2/4` ist gleichwertig zu `1/2`, aber nicht gekürzt.
- [ ] **2.13 Einheitentabelle**
  Eigene Tabelle (m, cm, km, s, min, h, g, kg, …), Umrechnung, Vorsätze.
  *Fertig, wenn:* Bewertungstests: `1,5 km` = `1500 m`; falsche Dimension wird erkannt.
- [ ] **2.14 Typ „Größe mit Einheit“** auf Basis von 2.11–2.13.
- [ ] **2.15 Unklare Fälle an LK**: Wenn der Zahlenvergleich nicht sicher entscheidet, geht die Antwort in die Korrekturliste.

### 2D Pilot

- [ ] **2.16 Elterninformation und Einwilligung** (Text mit Schulleitung/Datenschutz abgestimmt; nicht Teil des Codes).
- [ ] **2.17 Pilotdurchgang** in eigenen Klassen; Erfahrungen in `docs/erprobung/stufe-2.md`.

## Stufe 3: Berichte

- [ ] **3.1 Kompetenzprofil** je TN: Punkte je Themengebiet, mit Hinweis auf Unsicherheit bei wenigen Aufgaben.
  *Fertig, wenn:* Tests mit festen Beispieldaten; Hinweis erscheint unter einer festgelegten Aufgabenzahl.
- [ ] **3.2 Profilempfehlung nach offengelegten Schwellen**
  Schwellen sind im Test hinterlegt und sichtbar. Die Empfehlung ist ein Vorschlag, den eine LK freigeben muss.
  *Fertig, wenn:* Test: Ohne Freigabe durch LK wird keine Empfehlung angezeigt oder versendet.
- [ ] **3.3 Rangliste** nur für TL und SL.
  *Fertig, wenn:* Rechtetests für alle Rollen.
- [ ] **3.4 Entscheidungen festhalten** (SL): Entscheidung, Begründung, Person, Datum.
- [ ] **3.5 Elternbericht als PDF**, verständlich, ohne Rangplatz.
  *Fertig, wenn:* Test: PDF enthält keinen Rangplatz; manuelle Sichtprüfung.
- [ ] **3.6 Versand der Rückmeldung** erst nach Freigabe.
- [ ] **3.7 Aufgabenstatistik**: Lösungsquote (Schwierigkeit), Trennschärfe, Bearbeitungszeit.
  *Fertig, wenn:* Tests mit kleinem, von Hand nachgerechnetem Beispiel.
- [ ] **3.8 Einsichtnahme**: Antworten und Bewertungen eines TN mit Protokoll als PDF (für Anfechtungen).

## Stufe 4: Zugang von zu Hause

- [ ] **4.1 Elternregistrierung** mit E-Mail-Bestätigung (Double-Opt-in).
- [ ] **4.2 Einwilligung** digital einholen und mit Zeitpunkt und Textversion speichern.
  *Fertig, wenn:* Test: ohne Einwilligung kein Code.
- [ ] **4.3 Code per E-Mail**, Durchführung zu frei gewählter Zeit im Zeitraum.
- [ ] **4.4 Schutz vor Missbrauch**: Rate-Limits, Captcha ohne Tracking (z. B. eigenes oder datensparsames).
- [ ] **4.5 Zufallsauswahl nach Bauplan**: Test aus Aufgabengruppen gleicher Schwierigkeit zusammengestellt.
  *Fertig, wenn:* Test: Jeder Zufallstest erfüllt den Bauplan (Anzahl je Gebiet, Punkte).
- [ ] **4.6 Kennzeichnung „zu Hause, ohne Aufsicht“** an jedem Ergebnis; solche Ergebnisse können nicht aufnahmerelevant sein.
- [ ] **4.7 Typ Interaktiv (JSXGraph)**: z. B. Punkt setzen, Gerade ziehen, mit eigener Bewertungsregel.
  *Fertig, wenn:* Bewertungstests für die Regel; Handy-Prüfung oder Ausschluss auf Handys.

## Stufe 5: Aufnahmeeinsatz

Voraussetzung: rechtliche Punkte aus dem Konzept geklärt (Schulleitung, Schulaufsicht, Datenschutz).

- [ ] **5.1 Modus „aufnahmerelevant“** je Durchgang: nur beaufsichtigt, nur fester Test, KI ganz aus.
  *Fertig, wenn:* Tests: Aufnahmedurchgang lässt sich nicht als „zu Hause“ oder mit KI anlegen.
- [ ] **5.2 Keine automatische Entscheidung**: technische Sperre, dass ohne menschliche Entscheidung kein Ergebnis „aufgenommen/abgelehnt“ entsteht.
- [ ] **5.3 Papierfassung** des Tests als PDF und Eingabe von Papierergebnissen.
- [ ] **5.4 Ausfallplan** (Server weg, Netz weg) in `docs/betrieb.md`.
- [ ] **5.5 Prüfungsbrowser** (z. B. Safe Exam Browser) für Schulgeräte, optional.
- [ ] **5.6 Erneute Sicherheitsprüfung und Lasttest** vor dem ersten Aufnahmetermin.

## Stufe 6: Erweiterungen

- [ ] **6.1 SymPy-Prüfdienst (Python, Docker)**
  Eigener kleiner Dienst, abgeschottet, nur Terme und Prüfregel als Eingabe, strenge Eingabefilter, Zeitlimit.
  Die Laravel-App ruft ihn per HTTP; bei Ausfall wird die Prüfung später nachgeholt (Warteschlange).
  *Fertig, wenn:* Tests im Dienst selbst (pytest) und in Laravel (mit nachgebildetem Dienst); Ausfalltest.
- [ ] **6.2 Reihenfolge der Prüfbausteine** je Test oder Aufgabe einstellbar.
- [ ] **6.3 KI-Vorschläge** (abschaltbar, bei Aufnahmetests aus): nur pseudonymisierte Antworten,
  nur als Vorschlag, LK bestätigt. Vorher EU-KI-Verordnung prüfen.
- [ ] **6.4 Adaptiv in Stufen**: Ergebnis eines Blocks bestimmt den nächsten Block.
- [ ] **6.5 Feinere Adaptivität** erst mit verlässlichen Schwierigkeitswerten aus mehreren Durchgängen.
- [ ] **6.6 Weitere Aufgabentypen** (Ziehen, Simulation, Foto vom Rechenweg).
- [ ] **6.7 Eventuell Eignungstest Klasse 5** (offene Frage aus dem Konzept).
