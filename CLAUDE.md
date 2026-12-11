# CLAUDE.md – Anleitung für die Arbeit an hertzcheck

hertzcheck ist eine Webanwendung für Online-Eignungstests in Mathematik und Naturwissenschaften
am Heinrich-Hertz-Gymnasium Berlin. Das Projekt wird von **einer Person** (Mathematiklehrer)
gepflegt. Deshalb gilt vor allem: **einfach, verständlich, gut dokumentiert**.

- Fachliches Konzept: [docs/konzept.md](docs/konzept.md)
- Bauplan mit Arbeitspaketen: [docs/plan.md](docs/plan.md)
- Offene Entscheidungen: [docs/offene-fragen.md](docs/offene-fragen.md)

## Feste Regeln (nicht verhandelbar)

Diese Regeln gelten für jeden Code, jeden Test und jede Datei im Repository.
Wenn eine Aufgabe dagegen verstoßen würde: nicht umsetzen, sondern nachfragen.

1. **Keine echten Schülerdaten** im Repository, in Tests, Seedern, Fixtures, Screenshots,
   Logs, Issues oder Pull Requests. Nur erfundene Daten (Faker mit `de_DE`).
   Auch keine echten Daten zum Ausprobieren in die lokale Datenbank kopieren.
2. **Keine rein automatische Aufnahmeentscheidung** (Art. 22 DSGVO). Das System darf Punkte
   berechnen und Empfehlungen vorschlagen. Eine Empfehlung oder Entscheidung wird erst nach
   Freigabe durch einen Menschen wirksam oder sichtbar. Für diese Sperre gibt es Tests.
3. **Namen und Antworten getrennt speichern.** Antworten, Bewertungen und Ergebnisse kennen nur
   die Teilnahme-ID bzw. den Code, nie Namen, E-Mail oder Geburtsdatum. Die Zuordnung Code → Person
   liegt in einer eigenen Tabelle (bzw. Datenbank) mit eigenen Rechten. Korrekturansichten zeigen nie Namen.
4. **Tests für jede Bewertungsregel.** Jede Regel, die Punkte vergibt (Aufgabentyp, Toleranz,
   Termvergleich, Einheiten, Teilpunkte, Schwellen der Empfehlung), hat Tests mit:
   richtiger Antwort, falscher Antwort, Grenzfällen, leerer und ungültiger Eingabe.
   Eine Änderung an einer Bewertungsregel ohne passenden Test wird nicht gemergt.
5. **Jede Bewertung ist nachvollziehbar.** Gespeichert wird, welcher Prüfbaustein bewertet oder
   vorgeschlagen hat, wer bestätigt hat und wann. Änderungen werden protokolliert, nie überschrieben.
6. **Freigegebene Tests und benutzte Aufgaben sind unveränderlich.** Änderungen erzeugen eine neue Version.
7. **Keine Trackingdienste, keine externen CDNs, keine Kameraüberwachung.** Schriften, KaTeX,
   MathLive, JSXGraph usw. werden lokal ausgeliefert (über npm gebündelt).
8. **KI ist standardmäßig aus** und bei aufnahmerelevanten Tests nicht einschaltbar.
   (KI-Funktionen kommen frühestens in Stufe 6.)
9. **Keine Geheimnisse im Repository** (`.env`, Schlüssel, Passwörter). Nur `.env.example`.

## Technik

| Bereich | Wahl |
| --- | --- |
| Sprache / Framework | PHP, Laravel (aktuelle Hauptversion, Stand Dez. 2026: Laravel 13, PHP ≥ 8.3) |
| Verwaltungsoberfläche | Filament (Stand Dez. 2026: Version 5) |
| Oberfläche für Teilnehmende | Livewire + Blade + Alpine.js (keine eigene JavaScript-App) |
| Rollen und Rechte | `spatie/laravel-permission` + Laravel Policies |
| Anmeldung Schulpersonal | Mit zweitem Faktor (TOTP), siehe offene Fragen |
| Datenbank | MariaDB oder PostgreSQL (siehe offene Fragen) |
| Formeln | KaTeX (Anzeige), MathLive (Eingabe) |
| Interaktive Aufgaben | JSXGraph (ab Stufe 4) |
| Tests | Pest |
| Code-Stil / Analyse | Laravel Pint, Larastan |
| CI | GitHub Actions |
| Optionaler Prüfdienst | Python + SymPy, eigener kleiner HTTP-Dienst (ab Stufe 6) |

### Betrieb: Docker nur für den Python-Dienst

- **Die Laravel-App läuft nicht in Docker** – weder lokal noch auf dem Server.
  Kein Laravel Sail, kein `docker-compose` für die App. Lokal: PHP, Composer, Node und die
  Datenbank direkt installiert (z. B. mit Laravel Herd oder Paketmanager).
- **Nur der zusätzliche Python-Prüfdienst (SymPy) läuft in einem Docker-Container**, abgeschottet,
  ohne Internetzugang, mit Zeitlimit. Er liegt im Ordner `checker/` mit eigenem `Dockerfile` und eigenen Tests (pytest).
- Die Laravel-App muss auch **ohne** den Python-Dienst vollständig funktionieren
  (Zahlenvergleich in PHP; unklare Fälle gehen an die Lehrkraft).

## Ordnerstruktur (geplant)

```
app/
  Aufgabentypen/        # je Aufgabentyp ein Baustein (Anzeige, Eingabe, Bewertungsregel)
  Bewertung/            # Prüfbausteine (Zahlenvergleich, Termvergleich, Einheiten, ...)
  Filament/             # Verwaltungsoberfläche
  Livewire/             # Oberfläche für Teilnehmende
  Models/
  Policies/
checker/                # Python-SymPy-Dienst (Docker), erst ab Stufe 6
docs/                   # Konzept, Plan, offene Fragen, Betrieb, Erprobungsberichte
tests/
  Feature/
  Unit/Bewertung/       # Tests für jede Bewertungsregel
```

## Konventionen

- **Sprache:** Oberfläche, Dokumentation, Commit-Nachrichten und PR-Texte auf **Deutsch**.
  Code-Bezeichner (Klassen, Methoden, Variablen) dürfen deutsch sein, wenn es Fachbegriffe sind
  (`Aufgabe`, `Durchgang`, `Teilnahme`, `Bewertungsregel`); Laravel-Standardnamen bleiben englisch
  (`User`, `created_at`). Innerhalb einer Klasse nicht mischen.
- **Fachbegriffe** (bitte einheitlich verwenden):
  - *Aufgabe* – ein Element im Aufgabenpool, mit Version.
  - *Test* – eine Zusammenstellung von Aufgaben.
  - *Durchgang* – ein Test zu einem Zeitraum an einem Ort mit einer Menge von Codes.
  - *Teilnahme* – ein Code in einem Durchgang; daran hängen die Antworten.
  - *Bewertungsregel* – wie eine Antwort zu Punkten wird.
  - *Prüfbaustein* – ein Verfahren, das eine Antwort prüft (z. B. Zahlenvergleich, SymPy, Lehrkraft).
- **Einfach vor clever:** Laravel- und Filament-Standards nutzen, keine eigenen Abstraktionen
  „für später“. Neue Pakete nur mit Begründung im PR.
- **Kleine Schritte:** Ein Arbeitspaket aus `docs/plan.md` = ein Branch = ein Pull Request.
  Im PR die Paketnummer nennen (z. B. „AP 1.10“) und das Paket in `docs/plan.md` abhaken.
- **Kommentare** erklären das *Warum*, besonders bei Bewertungsregeln und Datenschutz.
- **Migrationen** nie nachträglich ändern, wenn sie schon auf einem Server liefen; neue Migration anlegen.
- **Zeiten** in UTC speichern, in `Europe/Berlin` anzeigen.
- **Dezimalkomma:** Eingaben von Teilnehmenden akzeptieren `,` und `.`; Anzeige mit `,`.

## Befehle

```bash
composer install && npm install     # Abhängigkeiten
php artisan migrate --seed          # Datenbank mit Fake-Daten
composer run dev                    # lokaler Server + Vite
php artisan test                    # alle Tests
php artisan test --filter=Bewertung # nur Bewertungstests
./vendor/bin/pint                   # Code-Stil
./vendor/bin/phpstan analyse        # statische Analyse
```

(Die Befehle gelten ab Arbeitspaket 0.1; bis dahin enthält das Repository nur Dokumentation.)

## Vor jedem Pull Request

- [ ] `php artisan test`, Pint und Larastan laufen ohne Fehler.
- [ ] Neue oder geänderte Bewertungsregel → Tests dafür vorhanden (Regel 4).
- [ ] Keine echten Personendaten, keine Geheimnisse (Regeln 1 und 9).
- [ ] Keine Namen in Antworten, Korrektur- oder Ergebnisansichten, die sie nicht brauchen (Regel 3).
- [ ] Rechte geprüft: Für jede neue Seite oder Aktion gibt es einen Test, wer sie sehen darf.
- [ ] `docs/plan.md` aktualisiert; bei Bedarf README oder `docs/betrieb.md`.
